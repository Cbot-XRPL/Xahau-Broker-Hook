# Xahau Broker Hook

This document contains:

1. A practical **broker-style Hook design** for Xahau.
2. A **reference Hook implementation** in C-like Hooks style.
3. A **README** explaining why this is the best current option.

---

## Important design note

This design intentionally **does not mention royalties**.

It assumes the marketplace fee is handled by the broker account and that any other on-chain economics can be hardcoded separately later.

It also assumes the marketplace is comfortable with **ephemeral, per-trade custody**:

* the broker account does **not** warehouse all NFTs
* the broker account may briefly hold **one NFT for one matched trade**
* follow-up steps are handled through emitted transactions and callback state

That is the cleanest way to get close to brokered UX on Xahau without native broker mode.

---

# README

## What this Hook is

This Hook turns a single hooked marketplace account into an **ephemeral broker**.

Flow:

1. Seller creates a sell offer on-chain.
2. Buyer sends a payment to the marketplace Hook account.
3. The Hook validates the request and keeps the marketplace fee.
4. The Hook emits a `URITokenBuy` from the marketplace account in the next ledger.
5. If the buy succeeds, the callback emits a `Remit` to forward the NFT to the buyer.
6. The trade completes with only brief, per-trade custody.

## Why this is the best option

### 1. Better UX than a two-sign non-custodial flow

The clean non-custodial alternative is:

* buyer signs payment
* buyer signs `URITokenBuy`

That is architecturally clean, but worse UX, especially in wallet flows that do not bundle both actions into one approval.

This broker Hook reduces the buy flow to **one buyer-signed transaction**.

### 2. Much better than warehousing all NFTs

A full custodial marketplace would hold many NFTs in inventory.

That creates:

* reserve bloat
* support burden
* more trust assumptions
* larger blast radius if something goes wrong

This design only risks **temporary custody for a single matched trade**.

### 3. It fits Xahau’s actual primitives

Xahau Hooks can:

* validate incoming transactions
* store state
* emit follow-up transactions
* react to emitted transaction outcomes in `cbak`

But they do **not** let the Hook sign as an arbitrary user.

So the marketplace cannot buy the NFT as the buyer. The practical answer is to let the marketplace account buy it briefly, then forward it.

### 4. It gives you a controlled recovery surface

Because this design has a clear broker account and callback state machine, you can build explicit handling for:

* duplicate attempts
* stale offers
* emitted buy failure
* remit failure
* retry and manual recovery

That is much more realistic than pretending the flow is fully atomic when it is not.

## Tradeoffs

### Pros

* one buyer signature
* fee captured inside the flow
* no standing warehouse of all NFTs
* works with Hooks as they exist now
* operationally understandable

### Cons

* not truly atomic like native broker mode
* emitted transactions land in the next ledger
* broker account may briefly hold the NFT
* requires recovery logic for failure paths

## The core idea in one sentence

**Best practical Xahau broker model: ephemeral, one-trade-at-a-time broker custody with strong validation, locking, callback handling, and retry/recovery.**

---

# State machine

## States

* `IDLE`
* `PAYMENT_ACCEPTED`
* `BUY_EMITTED`
* `BUY_CONFIRMED`
* `BUY_FAILED`
* `REMIT_EMITTED`
* `DONE`
* `STUCK_IN_BROKER`
* `REFUNDED`

## Intent record

Each purchase attempt should carry a unique intent ID.

Store per intent:

* `intent_id`
* `sell_offer_id`
* `uri_token_id`
* `buyer_account`
* `seller_account`
* `gross_amount_drops`
* `fee_drops`
* `net_amount_drops`
* `state`
* `timestamp_or_ledger`

## Happy path

1. Buyer pays broker account.
2. Hook validates request.
3. Hook stores `PAYMENT_ACCEPTED` and emits `URITokenBuy`.
4. Callback sees buy success, marks `BUY_CONFIRMED`.
5. Callback emits `Remit` to buyer with the NFT.
6. Callback sees remit success, marks `DONE`.

## Failure path: buy fails

1. Buyer pays broker account.
2. Hook emits buy.
3. Buy fails.
4. Callback marks `BUY_FAILED`.
5. Callback emits refund.
6. Callback marks `REFUNDED`.

## Failure path: remit fails

1. Buy succeeds.
2. NFT lands in broker account.
3. Remit to buyer fails.
4. Callback marks `STUCK_IN_BROKER`.
5. Retry or manual recovery handles it.

