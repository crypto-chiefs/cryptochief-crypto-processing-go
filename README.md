# Crypto Chief Go SDK — Crypto Processing API Client

[![Go Reference](https://pkg.go.dev/badge/github.com/crypto-chiefs/cryptochief-crypto-processing-go.svg)](https://pkg.go.dev/github.com/crypto-chiefs/cryptochief-crypto-processing-go)
[![SDK Docs](https://img.shields.io/badge/docs-SDK%20guide-2ea44f)](https://docs-sdk.crypto-chief.com/processing/go)
[![CI](https://github.com/crypto-chiefs/cryptochief-crypto-processing-go/actions/workflows/ci.yml/badge.svg)](https://github.com/crypto-chiefs/cryptochief-crypto-processing-go/actions/workflows/ci.yml)
[![Go Report Card](https://goreportcard.com/badge/github.com/crypto-chiefs/cryptochief-crypto-processing-go)](https://goreportcard.com/report/github.com/crypto-chiefs/cryptochief-crypto-processing-go)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Crypto Chief Go SDK** is the official Go client library for the
[Crypto Chief](https://crypto-chief.com/processing/) **crypto processing API** — a unified
crypto payment gateway for accepting crypto payments, sending crypto payouts
(single and mass), signing on-chain transactions, managing wallets, and
verifying webhooks across **Ethereum, Tron, TON, Solana, Bitcoin and 20+ more
blockchains**.

Drop it into any Go backend to add cryptocurrency payment processing —
stablecoin (USDT / USDC) payouts, pay-ins, swaps, and smart-contract calls —
with typed requests, arbitrary-precision amounts, and `errors.Is`-friendly
error codes.

- One-line setup; reusable, goroutine-safe `*Client`.
- Typed request/response structs for every documented endpoint.
- **Contract calls without hand-encoded calldata** — Solidity ABI for EVM
  and TRON, Anchor + Borsh for Solana, Jetton / NFT / comment helpers for TON.
- **Local RSA decryption** of generated wallet private keys (opt-in).
- Stable error codes, `errors.Is`-friendly sentinels, automatic retry of
  502, 503, 504, temporary 429 and network errors.
- Arbitrary-precision amounts via `math/big` — no `float64`, ever.
- Webhook verification + generic typed `http.Handler` middleware.
- Polling helpers that block until a payout / transaction / pay-in is terminal.
- Requires Go 1.20+.

## Install

```bash
go get github.com/crypto-chiefs/cryptochief-crypto-processing-go@latest
```

## Quick start

```go
package main

import (
    "context"
    "fmt"
    "log"

    "github.com/crypto-chiefs/cryptochief-crypto-processing-go"
)

func main() {
    c, err := cryptochief.New("MERCHANT_ID", "API_KEY")
    if err != nil {
        log.Fatal(err)
    }

    ctx := context.Background()
    est, err := c.Payouts.Estimate(ctx, &cryptochief.EstimatePayoutRequest{
        Network:   cryptochief.ChainEthSepolia,
        Coin:      "ETH",
        Amount:    "0.0001",
        ToAddress: "0xRecipient...",
    })
    if err != nil {
        log.Fatal(err)
    }
    fmt.Println("amount to receive:", est.AmountToReceive)
}
```

Both credentials come from the dashboard → Integration tab. The API key
is the **signing secret** — keep it server-side.

## What you can do with it

| Domain | Service | Key methods |
|---|---|---|
| Single payout (incl. auto-convert swap) | `c.Payouts` | `Estimate`, `Execute`, `Info`, `History` |
| Mass payout (up to 50 items) | `c.Payouts` | `BatchEstimate`, `BatchExecute` |
| Two-phase sign / broadcast for arbitrary txs | `c.Transactions` | `Estimate`, `Sign`, `Execute`, `Info`, `History` |
| EVM / TRON contract calls (incl. ERC-20 / TRC-20) | `c.Transactions` | `SignEVMCall`, `SignTronCall`, `ERC20Transfer` |
| Solana programs | `c.Transactions` | `SignAnchorCall`, `SignSolanaCall` |
| TON contract calls (Jetton / NFT / text) | `c.Transactions` | `JettonTransfer`, `NFTTransfer`, `SendTONComment`, `SignTONCall` |
| Accept incoming payments | `c.PayIns` | `Create`, `SelectAsset`, `ResetAsset`, `Cancel`, `Info`, `History` |
| Wallet management + RSA decrypt | `c.Wallets` | `Generate`, `List`, `Info`, `Freeze`, `RebindMaster`, `SetCallbackURL`, `SetLabel`, `PayInHistory`, `DecryptPrivateKey` |
| Treasury sweeps | `c.Sweeps` | `Force`, `History`, `WalletHistory`, `Settings`, `UpdateSettings` |
| Withdrawals (read-only) | `c.Withdrawals` | `Info`, `History` |
| Static-deposit history | `c.StaticDeposits` | `Info`, `History` |
| On-chain queries | `c.Blockchain` | `SupportedChains`, `ContractsList`, `ContractsAvailable`, `WalletBalance`, `TransactionStatus` |
| Fiat ↔ crypto rate quote | `c.Currencies` | `FiatToCrypto`, `CryptoToFiat`, `Fiats`, `Cryptos` |
| Billing credits (free endpoints) | `c.Credits` | `Balance`, `Topup` |
| TRON energy rental | `c.Energy` | `Quote`, `Rent`, `Order` |
| Native-coin purchase (TRX/ETH/BNB/…) | `c.Native` | `Quote`, `Buy`, `Order` |

## End-to-end example: payout with confirmation

```go
exec, err := c.Payouts.Execute(ctx, &cryptochief.ExecutePayoutRequest{
    OrderID:     "order-42",        // idempotency key — safe to retry
    UserID:      "u-7",
    Network:     cryptochief.ChainEthSepolia,
    Coin:        "ETH",
    Amount:      "0.0001",
    ToAddress:   "0xRecipient...",
    URLCallback: "https://your.app/webhooks/payout",
})
if err != nil {
    var apiErr *cryptochief.APIError
    if errors.As(err, &apiErr) && apiErr.Code == cryptochief.CodeInsufficientFunds {
        // top up and try again
    }
    return err
}

final, err := cryptochief.WaitForPayout(ctx, c, exec.UUID, cryptochief.PollOptions{
    Interval: 5 * time.Second,
    Timeout:  15 * time.Minute, // must cover RequiredConfirmations for the network
})
if err != nil {
    // A timeout is not a failed payout: keep the last status, do not resend.
    return err
}
if final.Succeeded() {
    for _, s := range final.Sources {
        log.Printf("paid: source=%s tx=%s", s.Address, s.TxID)
    }
}
```

## Two-phase sign + execute

`Transactions.Sign` builds and cryptographically signs a transaction
**without broadcasting**. The TTL of the signed reservation varies by
chain (EVM 10m, UTXO 15m, TRON 45s, Solana 25s, XRP 90s, TON 300s) — call
`Execute` before it expires.

```go
wei, _ := cryptochief.HumanToBase("0.0001", 18)

signed, err := c.Transactions.Sign(ctx, &cryptochief.SignTransactionRequest{
    Network:     cryptochief.ChainEthSepolia,
    FromAddress: "0xYourWallet...",
    Type:        cryptochief.TxTypeNative,
    ToAddress:   "0xRecipient...",
    Value:       wei.String(), // base units (wei)
    URLCallback: "https://your.app/webhooks/transaction",
})

_, err = c.Transactions.Execute(ctx, &cryptochief.ExecuteTransactionRequest{
    UUID: signed.UUID,
})
```

### Estimate the fee before signing

`Transactions.Estimate` quotes the network fee for a would-be transaction
**without signing or broadcasting** anything — the same request as `Sign`,
minus the callback. Use it for the "can this wallet afford it" check:

```go
est, err := c.Transactions.Estimate(ctx, &cryptochief.EstimateTransactionRequest{
    Network:     cryptochief.ChainEthSepolia,
    FromAddress: "0xYourWallet...",
    Type:        cryptochief.TxTypeNative, // or TxTypeToken (+ Contract)
    ToAddress:   "0xRecipient...",
    Value:       wei.String(), // base units (wei)
})
if err != nil {
    var apiErr *cryptochief.APIError
    if errors.As(err, &apiErr) && apiErr.Code == cryptochief.CodeContractEstimateUnsupported {
        // TxTypeContract has no fee-quote mode
    }
    return err
}
fmt.Println("fee:", est.EstimatedFee, est.EstimatedFeeFiat)         // native coin, USD
fmt.Println("wallet must hold:", est.Required, est.RequiredFiat)    // native: fee+value; token: fee
```

`Required` is the total native coin the from-wallet must hold: fee + value
for a native transfer, fee alone for a token one. `EstimatedFeeFiat` and
`RequiredFiat` are `""` when the USD rate is unavailable — an annotation,
not a failure.

On TRON the estimate also carries a fee breakdown, empty on every other
chain: `FeeExpected` (the probable burn given the wallet's current
staked/delegated/rented energy pool — an expectation, not a guarantee; fund
`EstimatedFee`, which prices an empty pool), `FeeLimit` (the on-chain cap
written into the transaction), and the gross components `Energy` /
`EnergyFee` / `BandwidthFee` / `ActivationFee`, which always sum to
`EstimatedFee`. `ActivationFee` appears only on a native transfer to an
address the chain has not seen yet.

## Renting TRON energy

A TRC-20 transfer burns ~13–27 TRX when the sender has no energy; renting
the energy costs a fraction of that. `c.Energy` buys it against the same
credits balance as every other paid call:

```go
// Free: what would this cost, and what would burning TRX cost instead?
quote, err := c.Energy.Quote(ctx, &cryptochief.EnergyQuoteRequest{
    ReceiveAddress: "TSenderWallet…", // the transfer's sender — the energy goes there
})
if err != nil {
    return err
}
fmt.Println("rent:", quote.PriceTRX, "TRX · burn:", quote.BurnPriceTRX, "TRX · save:", quote.SavingTRX, "TRX")

// Buy at the quoted price. Idempotency-Key is REQUIRED — it makes a retry
// after a timeout return the same order instead of buying twice.
ctx = cryptochief.WithIdempotencyKey(ctx, "energy-2026-09-18-0001")
order, err := c.Energy.Rent(ctx, &cryptochief.EnergyRentRequest{QuoteRef: quote.Ref})
if err != nil {
    return err // a real failure — no order exists
}
// Rent is synchronous: by now the energy is delegated or the refusal is known.
// A refused/unresolved order comes back as a regular order, not an error:
switch order.Status {
case cryptochief.EnergyOrderStatusRefused:
    // 502/402 — nothing was bought or charged; order.Error / order.ErrorCode say why
case cryptochief.EnergyOrderStatusUnresolved:
    // 409, order.NeedsAttention — may already be bought; DO NOT retry,
    // resolve with c.Energy.Order(ctx, "energy-2026-09-18-0001") or support
}
fmt.Println(order.Status, order.DeliveredEnergy, "energy for", order.Credits, "credits")

// Later, by the same key:
order, err = c.Energy.Order(ctx, "energy-2026-09-18-0001")
```

Statuses: `delivered` (energy delegated), `refused` (nothing bought or
charged — `PriceUSD` / `Credits` stay empty rather than reading as "free",
and `Error` / `ErrorCode` say why), `unresolved` (the supplier's answer never
arrived). A 502 from `Rent` means nothing was bought and is safe to retry —
the client's default retry already does, made safe by the idempotency key; a
402 is the same refusal with an empty credits balance (top up first). A 409
`NEEDS_ATTENTION` must not be retried. All three arrive as a returned order —
an `err` from `Rent` means no order exists.

## Buying native coins

`c.Native` sells the native coin of a network (TRX, ETH, BNB, SOL, TON, …)
out of the platform's liquidity, delivered to any address and charged to the
same credits balance as every other paid call. The price is the coins at the
coin's market rate plus the platform's transfer fee at the same rate — the
transfer fee is included, so the receiver gets exactly the amount you bought.
`total_usd` is the full price; `credits` is the exact amount charged.

```go
// Free: what would 0.05 ETH cost, fee included?
quote, err := c.Native.Quote(ctx, &cryptochief.NativeQuoteRequest{
    Network:        cryptochief.ChainEthMainnet,
    ReceiveAddress: "0xRecipient…", // any address — the platform pays for the transfer
    Amount:         "0.05",         // human units
})
if err != nil {
    return err
}
fmt.Println("coins:", quote.CoinPriceUSD, "+ fee:", quote.TransferFeeUSD,
    "=", quote.SubtotalUSD, "→ total:", quote.TotalUSD, "→", quote.Credits, "credits")

// Buy at the quoted price (quotes live ~90s and are single-use).
// Idempotency-Key is REQUIRED — Buy refuses without it locally; the key makes
// a retry after a timeout return the same order instead of buying twice.
ctx = cryptochief.WithIdempotencyKey(ctx, "native-2026-09-18-0001")
order, err := c.Native.Buy(ctx, &cryptochief.NativeBuyRequest{QuoteRef: quote.Ref})
if err != nil {
    return err // a real failure — no order exists
}
// Buy is synchronous: by now the coins are sent or the refusal is known.
// A refused/unresolved order comes back as a regular order, not an error:
switch order.Status {
case cryptochief.NativeOrderStatusRefused:
    // 502/402 — nothing was bought or charged; order.Error / order.ErrorCode say why
case cryptochief.NativeOrderStatusUnresolved:
    // 409, order.NeedsAttention — may already be delivered; DO NOT retry,
    // resolve with c.Native.Order(ctx, "native-2026-09-18-0001") or support
}
fmt.Println(order.Status, order.TxHash, "for", order.Credits, "credits")

// Later, by the same key:
order, err = c.Native.Order(ctx, "native-2026-09-18-0001")
```

Statuses: `delivered` (coins sent, `TxHash` set), `refused` (nothing bought
or charged — `Credits` / `TotalUSD` / `TxHash` stay empty rather than reading
as "free", and `Error` / `ErrorCode` say why), `unresolved` (the outcome
never arrived). A 502 from `Buy` means nothing was charged and is safe to
retry with the same key — the client's default retry already does; a 402 is
the same refusal with an empty credits balance (top up first). A 409
`NEEDS_ATTENTION` must not be retried; a 409 `QUOTE_EXPIRED` /
`QUOTE_ALREADY_USED` error means re-quote. Refused and unresolved orders
arrive as a returned order — an `err` from `Buy` means no order exists.

## Contract calls — the easy way

Most real-world transactions are smart-contract calls (token transfers,
DEX swaps, Anchor program instructions, Jetton transfers). You **never**
have to encode the `data` field by hand: give the library a typed
description, get back a signed reservation.

### EVM — Uniswap V2 swap

> **This snippet shows the encoder, not a complete swap.** Uniswap's router
> moves your input token with `transferFrom`, so it needs an ERC-20
> `approve(address,uint256)` on that token first, confirmed before the swap is
> signed — without it the swap reverts and burns the gas. And an `amountOutMin`
> of `0` accepts whatever the pool returns, which on a public mempool hands the
> trade to the first sandwich bot that sees it. The runnable version, with both,
> is in `examples/`.

```go
amountIn,   _ := cryptochief.HumanToBase("0.01", 18)
amountOutMin := big.NewInt(0)
deadline    := big.NewInt(time.Now().Add(10 * time.Minute).Unix())
path        := []string{tokenIn, tokenOut}

signed, _ := c.Transactions.SignEVMCall(ctx, &cryptochief.EVMCallRequest{
    Network:     cryptochief.ChainEthMainnet,
    FromAddress: "0xYourWallet…",
    Contract:    "0x7a250d5630B4cF539739dF2C5dAcb4c659F2488D", // V2 router
    Method:      "swapExactTokensForTokens(uint256,uint256,address[],address,uint256)",
    Args:        []any{amountIn, amountOutMin, path, "0xYourWallet…", deadline},
    URLCallback: "https://your.app/webhooks/transaction",
})
```

The encoder supports `uint/int<M>`, `address`, `bool`, `bytes`,
`bytes<N>`, `string`, and fixed / dynamic arrays of any of those.
Argument values accept `*big.Int`, plain Go ints/uints, decimal / hex
strings, `[]byte`, and slices of those. Function-name aliases
(`uint` → `uint256`) and parameter names (`uint256 amount`) are
normalised before hashing.

ERC-20 / TRC-20 transfers have a one-liner:

```go
amount, _ := cryptochief.HumanToBase("12.5", 6) // USDT decimals = 6

c.Transactions.ERC20Transfer(ctx, &cryptochief.ERC20TransferRequest{
    Network:       cryptochief.ChainEthMainnet,
    FromAddress:   "0xYourWallet…",
    TokenContract: "0xdAC17F958D2ee523a2206206994597C13D831ec7",
    Recipient:     "0x…",
    Amount:        amount,
})
```

### TRON — same encoder, base58 addresses

TRON shares the EVM ABI. `SignEVMCall` (or its alias `SignTronCall`)
accepts both base58 (`T…`) and 0x41-prefixed hex addresses transparently:

```go
c.Transactions.SignTronCall(ctx, &cryptochief.EVMCallRequest{
    Network:     cryptochief.ChainTronMainnet,
    FromAddress: "TYourWallet…",
    Contract:    "TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t", // USDT TRC-20 base58
    Method:      "transfer(address,uint256)",
    Args:        []any{"TRecipient…", amount},
})
```

Need to convert addresses outside a call? `cryptochief.TronToHex` /
`cryptochief.HexToTron` are public.

### Solana — Anchor program call

Anchor programs use an 8-byte SHA-256 discriminator (`global:<method>`)
followed by Borsh-encoded arguments. The SDK builds both:

```go
signed, _ := c.Transactions.SignAnchorCall(ctx, &cryptochief.AnchorCallRequest{
    Network:     cryptochief.ChainSolanaMainnet,
    FromAddress: "YourWallet…",
    Program:     "YourProgramId…",
    Method:      "initialize",
    Args: []cryptochief.BorshValue{
        cryptochief.BorshU64(1_000_000),
        cryptochief.BorshString("hello"),
        cryptochief.BorshPubkey("Recipient…"),
    },
    Accounts: []cryptochief.SolanaAccount{
        {Address: "YourWallet…", IsSigner: true,  IsWritable: true},
        {Address: "DataAcct…",   IsSigner: false, IsWritable: true},
        {Address: "11111111111111111111111111111111", IsSigner: false, IsWritable: false},
    },
})
```

Borsh primitives: `BorshU8/16/32/64/128`, `BorshI8/16/32/64`,
`BorshBool`, `BorshString`, `BorshBytes`, `BorshFixedBytes`,
`BorshPubkey`, `BorshOption`, `BorshVec`, `BorshStruct`.

Non-Anchor program? Pass pre-built instruction bytes with
`SignSolanaCall(&cryptochief.SolanaCallRequest{InstructionData: …, Accounts: …})`.

### TON — Jetton / NFT / comment in one call

TON contract bodies are program-specific cells with no Solidity-style
ABI, so the SDK encodes them for you behind high-level helpers. You
describe the operation in human terms.

```go
amount, _ := cryptochief.HumanToBase("0.5", 6) // USDT Jetton has 6 decimals

signed, _ := c.Transactions.JettonTransfer(ctx, &cryptochief.JettonTransferRequest{
    Network:      cryptochief.ChainTONMainnet,
    FromAddress:  "EQYourWallet…",
    JettonMaster: "EQCxE6mUtQJKFnGfaROTKOt1lZbDiiX1kCixRv7Nw2Id_sDs", // USDT
    Recipient:    "EQRecipient…",
    Amount:       amount,
    Memo:         "Order #4242", // optional — wallets show this as the comment
    // AttachedTON empty → SDK picks 0.07 TON if the receiver already
    // has a Jetton wallet for this token, 0.15 TON if a new one must
    // be deployed.
    // ForwardTONAmount empty → 1 nanoTON when Memo is set (delivers
    // the comment), 0 otherwise.
})
```

The sender's Jetton wallet address and the gas budget are resolved
automatically — no extra configuration. If you've already pre-resolved
them, pass `JettonWalletAddress` and `AttachedTON` explicitly and no
network lookup happens.

NFT transfer and text comments use the same pattern:

```go
c.Transactions.NFTTransfer(ctx, &cryptochief.NFTTransferRequest{
    Network:     cryptochief.ChainTONMainnet,
    FromAddress: "EQYourWallet…",
    NFTItem:     "EQItemAddr…",
    NewOwner:    "EQRecipient…",
    AttachedTON: cryptochief.NanoTON("0.05"),
})

c.Transactions.SendTONComment(ctx, &cryptochief.TONCommentRequest{
    Network:     cryptochief.ChainTONMainnet,
    FromAddress: "EQYourWallet…",
    Recipient:   "EQRecipient…",
    Text:        "Thanks for the coffee!",
    AmountTON:   cryptochief.NanoTON("1"),
})
```

For non-Jetton / non-NFT contracts, build the body cell yourself with a
TON library and pass the bytes to the lower-level `SignTONCall`:

```go
signed, _ := c.Transactions.SignTONCall(ctx, &cryptochief.TONCallRequest{
    Network: cryptochief.ChainTONMainnet, FromAddress: "EQ…",
    Contract: "EQ…", Value: "50000000", BodyCell: bocBytes,
})
```

`ParseTONAddress` is provided for offline address validation /
round-tripping the `EQ…` / `UQ…` / `workchain:hex` forms.

## Wallets and RSA-encrypted private keys

When the API generates a wallet it returns the private key encrypted
with the RSA public key you uploaded in the dashboard
(Project Settings → RSA Key). The SDK can decrypt it locally:

```bash
# one-time setup: generate a keypair and upload rsa_public.pem to the dashboard
openssl genrsa -out rsa_private.pem 2048
openssl rsa -in rsa_private.pem -pubout -out rsa_public.pem
```

```go
c, _ := cryptochief.New(merchant, apiKey,
    cryptochief.WithRSAPrivateKey("./rsa_private.pem"),
    // Or load from memory:
    // cryptochief.WithRSAPrivateKeyPEM(pemBytes),
)

w, _ := c.Wallets.Generate(ctx, &cryptochief.GenerateWalletRequest{
    WalletType:  cryptochief.WalletTypeMaster,
    ChainFamily: cryptochief.FamilyEVM,
})

// w.PrivateKeyEncrypted is base64-encoded RSA-OAEP / SHA-256 ciphertext.
privHex, err := c.Wallets.DecryptPrivateKey(w.PrivateKeyEncrypted)
// privHex is the chain-native hex form — keep it safe.
```

`WithRSAPrivateKey` accepts both PKCS#1 (`openssl genrsa` default) and
PKCS#8 (`-----BEGIN PRIVATE KEY-----`) PEM formats. A malformed PEM
surfaces on the first `DecryptPrivateKey` call rather than at `New`, so
you can load credentials lazily without a startup panic.

If you skip the option, `Wallets.DecryptPrivateKey` returns
`ErrRSAKeyNotConfigured` and the rest of the SDK continues to work —
decryption is purely opt-in.

## Request signing

Every request is signed with HMAC-SHA256 v1.

| Header | Value |
|---|---|
| `Merchant` | merchant ID |
| `X-CC-Timestamp` | Unix time, seconds |
| `X-CC-Nonce` | 32 hex from 16 random bytes |
| `X-CC-Signature` | `v1=` + lowercase hex `HMAC-SHA256(API key, string to sign)` |

The body is the `encoding/json` output of the request struct; the signature
covers the SHA-256 of the bytes sent.

String to sign, lines joined by `\n`, no trailing newline:

```
CC-HMAC-SHA256-REQ-V1
<X-CC-Timestamp>
<X-CC-Nonce>
<METHOD>
<route path, e.g. /v1/payout/execute>
<query without "?", or empty>
<Merchant>
<Idempotency-Key, or empty>
<lowercase hex SHA-256 of the body bytes>
```

The route path is signed percent-decoded — `/v1/orders/payout%2F8814`
goes on the wire escaped and is signed as `/v1/orders/payout/8814`. The
query is signed in the spelling the URL carries.

`Idempotency-Key` is empty unless the call's context carries one — see
[Idempotency](#idempotency).

Timestamp, nonce and signature are computed on every attempt. On
`SIGNATURE_TIMESTAMP_OUT_OF_RANGE` the client sets its clock offset from
`server_time` and repeats the request once.

An API key that is empty or made only of spaces and tabs is empty: `New`,
`SignHMACv1` and `SignWebhookV1` return `ErrEmptyAPIKey`, and the server
refuses a project configured with one.

```go
sig, err := cryptochief.SignHMACv1("API_KEY", cryptochief.HMACv1Input{
    Timestamp: "1789430400",
    Nonce:     "0123456789abcdef0123456789abcdef",
    Method:    "POST",
    Path:      "/v1/credits/balance",
    Merchant:  "MERCHANT_ID",
    Body:      []byte("{}"),
})
// X-CC-Signature: sig (the header value, prefix included)
```

## Calling a route the SDK has no method for

`Client.Request` is the entry point every service method goes through: same
signing, retries, clock correction and error envelope. It takes the HTTP
method, so it reaches routes the processing API does not have — the energy
API answers `GET /v1/orders/{key}` and `GET /v1/balance` with the same
project credentials.

```go
c, _ := cryptochief.New("MERCHANT_ID", "API_KEY",
    cryptochief.WithBaseURL("https://energy.crypto-chief.com"))

var balance struct {
    Credits string `json:"credits"`
}
err := c.Request(ctx, http.MethodGet, "/v1/balance", nil, &balance)
```

The method is signed and sent in upper case, over `a`–`z` only — an HTTP
method is an RFC 9110 token. A query goes on the path as `?a=1&b=2`. `nil`
sends no body, which is what a `GET` takes; any other value is encoded with
`encoding/json` and the request carries `Content-Type: application/json`.

## Webhooks

Webhooks are signed with HMAC-SHA256 v1 over the raw body.

| Header | Value |
|---|---|
| `X-Webhook-Delivery` | delivery id, 1–128 characters `[A-Za-z0-9_-]`; the same on every attempt and resend of one delivery |
| `X-CC-Timestamp` | Unix time of the attempt, seconds |
| `X-CC-Signature` | `v1=` + lowercase hex `HMAC-SHA256(API key, string to sign)` |

String to sign, lines joined by `\n`, no trailing newline:

```
CC-HMAC-SHA256-WEBHOOK-V1
<X-CC-Timestamp>
<X-Webhook-Delivery>
<lowercase hex SHA-256 of the raw body>
```

Typed handler:

```go
mux.Handle("/webhook/payout", cryptochief.WebhookHandler[cryptochief.PayoutWebhookEvent](
    apiKey,
    func(w http.ResponseWriter, r *http.Request, evt cryptochief.PayoutWebhookEvent) {
        // The payout webhook carries no top-level transaction hash: a payout can
        // draw on several source wallets, so the txids live one per entry in
        // evt.Sources (raw JSON — decode it if you need them).
        // evt.Confirmations is the lowest count among the sources (optional).
        // payout.paid is sent once every source reached evt.RequiredConfirmations.
        delivery := r.Header.Get(cryptochief.HeaderWebhookDelivery)
        log.Printf("delivery %s: payout %s → %s (%s to %s)",
            delivery, evt.UUID, evt.Status, evt.AmountToReceive, evt.ToAddress)
    },
))
```

`WebhookHandler` answers 401 when verification fails, 400 when the body is not
JSON for the event type, 500 when the API key is empty.

For a custom HTTP stack, pass the body bytes as received, before JSON
decoding:

```go
body, err := io.ReadAll(r.Body)
if err != nil {
    http.Error(w, "read body", http.StatusBadRequest)
    return
}
if err := cryptochief.VerifyWebhook(apiKey, body, r.Header); err != nil {
    http.Error(w, "bad signature", http.StatusUnauthorized)
    return
}
```

| Error | Cause |
|---|---|
| `ErrWebhookHeaders` | a signature header is missing, repeated or malformed |
| `ErrWebhookTimestamp` | `X-CC-Timestamp` differs from the current time by more than the tolerance |
| `ErrWebhookSignature` | the signature does not match the body |

Header names match ignoring ASCII case; spaces and tabs around values are
ignored. `X-CC-Timestamp` is decimal digits with no leading zero — the value
signed is the one the string to sign carries.
The tolerance is 300 seconds; `WithWebhookTolerance(d)` and
`WithWebhookClock(now)` change it and the time source, in `VerifyWebhook` and
`WebhookHandler` alike. A resend arrives with the same `X-Webhook-Delivery` and
a new timestamp: deduplicate by the delivery id.

`SignWebhookV1(apiKey, timestamp, deliveryID, body)` returns the
`X-CC-Signature` value and `WebhookV1StringToSign` the string to sign.

`cryptochief.WebhookSenderIPs` lists the addresses webhooks are delivered
from — whitelist them at your edge for defence in depth.

Typed event payloads: `PayoutWebhookEvent`, `TransactionWebhookEvent`,
`PayInWebhookEvent`, `StaticDepositWebhookEvent`, `SweepWebhookEvent`.

## Error handling

Errors from the API are `*APIError` with a stable `Code` field:

```go
_, err := c.Payouts.Execute(ctx, req)
var apiErr *cryptochief.APIError
if errors.As(err, &apiErr) {
    switch apiErr.Code {
    case cryptochief.CodeInsufficientFunds:        // need top-up
    case cryptochief.CodeAssetNotEnabled:          // unsupported coin/network
    case cryptochief.CodeDebtLimitExceeded:        // postpaid debt cap hit
    case cryptochief.CodeFromWalletNotOwned:       // wallet doesn't belong to this project
    case cryptochief.CodeAlreadyExecuted:          // duplicate execute
    case cryptochief.CodeBatchDuplicateOrderID:    // batch validation
    default:                                       // anything else
    }
}
```

`errors.Is(err, cryptochief.ErrInsufficientFunds)` works too — the package
exposes sentinel `*APIError` values for the same codes.

The client retries network errors, HTTP 502, 503 and 504, and HTTP 429 whose
`OriginalStatus` is 502, 503 or 504 or whose `Code` is `PAYOUT_FUNDS_BUSY` or
starts with `FAILED_TO_` (`WithRetries`); any other status, including any other
429, is returned without a retry. `OriginalStatus` is the real status of a
failure the gateway answered with another one (0 when absent).
`cryptochief.IsRetryable(err)` applies the same rule.

`Code` is read from either error format:

| Server | Body | Code |
|---|---|---|
| Gateway | `{"ok":false,"error":"CODE","msg":"..."}` | `error`; `msg` when `error` is `SERVICE_ERROR` |
| White-label installation | `{"data":null,"error":{"status":401,"name":"...","message":"...","details":{"code":"CODE"}}}` | `error.details.code`, else `error.name` |

## Amounts

**Never use `float64` for crypto amounts.** Use `HumanToBase` / `BaseToHuman`:

```go
wei, _ := cryptochief.HumanToBase("1.5", 18)
// wei is *big.Int = 1500000000000000000

human := cryptochief.BaseToHuman(wei, 18)
// human = "1.5"
```

The API accepts both human strings (the `amount` field on most
endpoints) and base-unit integer strings (the `value` field on
`/transaction/signature`). `HumanToBase` is precise to the last digit
via `math/big`; sub-base-unit precision is truncated to match every
blockchain client's behaviour.

For TON specifically, `cryptochief.NanoTON("0.05")` returns the
nanoTON decimal string `AttachedTON` and friends expect.

## Configuration

```go
c, err := cryptochief.New("MERCHANT_ID", "API_KEY",
    cryptochief.WithBaseURL("https://api-processing.crypto-chief.com"), // default
    cryptochief.WithHTTPClient(&http.Client{Timeout: 60 * time.Second}),
    cryptochief.WithRetries(3),                          // 502, 503, 504, temporary 429 + network errors
    cryptochief.WithRetryBackoff(200*time.Millisecond, 5*time.Second),
    cryptochief.WithUserAgent("my-service/1.0"),
    cryptochief.WithLogger(slog.Default()),
    cryptochief.WithRSAPrivateKey("./rsa_private.pem"),  // optional — wallet decryption
)
```

**Test mode** is a per-project toggle in the dashboard, not a separate
base URL — point a test-mode project's credentials at the same client.

## Idempotency

`Payouts.Execute` and `Payouts.BatchExecute` are idempotent on `OrderID`:
re-submitting the same `order_id` returns the same `uuid` rather than
creating a second payout. The library's automatic retry relies on this —
your callers don't need any extra ceremony.

`WithIdempotencyKey` puts an `Idempotency-Key` header on every call made with
the returned context:

```go
ctx := cryptochief.WithIdempotencyKey(ctx, "payout-2026-09-16-0001")
res, err := c.Payouts.Execute(ctx, req)
```

The header is part of the string to sign, so it has to be set before the client
signs: one added by a custom `http.RoundTripper` is not covered by the
signature and the server answers 401 `INVALID_SIGNATURE`. The server keeps the
value in the billing record of the call, up to 255 bytes; payouts are
deduplicated by `OrderID`, not by this header. The key must be printable ASCII
with no space or tab at either edge, otherwise the call fails with
`ErrIdempotencyKey`.

## Runnable examples

The [`examples/`](./examples) directory has runnable programs you can
copy from:

- [`quickstart`](./examples/quickstart) — list enabled assets, read a wallet balance.
- [`payout`](./examples/payout) — single payout end-to-end.
- [`batch_payout`](./examples/batch_payout) — mass payout with concurrent per-item polling.
- [`sign_execute`](./examples/sign_execute) — two-phase tx sign + broadcast.
- [`uniswap_swap`](./examples/uniswap_swap) — Uniswap V2 swap via one-line ABI encoding.
- [`trc20_transfer`](./examples/trc20_transfer) — TRC-20 transfer with TRON base58 addresses.
- [`anchor_call`](./examples/anchor_call) — Solana Anchor program invocation.
- [`ton_jetton_transfer`](./examples/ton_jetton_transfer) — TON Jetton transfer with auto-resolved Jetton wallet.
- [`wallet_generate`](./examples/wallet_generate) — generate a project wallet and decrypt its private key with your RSA key.
- [`withdrawal_status`](./examples/withdrawal_status) — list treasury withdrawals, or follow one through `confirm_check` to `completed`.
- [`webhook_server`](./examples/webhook_server) — HTTP server that verifies signatures, logs the lifecycle of each event type, and prints copy-pasteable "next action" hints with TODO stubs for your business logic.

```bash
cd examples
MERCHANT_ID=... API_KEY=... TO_ADDRESS=0x... go run ./payout
```

## FAQ — common crypto-processing tasks in Go

**How do I accept a crypto payment in Go?**
Create a pay-in (invoice) with `c.PayIns.Create(...)`; the customer gets a
deposit address and you receive a signed webhook when it's paid. See the
`PayIns` service.

`AccuracyPaymentPercent` sets the tolerated under/overpayment in percent: -1
accepts any amount (the final `paid` / `paid_less` / `paid_over` status tells
the direction), 0 requires the exact amount, up to 15; the default is 5. With
`IsPaymentMultiple` one invoice can be paid in several transactions: an
underpayment parks the order in `wrong_amount_waiting` (the remainder is
payable until one hour past `expired_at`), every payment fires
`invoice.wrong_amount_waiting`, and a payment arriving after the final status
comes as `invoice.late_payment`. The running progress rides on the webhook's
`ReceivedAmountCrypto` / `RemainingAmountCrypto` / `Payments` — and on the
`PayIn` record returned by `Create` / `Info` / `History`.

**How do I send a crypto payout (withdrawal) in Go?**
`c.Payouts.Execute(...)` with `Coin` / `Network` / `Amount` / `ToAddress`. Pass
`OrderID` as an idempotency key and use `WaitForPayout` to block until it's
confirmed. Works for native coins and ERC-20 / TRC-20 stablecoins (USDT, USDC).

**How do I send a mass / batch crypto payout?**
`c.Payouts.BatchExecute(...)` — up to 50 recipients in one signed request,
processed sequentially so the double-spend invariant holds.

Both `BatchEstimate` and `BatchExecute` return `BatchItemResult` items with
an optional `HTTPStatus` (`*int`, nil when omitted). `item.IsRetryable()` is
true only for `HTTPStatus` 502 or 429; retry execute items with the same `OrderID`.

**How do I call a smart contract (ERC-20, Uniswap) without encoding calldata?**
`c.Transactions.SignEVMCall(...)`, or `ERC20Transfer` for a token-transfer
one-liner. Give it a Solidity signature plus args and the SDK ABI-encodes the
`data` field for you.

**How do I transfer USDT on TON (a Jetton) in Go?**
`c.Transactions.JettonTransfer(...)` — pass the Jetton master, recipient, and
amount; the sender's Jetton wallet address and gas budget are resolved
automatically.

**How do I verify a Crypto Chief webhook signature?**
`cryptochief.VerifyWebhook(apiKey, body, r.Header)` with the raw body, or wrap a
typed handler with `cryptochief.WebhookHandler[...]`.

**Which blockchains does the crypto processing API support?**
Ethereum, BNB Smart Chain, Polygon, Tron, TON, Solana, Bitcoin, Litecoin,
Dogecoin, XRP and more — 25 chains in total. The constants live in `chains.go`.

**How do I name a wallet so I can tell them apart?**
Pass `Label` to `Wallets.Generate` — a human-readable name of up to 255
characters, on any wallet type, not just static ones. Leave it empty and it
stays off the wire.

```go
w, _ := c.Wallets.Generate(ctx, &cryptochief.GenerateWalletRequest{
    WalletType:          cryptochief.WalletTypeStatic,
    ChainFamily:         cryptochief.FamilyEVM,
    MasterWalletAddress: masterAddress,
    Label:               "customer 4242",
})
```

Rename it afterwards with `c.Wallets.SetLabel(ctx, address, name)`, or
`c.Wallets.ClearLabel(ctx, address)` to take the name away — clearing sends
`label` as an empty string rather than omitting the field, which is what the
platform reads as "no name".

```go
c.Wallets.SetLabel(ctx, depositAddress, "customer 4242")
c.Wallets.ClearLabel(ctx, depositAddress)
```

Every wallet type can be renamed, master wallets included; a name over 255
characters comes back as `LABEL_TOO_LONG`. The name is on every response that
describes a wallet — generation, info, the list, and the updates themselves — as
`w.Label`, empty when the wallet has none.

**How do I move a deposit wallet to a different master wallet?**
`c.Wallets.RebindMaster(ctx, address, newMaster)` re-points a transit or static
wallet at another master of the same project and chain family:

```go
w, err := c.Wallets.RebindMaster(ctx, depositAddress, newMasterAddress)
// w.MasterWalletAddress is the master the next sweep will settle to.
```

It moves no money. It changes where the **next** sweep settles — including
sweeps already queued — while anything already swept stays on the previous
master. Re-binding to the master a wallet is already on is a no-op that returns
200, so the call is safe to repeat. Master wallets cannot be re-pointed, and a
frozen master is refused.

**How do I change a static wallet's deposit webhook after creating it?**
`c.Wallets.SetCallbackURL(ctx, address, url)`, and
`c.Wallets.ClearCallbackURL(ctx, address)` to remove it — clearing sends
`callback_url` as an empty string rather than omitting the field, which is what
the platform reads as "no webhook".

```go
c.Wallets.SetCallbackURL(ctx, depositAddress, "https://api.example.com/hooks/deposit")
c.Wallets.ClearCallbackURL(ctx, depositAddress)
```

Static wallets only — master and transit wallets have no deposit webhook and the
endpoint refuses them. A deposit that was already announced is not re-announced
to the new URL.

**How do I control when a deposit wallet is swept?**
`c.Sweeps.Settings(...)` reads the policy in force for one wallet and
`c.Sweeps.UpdateSettings(...)` changes it — sweep on arrival (`SweepModeMomentum`),
sweep once the balance reaches an amount (`SweepModeThreshold` plus
`ThresholdUSD`), or never on its own (`SweepModeOff`, force still works). The
read comes back in three layers — what will happen, what this wallet overrides,
and what it inherits from the project — so you can tell a value of your own from
an inherited one:

```go
mode, threshold := cryptochief.SweepModeThreshold, "250"
s, err := c.Sweeps.UpdateSettings(ctx, cryptochief.SweepSettingsUpdate{
    Address:      depositAddress,
    TypeWork:     &mode,
    ThresholdUSD: &threshold,
})
// s.Effective is the resolved policy; s.Effective.Source says which layer it came from.
```

Inheritance is per field: overriding the mode leaves the fee mode inherited. To
stop overriding a field, name it in `Fields` and leave its value nil.

**Who supplies the energy a TRON sweep burns?**
`GasSource` on the same settings, TRON only: `SweepGasSourceNative` has the
wallet burn its own TRX, `SweepGasSourceRented` has the platform supply the
energy and bill it to your API credits. It answers *what is bought*, where
`FeeMode` answers *who pays the network fees*, so it applies under any fee mode.

**Not setting it is not the same as setting `native`.** A wallet that has never
chosen one gets the platform default, which is `rented` — energy is supplied,
and billed, without anybody switching it on:

```go
gas := cryptochief.SweepGasSourceNative
s, err := c.Sweeps.UpdateSettings(ctx, cryptochief.SweepSettingsUpdate{
    Address:   depositAddress,
    GasSource: &gas, // burn the wallet's own TRX; omitting this changes nothing
})
// s.Effective.GasSource is always concrete — read it to see what will happen.
```

Read `s.Effective.GasSource` for what will actually happen. A `nil` in
`s.Override.GasSource` means only that this layer does not decide — inherited,
not switched off. To drop the override and inherit again, name `"gas_source"` in
`Fields` and leave it nil.

**How do I find one sweep in the history?**
`Status` narrows a page to a single sweep status, and `Search` matches a
substring of the wallet address, the sweep or gas-pump transaction hash, or the
task ID — on `WalletHistory` the wallet is already fixed, so search matches the
hashes and the task ID:

```go
page, err := c.Sweeps.History(ctx, cryptochief.SweepHistoryQuery{
    Status: cryptochief.SweepStatusSkipped,
    Search: depositAddress,
})
```

Leaving `Status` empty includes every status, `SweepStatusSkipped` ones among
them — a skipped sweep is a normal outcome (a balance under the threshold), not
a failure.

**How do I know a sweep actually settled?**
A sweep is settled when `Status` is `SweepStatusCompleted` and
`SweepConfirmations` is above zero (`Sweep.Settled`). While the sweep is
`SweepStatusBroadcasted`, `SweepConfirmations` rises. When it reaches
`RequiredConfirmations`, the sweep turns `SweepStatusCompleted` and the
`sweep.confirmed` webhook is sent once, with both numbers.

```go
page, err := c.Sweeps.History(ctx, cryptochief.SweepHistoryQuery{})
if err != nil {
    return err
}
for _, s := range page.Items {
    if s.Settled() { // completed and SweepConfirmations > 0
        // settled: book it
    } else if s.Status == cryptochief.SweepStatusBroadcasted {
        log.Printf("sweep %s in transit: %d/%d confirmations",
            s.TaskID, s.SweepConfirmations, s.RequiredConfirmations)
    }
}
```

**Not `CompletedAt`.** It is the broadcast time (for `waiting_gas`, failed and
skipped, when that status was recorded) and is not updated on completion; it is
not a settlement signal. Use `Status` with `SweepConfirmations` above zero, or
`ConfirmedAt` from `sweep.confirmed`.

**How many confirmations does a payout have?**
`Sources[].Confirmations` and `ServiceOperations[].Confirmations` are `*int`,
`nil` until the transaction is seen on chain. `PayoutInfo.Confirmations` is
`nil` until a source is sent, then the lowest count among the sources (`0` while
one is not in a block). `RequiredConfirmations` is optional too (`0` when not
sent). The same fields are on `Payouts.History`,
`Payouts.Execute` and the payout webhook, whose raw `Sources` and
`ServiceOperations` decode into `[]cryptochief.PayoutSource` and
`[]cryptochief.PayoutServiceOperation`.

Statuses: `queue`, `refueling`, `refuel_confirmed`, `sending`, `broadcasting`
(EVM), `in_mempool` (BTC family), `confirm_check`, `paid`, `system_fail`. A
payout reads `PayoutStatusConfirmCheck` until every source reaches
`RequiredConfirmations`, then turns `paid` and `payout.paid` is sent.
`WaitForPayout` defaults to a 90-minute timeout; a timeout is not a failed
payout.

```go
p, err := c.Payouts.Info(ctx, payoutUUID)
if err == nil && !p.IsTerminal() && p.Confirmations != nil {
    log.Printf("payout %s: %d of %d confirmations (lowest source)",
        p.UUID, *p.Confirmations, p.RequiredConfirmations)
}
```

**How many confirmations does a signed transaction have?**
`Confirmations` and `RequiredConfirmations` are always present on
`Transactions.Info`, `Execute`, `History` and the `transaction.*` webhook.
`Confirmations` is `0` until the transaction is in a block, then rises while the
status is `TxStatusBroadcasted`. At `RequiredConfirmations` the status turns
`TxStatusConfirmed`. Webhooks are sent only on final statuses, so poll
`Transactions.Info` to watch the count:

```go
t, err := c.Transactions.Info(ctx, txUUID)
if err != nil {
    return err
}
switch {
case t.Succeeded():
    // final: act on it
case t.Status == cryptochief.TxStatusBroadcasted:
    log.Printf("tx %s in the network: %d/%d confirmations",
        t.UUID, t.Confirmations, t.RequiredConfirmations)
case t.IsTerminal():
    log.Printf("tx %s ended %s: %s", t.UUID, t.Status, t.ErrorReason)
}
```

**How do I know a treasury withdrawal settled?**
Check `Status` for `WithdrawalStatusCompleted`, or call `Succeeded()`.
Statuses: `queue`, `refueling`, `refuel_confirmed`, `broadcasting` (EVM),
`sending`, `in_mempool` (BTC family), `confirm_check`, `completed`, `failed`
(see `ErrorReason`). A withdrawal stays in `confirm_check` until its
transaction reaches `RequiredConfirmations`, then turns `completed`.
`Confirmations` is `*int`, `nil` until the transaction is in a block;
`RequiredConfirmations` is always present. Withdrawals send no webhooks.

```go
w, err := c.Withdrawals.Info(ctx, withdrawalUUID)
if err != nil {
    return err
}
switch {
case w.Succeeded():
    // settled: book it
case w.Status == cryptochief.WithdrawalStatusConfirmCheck && w.Confirmations != nil:
    log.Printf("withdrawal %s on chain: %d/%d confirmations",
        w.UUID, *w.Confirmations, w.RequiredConfirmations)
case w.IsTerminal():
    log.Printf("withdrawal %s %s: %s", w.UUID, w.Status, w.ErrorReason)
}
```

**Who pays for a sweep's gas?**
`FeeMode` on the sweep settings — but only when the deposit wallet cannot pay
for its own transfer. A wallet already holding enough of the chain's native coin
covers its own gas whatever the mode; the mode decides where a *shortfall* comes
from. `SweepFeeModeClient` takes it from your own master wallet,
`SweepFeeModeService` from the platform and **bills the cost to your API
credits**, and `SweepFeeModeMix` — the default — tries client first and falls
back to service when the master wallet cannot cover it.

**A payer gives me an address but not an order — how do I find their payment?**
`c.Wallets.PayInHistory(...)` lists every pay-in that used one deposit address.
A deposit wallet can serve several orders over its lifetime, and these are the
rows for it — the same `PayIn` records as `c.PayIns.History`, in the same paged
envelope:

```go
page, err := c.Wallets.PayInHistory(ctx, cryptochief.WalletPayInHistoryQuery{
    Address:  depositAddress,
    PageSize: 50,
})
```

The address is matched case-insensitively, so either spelling of an EVM address
works, and an address that is not your project's yields an empty page rather
than an error.

**Which coins could I turn on, and which are on already?**
`c.Blockchain.ContractsList(ctx)` is the platform's whole catalogue — every coin
and token on every network — and `c.Blockchain.ContractsAvailable(ctx, network)`
is what this project can be paid in right now. Both return the same items, so
`IsTest` separates the test-network assets from the real ones and `ChainFamily`
tells you which protocol an asset belongs to; a native coin's `Contract` is the
empty string. `c.Blockchain.SupportedChains(ctx)` is one level below that: the
chains the platform's scanner is connected to at all.

**How do I keep test payments off real chains?**
Set `Environment` on `PayIns.Create` to `cryptochief.EnvironmentTestnet` or
`EnvironmentMainnet`. It constrains the asset the platform picks when you have
not named a concrete network — fiat mode and `ANY` — so an unconstrained pick
cannot put a real payment on a test chain. Omit it to use the project's default.

**How do I avoid floating-point rounding bugs with crypto amounts?**
Never use `float64`. Convert with `cryptochief.HumanToBase` / `BaseToHuman`,
which are backed by `math/big`.

## Documentation

**Full guides, tutorials, and recipes → [docs-sdk.crypto-chief.com/processing/go](https://docs-sdk.crypto-chief.com/processing/go)**

Reference material:

- API reference (auto-generated from source): [pkg.go.dev](https://pkg.go.dev/github.com/crypto-chiefs/cryptochief-crypto-processing-go)
- REST / HTTP API: [docs-processing.crypto-chief.com](https://docs-processing.crypto-chief.com)

## Contributing

PRs welcome. Please run `go test -race ./...` and `go vet ./...` before
opening; new endpoints should come with a test that exercises the wire
shape through `httptest`.

## License

MIT — see [LICENSE](LICENSE).
