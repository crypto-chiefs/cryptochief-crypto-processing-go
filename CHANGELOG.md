# Changelog

## [0.18.0] — 2026-12-21

- Automatic retries also cover HTTP 429 with `X-CC-Original-Status` 502, 503 or 504 and 429 with the code `PAYOUT_FUNDS_BUSY` or a code starting with `FAILED_TO_`; any other 429 is not retried. `IsRetryable` follows the same rule.
- `APIError.OriginalStatus`: the real status of a failure the gateway answered with another status (0 when the header is absent).
- `BatchItemResult.IsRetryable` is true for `http_status` 502 and 429.
- Error codes `CodePayoutFundsBusy`, `CodeFailedToFetchLockedFunds`.

## [0.17.0] — 2026-12-02

- Send the whole balance of a Bitcoin, Litecoin, Bitcoin Cash or Dogecoin wallet: `EstimateTransactionRequest.Full` quotes it without `Value`, and `EstimateTransactionResponse.Value` (base units, the amount to sign) and `Sendable` (native coin) carry the result.
- Error codes `CodeFullEstimateUnsupported`, `CodeValueNotAllowedWithFull`; with `Full`, `CodeInsufficientBalance` arrives as `INSUFFICIENT_BALANCE: spendable <n>, fee <n>` (without `Full` on Bitcoin, Litecoin, Bitcoin Cash and Dogecoin, `INSUFFICIENT_BALANCE: spendable <n>, required <n> including fee <n>`; a `Full` estimate returns the exact maximum to send in `EstimateTransactionResponse.Value`).
- Error code `CodeValueBelowDustLimit` (match by prefix): `Transactions.Estimate` and `Transactions.Sign` on Bitcoin, Litecoin, Bitcoin Cash and Dogecoin refuse `Value` below the network's minimum output (`VALUE_BELOW_DUST_LIMIT: value <n>, minimum <n>`, HTTP 400; 546 base units on BTC/LTC/BCH, 100000 on DOGE); a payout (`system_fail`) or withdrawal (`failed`) with such an amount finishes with `error_reason` `VALUE_BELOW_DUST_LIMIT`.

## [0.16.1] — 2026-10-26

- Solana account metas in contract calls are sent as `address`, the field the API reads. New field `SolanaAccount.Address`; `Pubkey` is deprecated and sent as `address`.

## [0.16.0] — 2026-10-21

- Optional `http_status` on batch payout estimate and execute items (`BatchItemResult.HTTPStatus`).
- `BatchItemResult.IsRetryable` reports whether an item can be retried: only `http_status=502`.

## [0.15.1] — 2026-10-19

- Error codes `CodeInsufficientBalance` (sentinel `ErrInsufficientBalance`), `CodeSimulationReverted` (match by prefix), `CodeURLCallbackHostNotAllowed`, `CodeURLCallbackSchemeInvalid`, `CodeURLCallbackInvalid`, `CodeCallbackURLInvalid`.

## [0.15.0] — 2026-10-05

- Automatic retries: 502, 503, 504 and network errors only; 500 is no longer retried. `IsRetryable` follows the same rule.

## [0.14.0] — 2026-10-01

- Multi-payment PayIn (`is_payment_multiple`): an invoice can be paid in several transfers; underpaid orders sit in `wrong_amount_waiting`, top-ups are accepted until `expired_at` + 1 hour, a partial timeout finalizes as `paid_less`; new webhook events `invoice.wrong_amount_waiting` (on every receipt) and `invoice.late_payment`; webhook payloads and `PayIn` models carry `is_payment_multiple`, `received_amount_crypto`, `remaining_amount_crypto` and `payments[]`
- `accuracy_payment_percent`: range extended to -1..15 (default 5); `-1` accepts any paid amount, the final status resolves by direction (`paid` / `paid_less` / `paid_over`)

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.13.0] — 2026-09-24

### Added

- `TxStatusCancelled` (`cancelled`): an EVM signature replaced by a newer one
  from the same address before it was executed. `TransactionInfo.IsTerminal`
  and `WaitForTransaction` treat it as final.