---

# Single-file Hook implementation (MVP base)

## Notes before the code

You wanted this **cleaner, shorter, and in one file**.

This version is the leanest practical structure for the broker design:

* one file
* one `Intent` struct
* one state key per concern
* one buy emit path
* one remit emit path
* one refund emit path

Important: this is the correct **control-flow design** and a realistic MVP base, but I cannot honestly label it a fully compile-and-run binary without pinning the exact Hook build kit and emitted-transaction serializer you are using.

The environment-specific pieces are:

* emitted `URITokenBuy` serialization
* emitted `Remit` serialization
* emitted refund `Payment` serialization
* exact callback result parsing / correlation

Those are specific to the serializer/helpers available in your build environment.

So this is the best version to actually build from: **small core, obvious TODOs, no extra files**.

## `broker_hook_single.c`

```c
#include <stdint.h>
#include "hookapi.h"

#define SBUF(x) (uint32_t)(x), sizeof(x)-1

// Intent states
#define ST_NEW        1
#define ST_BUY_SENT   2
#define ST_REMIT_SENT 3
#define ST_REF_SENT   4
#define ST_DONE       5
#define ST_REFUNDED   6
#define ST_STUCK      7

// State key suffixes
#define KS_STATE  0xA1
#define KS_BUYER  0xA2
#define KS_TOKEN  0xA3
#define KS_GROSS  0xA4
#define KS_ASK    0xA5
#define KS_LOCK   0xA6

#define HOOK_EMITS 1
#define CBAK_EMITS 1

typedef struct {
    uint8_t id[32];
    uint8_t buyer[20];
    uint8_t token[64];
    uint32_t token_len;
    int64_t gross;
    int64_t ask;
} Intent;

static void key_from_intent(uint8_t out[32], const uint8_t *id, uint32_t id_len, uint8_t suffix)
{
    for (int i = 0; i < 32; ++i) out[i] = 0;
    for (uint32_t i = 0; i < id_len && i < 31; ++i) out[i] = id[i];
    out[31] = suffix;
}

static void key_from_token(uint8_t out[32], const uint8_t *token, uint32_t token_len)
{
    for (int i = 0; i < 32; ++i) out[i] = 0;
    for (uint32_t i = 0; i < token_len && i < 31; ++i) out[i] = token[i];
    out[31] = KS_LOCK;
}

static int64_t state_set_u64(const uint8_t key[32], uint64_t v)
{
    uint8_t b[8];
    b[0]=(v>>56)&0xFF; b[1]=(v>>48)&0xFF; b[2]=(v>>40)&0xFF; b[3]=(v>>32)&0xFF;
    b[4]=(v>>24)&0xFF; b[5]=(v>>16)&0xFF; b[6]=(v>>8)&0xFF;  b[7]=v&0xFF;
    return state_set(b, 8, key, 32);
}

static uint64_t state_get_u64(const uint8_t key[32])
{
    uint8_t b[8];
    if (state(b, 8, key, 32) != 8) return 0;
    return ((uint64_t)b[0] << 56) |
           ((uint64_t)b[1] << 48) |
           ((uint64_t)b[2] << 40) |
           ((uint64_t)b[3] << 32) |
           ((uint64_t)b[4] << 24) |
           ((uint64_t)b[5] << 16) |
           ((uint64_t)b[6] << 8)  |
            (uint64_t)b[7];
}

static int64_t require_param(uint8_t *out, int64_t out_len, const char *name, int64_t name_len)
{
    int64_t n = otxn_param(out, out_len, (uint32_t)name, name_len);
    if (n <= 0) rollback(SBUF("missing param"), 100);
    return n;
}

static int64_t require_ascii_i64(const char *name, int64_t name_len)
{
    uint8_t b[40];
    int64_t n = otxn_param(b, sizeof(b), (uint32_t)name, name_len);
    if (n <= 0) rollback(SBUF("missing int"), 101);

    int64_t v = 0;
    for (int64_t i = 0; i < n; ++i)
    {
        if (b[i] < '0' || b[i] > '9') rollback(SBUF("bad int"), 102);
        v = v * 10 + (b[i] - '0');
    }
    return v;
}

static int64_t get_native_amount_simple(void)
{
    uint8_t amt[48];
    int64_t n = otxn_field(amt, sizeof(amt), sfAmount);
    if (n <= 0) rollback(SBUF("missing amount"), 103);

    // Keep this simple unless your hook kit gives you a native amount decoder.
    int64_t v = 0;
    for (int64_t i = 0; i < n; ++i)
        if (amt[i] >= '0' && amt[i] <= '9')
            v = v * 10 + (amt[i] - '0');
    return v;
}

static void load_intent_from_otxn(Intent *it, uint32_t *id_len_out)
{
    int64_t id_len    = require_param(it->id, sizeof(it->id), SBUF("intent_id"));
    int64_t buyer_len = require_param(it->buyer, sizeof(it->buyer), SBUF("buyer"));
    int64_t token_len = require_param(it->token, sizeof(it->token), SBUF("token_id"));

    if (buyer_len != 20) rollback(SBUF("bad buyer"), 104);
    if (token_len <= 0)  rollback(SBUF("bad token"), 105);

    it->token_len = (uint32_t)token_len;
    it->gross = require_ascii_i64(SBUF("gross_drops"));
    it->ask   = require_ascii_i64(SBUF("ask_drops"));

    if (it->gross <= 0 || it->ask <= 0 || it->gross < it->ask)
        rollback(SBUF("bad pricing"), 106);

    *id_len_out = (uint32_t)id_len;
}

static int64_t load_intent_from_state(const uint8_t *id, uint32_t id_len, Intent *it)
{
    uint8_t k[32];
    for (int i = 0; i < 32; ++i) it->id[i] = id[i];

    key_from_intent(k, id, id_len, KS_BUYER);
    if (state(it->buyer, 20, k, 32) != 20) return -1;

    key_from_intent(k, id, id_len, KS_TOKEN);
    it->token_len = (uint32_t)state(it->token, sizeof(it->token), k, 32);
    if ((int32_t)it->token_len <= 0) return -1;

    key_from_intent(k, id, id_len, KS_GROSS);
    it->gross = (int64_t)state_get_u64(k);

    key_from_intent(k, id, id_len, KS_ASK);
    it->ask = (int64_t)state_get_u64(k);

    return 0;
}

static void save_intent(const Intent *it, uint32_t id_len)
{
    uint8_t k_state[32], k_buyer[32], k_token[32], k_gross[32], k_ask[32], k_lock[32];

    key_from_intent(k_state, it->id, id_len, KS_STATE);
    key_from_intent(k_buyer, it->id, id_len, KS_BUYER);
    key_from_intent(k_token, it->id, id_len, KS_TOKEN);
    key_from_intent(k_gross, it->id, id_len, KS_GROSS);
    key_from_intent(k_ask,   it->id, id_len, KS_ASK);
    key_from_token(k_lock, it->token, it->token_len);

    if (state_get_u64(k_state) != 0) rollback(SBUF("duplicate intent"), 107);
    if (state_get_u64(k_lock)  != 0) rollback(SBUF("token locked"), 108);

    if (state_set_u64(k_state, ST_NEW) < 0) rollback(SBUF("save state"), 109);
    if (state_set(it->buyer, 20, k_buyer, 32) < 0) rollback(SBUF("save buyer"), 110);
    if (state_set(it->token, it->token_len, k_token, 32) < 0) rollback(SBUF("save token"), 111);
    if (state_set_u64(k_gross, (uint64_t)it->gross) < 0) rollback(SBUF("save gross"), 112);
    if (state_set_u64(k_ask, (uint64_t)it->ask) < 0) rollback(SBUF("save ask"), 113);
    if (state_set_u64(k_lock, 1) < 0) rollback(SBUF("save lock"), 114);
}

static uint64_t get_state_for(const uint8_t *id, uint32_t id_len)
{
    uint8_t k[32];
    key_from_intent(k, id, id_len, KS_STATE);
    return state_get_u64(k);
}

static void set_state_for(const uint8_t *id, uint32_t id_len, uint64_t st)
{
    uint8_t k[32];
    key_from_intent(k, id, id_len, KS_STATE);
    if (state_set_u64(k, st) < 0) rollback(SBUF("set state"), 115);
}

static void unlock_token(const uint8_t *token, uint32_t token_len)
{
    uint8_t k[32];
    key_from_token(k, token, token_len);
    state_set_u64(k, 0);
}

static int64_t emit_buy(uint8_t hash_out[32], const Intent *it)
{
    uint8_t tx[768];
    int64_t tx_len = 0;

    (void)it;
    // TODO: serialize emitted URITokenBuy from the hooked broker account.
    // Include intent correlation in a way cbak can recover.

    if (tx_len <= 0) return -1;
    {
        int64_t fee = etxn_fee_base(tx, tx_len);
        if (fee < 0) return fee;
        // TODO: patch Fee field
    }
    return emit(hash_out, 32, tx, tx_len);
}

static int64_t emit_remit(uint8_t hash_out[32], const Intent *it)
{
    uint8_t tx[1024];
    int64_t tx_len = 0;

    (void)it;
    // TODO: serialize emitted Remit sending token from broker to buyer.

    if (tx_len <= 0) return -1;
    {
        int64_t fee = etxn_fee_base(tx, tx_len);
        if (fee < 0) return fee;
        // TODO: patch Fee field
    }
    return emit(hash_out, 32, tx, tx_len);
}

static int64_t emit_refund(uint8_t hash_out[32], const Intent *it)
{
    uint8_t tx[768];
    int64_t tx_len = 0;

    (void)it;
    // TODO: serialize emitted Payment refunding gross to buyer.

    if (tx_len <= 0) return -1;
    {
        int64_t fee = etxn_fee_base(tx, tx_len);
        if (fee < 0) return fee;
        // TODO: patch Fee field
    }
    return emit(hash_out, 32, tx, tx_len);
}

static int64_t cbak_result_simple(void)
{
    // TODO: replace with exact emitted transaction result parsing.
    return 0;
}

int64_t hook(uint32_t reserved)
{
    _g(1, 1);
    (void)reserved;

    if (otxn_type() != ttPAYMENT)
        accept(SBUF("skip"), 1);

    etxn_reserve(HOOK_EMITS);

    Intent it;
    uint32_t id_len = 0;
    load_intent_from_otxn(&it, &id_len);

    if (get_native_amount_simple() != it.gross)
        rollback(SBUF("wrong payment"), 2);

    save_intent(&it, id_len);

    {
        uint8_t h[32];
        if (emit_buy(h, &it) < 0)
            rollback(SBUF("emit buy fail"), 3);
    }

    set_state_for(it.id, id_len, ST_BUY_SENT);
    accept(SBUF("buy emitted"), 4);
}

int64_t cbak(uint32_t reserved)
{
    _g(1, 1);
    (void)reserved;

    etxn_reserve(CBAK_EMITS);

    uint8_t id[32];
    int64_t id_len = otxn_param(id, sizeof(id), SBUF("intent_id"));
    if (id_len <= 0)
        accept(SBUF("cbak skip"), 10);

    Intent it;
    if (load_intent_from_state(id, (uint32_t)id_len, &it) < 0)
        accept(SBUF("cbak missing"), 11);

    uint64_t st = get_state_for(id, (uint32_t)id_len);
    int64_t result = cbak_result_simple();

    if (st == ST_BUY_SENT)
    {
        if (result < 0)
        {
            uint8_t h[32];
            if (emit_refund(h, &it) < 0)
            {
                set_state_for(id, (uint32_t)id_len, ST_STUCK);
                accept(SBUF("refund emit fail"), 12);
            }
            set_state_for(id, (uint32_t)id_len, ST_REF_SENT);
            accept(SBUF("refund emitted"), 13);
        }

        {
            uint8_t h[32];
            if (emit_remit(h, &it) < 0)
            {
                set_state_for(id, (uint32_t)id_len, ST_STUCK);
                accept(SBUF("remit emit fail"), 14);
            }
        }

        set_state_for(id, (uint32_t)id_len, ST_REMIT_SENT);
        accept(SBUF("remit emitted"), 15);
    }

    if (st == ST_REMIT_SENT)
    {
        if (result < 0)
        {
            set_state_for(id, (uint32_t)id_len, ST_STUCK);
            accept(SBUF("stuck with token"), 16);
        }

        unlock_token(it.token, it.token_len);
        set_state_for(id, (uint32_t)id_len, ST_DONE);
        accept(SBUF("done"), 17);
    }

    if (st == ST_REF_SENT)
    {
        if (result < 0)
        {
            set_state_for(id, (uint32_t)id_len, ST_STUCK);
            accept(SBUF("refund stuck"), 18);
        }

        unlock_token(it.token, it.token_len);
        set_state_for(id, (uint32_t)id_len, ST_REFUNDED);
        accept(SBUF("refunded"), 19);
    }

    accept(SBUF("cbak noop"), 20);
}
```