- `SignTransactionResponse.SupersededUUIDs`: the earlier unexecuted signatures
  from the same EVM address that the new one replaced.
- `CodeNonceGap`, `CodeNonceAlreadyUsed` (execute, with sentinels
  `ErrNonceGap`, `ErrNonceAlreadyUsed`) and `CodePreviousExecuteUnresolved`
  (sign; may arrive as `PREVIOUS_EXECUTE_UNRESOLVED: uuid=<uuid>`, match by
  prefix).

## [0.12.0] — 2026-09-19

### Changed

- **Breaking for direct callers of `SignHMACv1`:** it now returns the full
  `X-CC-Signature` header value (`v1=` + lowercase hex), matching
  `SignWebhookV1`. Requests sent through the client are unchanged — the
  transport no longer adds the prefix itself and puts the header value on the
  wire byte for byte as before.

### Added

- `SignatureV1Prefix` — the exported `"v1="` constant both signing helpers
  build their result with.

## [0.11.0] — 2026-09-19

### Added

- `Transactions.Estimate` — `POST /v1/transaction/estimate`, a fee quote for a
  would-be transaction WITHOUT signing or broadcasting anything and without
  leaving a record: the `Sign` request minus the callback, for the "can this
  wallet afford it" check. `EstimateTransactionResponse.Required` is the total
  native coin the from-wallet must hold — fee + value for a native transfer,
  fee alone for a token one. `EstimatedFeeFiat` / `RequiredFiat` are `""` when
  the USD rate is unavailable — an annotation, not a failure. On TRON the
  answer also carries a fee breakdown, empty on every other chain:
  `FeeExpected` (the probable burn given the wallet's current
  staked/delegated/rented energy pool — an expectation, not a guarantee; fund
  `EstimatedFee`, which prices an empty pool), `FeeLimit` (the on-chain cap
  written into the transaction; a native TRX transfer carries none), and the
  gross components `Energy` / `EnergyFee` / `BandwidthFee` / `ActivationFee`,
  which always sum to `EstimatedFee` (`ActivationFee` only on a native
  transfer to an address the chain has not seen yet). `TxTypeContract` is
  refused with `CodeContractEstimateUnsupported` — contract calls have no
  fee-quote mode. An infrastructure failure of the estimate itself answers
  502 `ESTIMATE_UNAVAILABLE`, which the client retries automatically.
- `Client.Energy` — TRON energy rental, charged to the same credits balance
  as every other paid call. `Quote` (free of charge) prices a rental and holds
  the price until it expires, publishing what burning TRX directly would cost
  (`BurnPrice*`) and the difference (`Saving*`) so the saving is checkable
  rather than claimed. `Rent` buys at the quoted (`QuoteRef`) or a fresh price
  and is SYNCHRONOUS: by the time it answers, the energy is delegated or the
  refusal reason is known — there is nothing to poll. `Order` reads an order
  by the idempotency key it was placed with. An Idempotency-Key is REQUIRED on
  `Rent` — set it with `WithIdempotencyKey`; without one the method refuses
  locally, because the key is what makes a retry after a timeout return the
  same order instead of buying the energy twice (the API's own refusal is
  `CodeIdempotencyKeyRequired`, HTTP 400).
- `Client.Native` — native-coin purchase (TRX, ETH, BNB, SOL, TON, ...) out of
  the platform's liquidity, delivered to any address and charged to the same
  credits balance. The price is the coins at the coin's rate plus the
  platform's transfer fee at the same rate — the transfer is part of what you
  pay for, so the receiver gets exactly `Amount`. `Quote` (free of charge;
  about 90 seconds, single-use), `Buy` (synchronous, Idempotency-Key required
  as above), `Order`. An expired or already-used quote is refused with
  `QUOTE_EXPIRED` / `QUOTE_ALREADY_USED` (409) and must be re-quoted.