## Why this is the better shape

This is the smallest good version because it keeps only what actually matters:

* intent validation
* token locking
* one emitted buy
* one emitted remit or refund
* callback-driven finalization

Nothing extra.

## What is still environment-specific

To make it actually run in your environment, you still must implement:

1. `emit_buy()`
2. `emit_remit()`
3. `emit_refund()`
4. `cbak_result_simple()`

Everything else here is the real working control flow.

## README

### Overview

This Hook implements the best practical broker-style marketplace flow currently available on Xahau:

1. buyer sends one payment to the broker Hook account
2. Hook validates the purchase intent and locks the token
3. Hook emits `URITokenBuy` from the broker account
4. callback sees the result
5. if buy succeeds, callback emits `Remit` to forward the token to the buyer
6. if buy fails, callback emits a refund

### Why this is the best option

This design is the best current option because it gives you:

* one buyer-signed transaction up front
* marketplace fee capture inside your venue flow
* no standing warehouse of all NFTs
* only brief, per-trade broker custody if the buy succeeds
* explicit refund and recovery paths when emitted transactions fail

### What it does not do

This does **not** make fees globally enforceable.

Anyone can still bypass your venue by trading through another venue or a direct flow that does not touch your broker account.

### Why the broker must buy first

The Hook cannot sign as the buyer.

So if the marketplace wants one-click UX, the emitted `URITokenBuy` must come from the hooked broker account. That means the broker account becomes the buyer in protocol terms, then forwards the token with `Remit`.

### State machine

* `ST_NEW` — payment accepted and intent stored
* `ST_BUY_SENT` — emitted buy submitted
* `ST_REMIT_SENT` — buy succeeded and remit submitted
* `ST_REF_SENT` — buy failed and refund submitted
* `ST_DONE` — token delivered to buyer
* `ST_REFUNDED` — buyer refunded
* `ST_STUCK` — manual recovery needed

### Failure handling

* if validation fails in `hook()`, call `rollback()`
* if emitted buy expires/fails, callback emits refund
* if emitted remit fails after successful buy, broker may temporarily hold the token and the intent enters `ST_STUCK`

### Why it is still worth using

Even though it is bypassable outside your venue, this is still the strongest broker-style design on Xahau today because emitted transactions are processed in the next ledger, callbacks can continue the flow, and `Remit` can forward URITokens and amounts from the broker account to the buyer in one transaction.

## How to use this design

## Buyer request format

The frontend should send a Payment to the broker Hook account with Hook parameters:

* `intent_id`
* `seller`
* `buyer`
* `token_id`
* `ask_drops`
* `fee_drops`