- `EnergyOrderStatus*` / `NativeOrderStatus*` constants (`delivered`,
  `refused`, `unresolved`), `Settled` / `NeedsAttention` on both order types,
  and `ErrorCode` — the machine form of a refusal's `Error` sentence, for
  integrations that branch on a code. On a refused order the charge fields
  (`PriceUSD` / `Credits` / `TotalUSD` / `TxHash` / ...) stay off the wire
  rather than reading as "this was free".

### Changed

- A refused or unresolved energy/native order is a business outcome, not a
  transport failure: the API answers 502 (or 402, when the credits balance did
  not cover the order) / 409 with the ORDER ITSELF as the body, and `Rent` /
  `Buy` now return it as a regular `(*EnergyOrder, nil)` /
  `(*NativeOrder, nil)` — branch on `Status`, `Error` and `ErrorCode`. An
  `err` from these methods means no order exists. A 502 means nothing was
  bought or charged and is safe to retry — the client's default retry already
  does, made safe by the idempotency key; a 409 `NEEDS_ATTENTION` must NOT be
  retried, the order may already be bought supplier-side — resolve it with
  `Order` or support.
- `parseAPIError` reads `"error"` as a machine code only on a gateway envelope
  (one marked by `"ok":false` or a `"msg"`). A bare order view also carries an
  `"error"` string, but there it is the human reason and the code lives in
  `"error_code"` — previously such a body would have surfaced the sentence as
  `APIError.Code`. A body that is neither shape (a proxy error page, ...)
  falls back to `HTTP_<status>` with the body in `Raw`. This shape reaches an
  `APIError` only through `Client.Request`; `Rent` / `Buy` decode the order
  before it becomes an error.

### Fixed

- `.gitattributes` pins LF checkouts everywhere (`* text=auto eol=lf`): the
  signature test vectors are pinned by sha256, and a CRLF checkout on Windows
  changed their bytes, failing the vector tests on exactly the machines that
  needed them most. `*.bat` keeps CRLF.

## [0.10.0] — 2026-09-17

### Added

- HMAC-SHA256 v1 request signing: `X-CC-Timestamp`, `X-CC-Nonce`,
  `X-CC-Signature` on every attempt; `SignHMACv1`, `StringToSignHMACv1`,
  `HMACv1Input`, `ErrHMACv1LineBreak`; one clock correction on
  `SIGNATURE_TIMESTAMP_OUT_OF_RANGE`.
- `WithIdempotencyKey`, `IdempotencyKeyFromContext`, `ErrIdempotencyKey`: an
  `Idempotency-Key` header on every call made with the returned context,
  covered by the signature.
- `CodeBadAuthHeaders`, `CodeSignatureTimestampOutOfRange`,
  `CodeInvalidSignature`, `CodeSignatureReplayed`, `CodePayloadTooLarge`;
  sentinels `ErrBadAuthHeaders`, `ErrSignatureTimestampOutOfRange`,
  `ErrSignatureReplayed`, `ErrPayloadTooLarge`.
- `APIError.Code` and `server_time` are read from the white-label installation
  error format (`error.details.code`, `error.details.server_time`) as well as
  from the gateway format.
- HMAC-SHA256 v1 webhook verification: `VerifyWebhook`, `WebhookOption`,
  `WithWebhookTolerance`, `WithWebhookClock`, `ErrWebhookHeaders`,
  `ErrWebhookTimestamp`, `ErrWebhookSignature`, `SignWebhookV1`,
  `WebhookV1StringToSign`, `HeaderWebhookDelivery`, `HeaderTimestamp`,
  `HeaderSignature`.
- `WebhookHandler` accepts `...WebhookOption`.
- `Client.Request`: a signed request to any route under the configured base
  URL, with the HTTP method as a parameter. Reaches the routes the
  processing API does not have, such as the energy API's `GET /v1/balance`
  and `GET /v1/orders/{key}`.
- `ErrEmptyAPIKey`: an API key that is empty or made only of spaces and tabs
  signs nothing. Returned by `New`, `SignHMACv1` and `SignWebhookV1`, and by
  `VerifyWebhook` instead of a refusal sentinel.

### Changed

- **Breaking:** requests carry no `Signature` header. The body is the
  `encoding/json` output of the request struct, member order as declared;
  integers are sent exactly.
- **Breaking:** webhooks are verified with HMAC-SHA256 v1 over the raw body
  and the `X-Webhook-Delivery`, `X-CC-Timestamp`, `X-CC-Signature` headers.
  `WebhookHandler` answers 401 on a verification failure and 500 when the API
  key is empty.
- The route path is signed percent-decoded, the form the server reads:
  `/v1/orders/payout%2F8814` goes on the wire escaped and is signed as
  `/v1/orders/payout/8814`. No route of the processing API carries an
  escape, so no call changes.
- The method is upper-cased over `a`–`z` only; every other byte goes into the
  string to sign as it is.
- A request with no body carries no `Content-Type`.

### Removed

- **Breaking:** `Sign`, `CanonicalJSON`, `VerifyWebhookSignature` (use
  `VerifyWebhook`), `ErrInvalidSignature` (use `ErrWebhookSignature`),
  `WebhookHeader`, `WebhookDeliveryHeader` (use `HeaderWebhookDelivery`).

## [0.9.0] - 2026-09-15

### Added

- `RequiredConfirmations` on `Sweep`, `SweepWebhookEvent`, `PayoutInfo`,
  `PayoutWebhookEvent`, `TransactionInfo`, `TransactionWebhookEvent`,
  `Withdrawal`.
- `Confirmations` on `PayoutInfo` (lowest among sources), `PayoutSource`,
  `PayoutServiceOperation`, `PayoutWebhookEvent`, `TransactionInfo`,
  `TransactionWebhookEvent`, `Withdrawal`.
- `Sweep.Settled`: `Status` is `SweepStatusCompleted` and `SweepConfirmations`
  is above zero.
- `PayoutInfo`: `UserID`, `AmountRequested`, `AmountToReceive`, `FeeInfo`,
  `CompletedAt`, `ServiceOperations` (type `PayoutServiceOperation`).
- `PayoutSource`: `Network`, `AmountCrypto`, `NeedRefuel`, `RefuelAmount`,
  `EstimatedFee`, `EstimatedFeeFiat`, `FeePaid`, `FeePaidFiat`, `TxID`.
- `PayoutFeeInfo`: `LimitFiat`, `LimitCurrency`, `TotalFeePaidFiat`.
- `PayoutStatusRefueling`, `PayoutStatusRefuelConfirmed`, `PayoutStatusSending`,
  `PayoutStatusBroadcasting`, `PayoutStatusInMempool`, `PayoutStatusConfirmCheck`.
- `TransactionInfo`: `CompletedAt`, `ErrorReason`.
- `Withdrawal`: `NeedRefuel`, `RefuelTxHash`, `RefuelStatus`, `ErrorReason`,
  `EstimatedFeeFiat`, `ActualFeeFiat`, `FeeMode`, `CompletedAt`.
- `WithdrawalStatus*` constants, `Withdrawal.IsTerminal`, `Withdrawal.Succeeded`.
- Example `examples/withdrawal_status`.

### Changed

- **Breaking:** a payout turns `paid`, a transaction `confirmed`, a sweep and a
  withdrawal `completed` only at `RequiredConfirmations`; set
  `PollOptions.Timeout` to cover that depth.
- **Breaking:** `Sweep.CompletedAt` is the broadcast time (for `waiting_gas`,
  `failed`, `skipped`: when that status was set); use `Sweep.Settled`.
- `WaitForPayout` default `Timeout` is 90 minutes. A timeout does not mean the
  payout failed: do not resend it.

### Deprecated

Not sent by the API:

- `PayoutInfo.Network`, `Coin`, `Amount` (use `AmountRequested`), `TxID` (use
  `Sources[].TxID`), `URLCallback`, `UpdatedAt` (use `CompletedAt`), `Error`.