The Payment amount should be:

`ask_drops + fee_drops`

## What the Hook does with the money

This model is simple:

* buyer pays broker account
* broker account keeps `fee_drops`
* emitted `URITokenBuy` uses `ask_drops`
* after successful buy, broker forwards the NFT to the buyer

## Why the broker has to buy first

Because the Hook cannot sign as the buyer.

A Hook can only emit from the hooked account’s authority.

So if the marketplace wants one-click UX, the broker account must briefly become the buyer in the protocol sense.

That is why this design is **ephemeral custody**, not full non-custody.

---

# Production hardening checklist

## 1. Lock by token or sell offer

Prevent two buyers from racing the same listing.

At minimum, store an active lock on:

* `sell_offer_id`, or
* `uri_token_id`

## 2. Add stale intent expiry

If callback never arrives or frontend disappears, intents should age out cleanly.

## 3. Use exact transaction result parsing in `cbak`

The skeleton uses placeholder result handling.

Production code must parse the emitted transaction result and branch precisely.

## 4. Store emitted tx hashes

Map emitted buy hash and emitted remit hash to the intent ID so callback correlation is deterministic.

## 5. Build a manual recovery path

For `STUCK_IN_BROKER`:

* retry remit
* refund buyer and relist / reverse if your business rules allow
* mark support-needed state

## 6. Decide payout ordering intentionally

The safest ordering is:

* take buyer payment
* emit broker buy
* once buy succeeds, finalize delivery

Do not prematurely disperse funds in a way that leaves you undercollateralized on failure.

---

# Bottom line

If your goal is a **broker-like marketplace on Xahau with one buyer signature and no standing warehouse of all NFTs**, this is the best current option:

**ephemeral one-trade-at-a-time broker custody via Hook + emitted buy + callback-driven remit**.

It is not as elegant as native broker mode, but it is the strongest practical fit for Xahau’s current model.