- `PayoutSource.Amount` (use `AmountCrypto`).
- `PayoutFeeInfo.EstimatedCoin`, `EstimatedAsset`.
- `TransactionInfo.Coin`, `SignedTxHex`, `Nonce`, `ActualFee`, `ActualFeeFiat`,
  `UpdatedAt` (use `CompletedAt`), `Error` (use `ErrorReason`).
- `Withdrawal.Contract`, `AmountFiat`, `UpdatedAt` and `ConfirmedAt` (use
  `CompletedAt`), `Error` (use `ErrorReason`); `WithdrawalStatusCancelled`.

## [0.8.0] - 2026-09-03

### Added

- `Client.Webhooks` — the platform's OUTBOUND webhooks, the deliveries it made to
  your endpoint. `Info` reads one delivery: status, every attempt with the HTTP
  status, duration, and **the body your endpoint answered** (capped, with a
  truncation flag), and the payload that was sent. `Resend` re-fires one
  delivery; `ResendStaticDeposit` re-fires the newest webhook of a static
  deposit by the deposit's own uuid. Same routes, bodies and refusal codes as
  the white-label platform (`/v1/webhooks/info`, `/v1/webhooks/resend`,
  `/v1/static-deposits/resend`), so one integration runs against either.
- `WebhookDeliveryHeader` (`X-Webhook-Delivery`) — the delivery uuid now rides
  on every webhook the platform sends. It is constant across attempts and
  resends of one delivery, so it doubles as your receiver's idempotency key,
  and it is the argument the new methods take. **Keep it when you log a
  webhook** — the API has no listing of deliveries, so it is the only way to
  name one afterwards.
- Refusal codes `CodeDeliverySuperseded`, `CodeDeliveryInFlight`,
  `CodeResendTooSoon`, `CodeNoDeliveries`, and `CodeNotFound`. A superseded
  delivery — one with a newer event for the same object — cannot be resent:
  re-sending `invoice.in_mempool` after `invoice.paid` would tell your system
  the order went backwards. The refusal names the newer event; resend that.

### Notes

- A resend on this platform is **synchronous**: the POST to your endpoint
  happens before the answer, so `Queued=true` arrives with `Status` already
  `delivered` or `failed` for that attempt, and `NextAttemptAt` is never set.
- A successful manual delivery is billed as `/v1/webhook/resend`; a refused one
  is not. `Info` is priced like the other reads.

## [0.7.0] - 2026-09-02

### Added

- `Wallets.PayInHistory` — `POST /v1/wallets/history`, every pay-in that used
  one deposit address. A deposit wallet can serve several orders over its
  lifetime, and this is the list of them, for when a payer gives you the address
  but not the order. The rows are the same `PayIn` records and the same
  `HistoryMeta` page as `PayIns.History`, not a parallel type. The address is
  matched case-insensitively, so either spelling of an EVM address works, and
  an address that is not your project's yields an empty page rather than an
  error.
- `Currencies.Fiats` — `POST /v1/currencies/fiats`, every fiat the platform can
  price an order in and quote a rate against: the codes to populate a currency
  selector with, and the values `Currencies.FiatToCrypto` and a FIAT-mode
  pay-in's `Currency` accept. Like `/v1/blockchains/list` it answers with a bare
  JSON array rather than the usual `{"items": …}` envelope, so the method
  returns a `[]FiatCurrency`.
- `Currencies.Cryptos` — `POST /v1/currencies/cryptos`, every crypto ticker the
  platform has a rate for, against USDT, with `ByExchange` saying which exchange
  carries which — the map `ConvertRequest.Provider` picks from.

  **Rate availability is not payment availability.** A ticker here is one the
  platform can put a price on; it says nothing about whether the project takes
  deposits, sweeps or payouts in it. That list is
  `Blockchain.ContractsAvailable`, and an asset picker built from this one
  offers customers assets orders will refuse.
- `Blockchain.SupportedChains` — `POST /v1/blockchains/list`, the chains the
  platform's scanner is currently connected to. It answers with a bare JSON
  array rather than the usual `{"items": …}` envelope, so the method returns a
  `[]SupportedChain`. `Name` is the CHAIN code; `Type` is the scanner's
  lowercase protocol family (`"evm"`, `"tron"`), which is not the `ChainFamily`
  spelling (`"EVM"`) responses elsewhere carry.
- `Blockchain.ContractsList` — `POST /v1/blockchain/contracts/list`, every coin
  and token the platform supports on every network, whatever this project has
  enabled: the catalogue to build a "which assets could we turn on" picker
  from. Same `AvailableContract` items as `Blockchain.ContractsAvailable`.
- `ChainFamily` and `IsTest` on `AvailableContract`. Both are sent by the
  catalogue and by the project's own list and were being dropped, so a picker
  had no way to tell a devnet asset from a real one. A native coin's
  `Contract` stays the empty string it arrives as.
- `Status` and `Search` on `SweepHistoryQuery` and `SweepWalletHistoryQuery`.
  `Status` narrows a page to one sweep status; left empty, every status is
  included, `skipped` ones among them. `Search` is a substring match — on the
  project-wide history it matches the wallet address, the sweep and gas-pump
  transaction hashes and the task ID; on the wallet variant, the hashes and the
  task ID.
- `GasSource` on the sweep settings, in all three layers and on the write:
  `SweepPolicy.GasSource` (concrete on `Effective`, so reading it tells you what
  will actually happen), `SweepOverride.GasSource` (a `*string`, `nil` meaning
  this layer does not decide — inherited, not switched off) and
  `SweepSettingsUpdate.GasSource`. `"gas_source"` is now accepted in the
  `Fields` mask, which is how the override is dropped so the wallet inherits
  again. `SweepGasSourceNative` and `SweepGasSourceRented` name the two values.

  It is TRON-only, and it answers a different question from `FeeMode`: what is
  bought for the transfer, not who pays its network fees. **Not setting it is
  not the same as setting `native`.** A wallet that has never chosen one gets
  the platform default, which is `rented` — the platform supplies the energy and
  bills it to your API credits, under any fee mode, without anybody having
  switched it on. Send `SweepGasSourceNative` explicitly to have the wallet burn
  its own TRX.

### Fixed

- `AvailableContract.IsTest` no longer carries `omitempty`. It is a `bool`, so
  the tag dropped `is_test: false` whenever a row was re-marshalled — collapsing
  "this is a mainnet asset" into "the field is absent", on the one field that
  separates a test asset from a real one. A mainnet row now re-serialises as
  `"is_test": false`. No other bool added in this release was affected: the
  `omitempty` bools on `EstimatePayoutRequest` are request fields, where
  omitting a false is the intended wire shape.
- `Blockchain.SupportedChains`, `Currencies.Fiats` and `Currencies.Cryptos`
  tolerate a `null` body. The three services build their result from a Go slice,
  so an **empty** result marshals as a literal `null` rather than `[]`. A method
  whose signature promises a list must answer that with an empty list, and these
  now do: `SupportedChains` and `Fiats` return an empty, non-nil slice, and
  `Cryptos` returns `Tickers`, `ByExchange` and every list inside `ByExchange`
  usable and empty — so `ByExchange` can be assigned to and not only read.
  Nothing errors, nothing decodes short, and re-marshalling a result writes `[]`
  and `{}` rather than passing the `null` on.
- The README's payout-webhook sample no longer reads `evt.TxID`, a field
  `PayoutWebhookEvent` has never had — the sample did not compile. A payout can
  draw on several source wallets, so the platform sends one `txid` per entry in
  `sources` and no top-level hash; the sample now says so and logs fields that
  exist.

### Changed

- The `SweepFeeMode*` doc comment described the wrong thing. The fee mode does
  not say who pays for a sweep outright: a deposit wallet holding enough of the
  chain's native coin pays for its own transfer whatever the mode, and the mode
  only decides who covers a **shortfall**. `client` takes it from your own master
  wallet — not from the swept wallet. `service` has the platform supply it **and
  bills the cost to your API credits**, which the comment omitted entirely.
  `mix` is **the default**, and it tries `client` first and falls back to
  `service` when the master wallet cannot cover it — it does not fund the gas
  from a service wallet and reclaim it from the sweep, which is what the comment
  claimed. Constants and wire values are unchanged.
- `Sweep.CompletedAt` is documented as what it is: stamped when the sweep reached
  a **terminal outcome, failures and skips included**. "Absent while still in
  flight" was true and dangerously incomplete — a failed sweep is not in flight
  either, so it carries `completed_at` too, and a reader who took presence for
  settlement would book a failed sweep as money received. That is why the sweep
  webhook carries a separate `ConfirmedAt` instead of reusing it. To tell
  settlement apart, check `SweepConfirmations` is above zero, or take
  `ConfirmedAt` from the `sweep.confirmed` webhook.

## [0.6.0] - 2026-09-02

### Added

- `Label` on `GenerateWalletRequest` and on every wallet response — a
  human-readable name of up to 255 characters ("hot wallet EU", "customer
  4242") for your own bookkeeping, on any wallet type rather than static ones
  only. It carries no routing meaning, is omitted from the wire when empty,
  and reads back as `w.Label` from generation, info, the list and the update
  calls alike.
- `Wallets.SetLabel` — `POST /v1/wallets/label`, renames a wallet after it has
  been created and returns the wallet as it stands afterwards. Master, transit
  and static wallets can all be renamed. An empty label is a value rather than
  an omission: it goes on the wire as `""` and takes the name away, which
  `Wallets.ClearLabel` spells out.
- `Wallets.SetCallbackURL` — `POST /v1/wallets/callback-url`, sets or clears
  the deposit webhook of a static wallet after creation, so a per-customer
  address no longer has to be re-created to move its callback. Static wallets
  only; an empty URL is likewise sent as `""` and clears the webhook, which
  `Wallets.ClearCallbackURL` spells out. The new URL applies to deposits
  announced from here on, not to ones already announced.
- `Wallets.RebindMaster` — `POST /v1/wallets/rebind-master`, re-points a
  transit or static wallet at another master of the same project and chain
  family. It moves no money: what changes is where the next sweep settles,
  including sweeps already queued but not yet sent. Idempotent — re-binding a
  wallet to the master it already has succeeds and changes nothing.
- `CodeLabelTooLong` (`LABEL_TOO_LONG`) — the code returned for a wallet label
  over 255 characters.

### Fixed

- Error codes the API gateway decides itself now reach the caller in
  `APIError.Code`. Those refusals put the machine code in the response's
  `error` field and an English sentence in `msg`, and the SDK read `msg`
  first — so `LABEL_TOO_LONG`, `INSUFFICIENT_CREDITS`, `DEBT_LIMIT_EXCEEDED`,
  `INVALID_PARAMS`, `UNKNOWN_FIELD`, `RATE_LIMITED` and the rest arrived as
  prose and never matched their constant. `Code` now takes `error` unless it
  is the generic `SERVICE_ERROR`, in which case the code is in `msg` as
  before. The `Code*` constants and the `errors.Is` sentinels work against
  both shapes; `Message` still carries the human sentence and `Raw` the whole
  body.

  If you worked around this by matching on the message text — comparing
  `Code` against `"label is longer than 255 characters"`, or digging the code
  out of `Raw` yourself — you will now get the machine code instead, and the
  comparison against the constant is the one to keep.

## [0.2.0] - 2026-08-18

### Added

- `Credits` service with `Balance` — `POST /v1/credits/balance`, the
  free-of-charge billing endpoint returning the project's credits / USD
  balance (USD can be negative on postpaid projects), the postpaid flag and
  debt limit, and the gas-operations gate state (`can_execute_gas_operations`,
  `gas_ops_min_credits`).
- `Credits.Topup` — `POST /v1/credits/topup`, creates a billing invoice
  (USDT/USDC, USD-pegged, max 100000) and returns a hosted payment link;
  optional `url_success` / `url_error` browser redirects are omitted from the
  wire when empty. Free of charge, rate-limited 60 req/min.
