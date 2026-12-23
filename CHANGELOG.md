# Changelog

## 0.9.12 - 2026-12-23

### Changed
- The wallet depends on `stellar-ios-mac-sdk` 3.19.0 and behaves as in 0.9.11. `stellar-ios-mac-sdk` 3.19.0 changes its smart accounts; an app that uses them directly follows the SDK's [migration guide](https://github.com/Soneso/stellar-ios-mac-sdk/blob/3.19.0/docs/migration/3.19.0.md).

### Deprecated
- The wallet SDK. It will no longer be maintained after 2027-01-01, and no further releases are planned. Use `stellar-ios-mac-sdk`, on which it is built.

## 0.9.11 - 2026-12-11

### Changed
- The wallet depends on `stellar-ios-mac-sdk` 3.18.0. Code that reads Horizon through `Stellar.server` or the errors the wallet rethrows meets its changes: response members whose optionality changed, new response and error members, and corrected decoding and paging.

### Fixed
- `Stellar.submitTransaction`, for transactions and fee bump transactions, and `submitWithFeeIncreaseAndSignerFunction` return true when the network applied a transaction whose ledger bounds have no maximum. In 0.9.10 with `stellar-ios-mac-sdk` 3.17.0, they threw `HorizonRequestError.parsingResponseFailed` for such a transaction.

## 0.9.10 - 2026-11-27

### Changed
- The wallet depends on `stellar-ios-mac-sdk` 3.17.0, which keeps decoded transactions as written and refuses to encode a value over its XDR limit.

### Fixed
- `TxBuilder.build()` throws `ValidationError.invalidArgument` with the SDK's reason for a value over its XDR limit, such as a text memo over 28 bytes, and leaves the source account's sequence number unchanged. `Stellar.makeFeeBump` throws the same for such an inner transaction. With `stellar-ios-mac-sdk` 3.17.0, signing a transaction that holds such a value stops the app if it was created without these two functions or changed after them.
- `Stellar.decodeTransaction` keeps a V0 envelope as V0 and keeps as written a fee not divisible by the operation count, a signer weight over 255, and extended preconditions that set nothing beyond time bounds. The inner transaction of a fee bump keeps the same values; in 0.9.9 `toEnvelopeXdrBase64()` returned all such envelopes changed.
- Envelopes with an inflation operation or a text memo that is not valid UTF-8 decode with `Stellar.decodeTransaction` and pass the SEP-7 `xdr` check. In 0.9.9 `decodeTransaction` returned `.invalidXdrErr` for them and the check reported "Invalid 'xdr' parameter value". Text memos, contract strings, and function names keep their bytes, other XDR strings keep a leading byte order mark, and transactions from `Stellar.server` read a text memo from `memo_bytes`.
- `Stellar.decodeTransaction` returns `.invalidXdrErr` and the SEP-7 `xdr` check fails for a non-zero padding byte, an optional-value flag other than 0 or 1, or a value over its maximum length. In 0.9.9 an envelope with such padding decoded.
- `Sep10.authenticate` throws `GetJWTTokenError.validationErrorError(.invalidMemoType)` for a challenge with a text memo that is not valid UTF-8 and accepts the server signature of a V0 challenge with more than one operation. In 0.9.9 the first threw `.parsingError`, and the second failed with `.invalidSignature` when its fee was not zero.

## 0.9.9 - 2026-11-15

### Changed
- The wallet depends on `stellar-ios-mac-sdk` 3.15.0, which refuses a secret seed given as an account id, pool id, or transaction hash in its Horizon requests, including those made through `Stellar.server`.

### Security
- `AccountService.accountExists`, `AccountService.getInfo`, `Stellar.fundTestNetAccount`, `Stellar.findStrictSendPathForDestinationAddress`, and `Stellar.findStrictReceivePathForSourceAddress` refuse an address that starts with `S` or `s`, as a secret seed does, with a `HorizonRequestError.badRequest` that names the kind of value, never the value, and send no request. In 0.9.8 the value went into the request URL.

## 0.9.8 - 2026-10-25

### Changed
- The wallet depends on `stellar-ios-mac-sdk` 3.14.0, which reads the muxed destination of Horizon 30 contract credited effects and refuses muxed contract addresses (`W...`) where a Soroban call needs a contract address.

### Fixed
- `Stellar.decodeTransaction` returns `.invalidXdrErr` for an envelope whose sequence number is `Int64.min`. It returns the same when a payment, path payment, offer, clawback, or set trustline flags operation holds an asset code that is empty, too short for its type, or not UTF-8. Both checks also cover the inner transaction of a fee bump envelope. SEP-7 validation and parsing of the `xdr` parameter reject such envelopes. In 0.9.7 decoding such an envelope crashed the app.
- The stellar.toml loads of `Anchor`, `Sep10.authenticate` with a client domain, and `Recovery.sep10Auth` run asynchronously. They throw `TomlFileError.invalidToml` after 30 seconds and for a file larger than 100 KB (102,400 bytes, the SEP-1 limit). `Sep7.isValidSep7SignedUrl` reports "Invalid toml at origin domain" in these cases. In 0.9.7 the load blocked a thread until the download ended and accepted files of any size.

## 0.9.7 - 2026-10-16

### Changed
- The wallet depends on `stellar-ios-mac-sdk` 3.13.0, which adds muxed contract addresses (`W...`, CAP-0084), the ML-DSA cost types (CAP-0087) and millisecond ledger close times (CAP-0088) to the XDR definitions.
- Envelopes that carry a muxed contract address decode with `Stellar.decodeTransaction` and pass the SEP-7 `xdr` check. In 0.9.6 they returned `.invalidXdrErr`.

### Fixed
- `Stellar.decodeTransaction` validates the order of the two credit assets of a liquidity pool share as stellar-core does: by type, then code, then the issuers' raw 32-byte public key bytes. An envelope in that order decodes, and the reversed pair returns `.invalidXdrErr`. SEP-7 validation and parsing of the `xdr` parameter follow the same rule. In 0.9.6 the issuers were compared as strkey text, so some correctly ordered pool shares failed to decode.

## 0.9.6 - 2026-10-01

### Changed
- Updated the `stellar-ios-mac-sdk` dependency to 3.12.0, which runs the SEP-29 memo check on fee bump submissions and hardens XDR decoding.
- `Stellar.submitTransaction(signedFeeBumpTransaction:)` runs the SEP-29 memo check against the inner transaction. If the inner transaction has no memo and a payment, path payment or account merge destination requires one, the method throws `ValidationError.invalidArgument` ("account <id> requires memo") and does not submit, as `submitTransaction(signedTransaction:)` already did. Unless the inner transaction has a memo, the submission first loads the `G...` destination accounts of these operations from Horizon, once per account, and stops at the first one that requires a memo. A lookup failure other than 404 is handled like a failed submission: a timeout is retried and any other error is thrown as a `HorizonRequestError`. In 0.9.5 fee bump submissions were posted without the check.
- XDR that does not follow the Stellar XDR definitions is rejected: a non-zero `reserved` field in a fee bump or V0 envelope, and unknown public key or muxed account key types. For such input `Stellar.decodeTransaction` returns `.invalidXdrErr`, `Sep7.isValidSep7Url` and `Sep7.parseSep7Uri` reject the `xdr` parameter, and `Sep10.authenticate` throws `GetJWTTokenError.parsingError` for such a challenge. In 0.9.5 these envelopes decoded. Oversized array counts and length prefixes are rejected before memory is reserved. `Stellar.decodeTransaction` still returns `.invalidXdrErr`, and SEP-7 still reports invalid input. For a SEP-10 challenge, `GetJWTTokenError.parsingError` now carries `StellarSDKError.xdrDecodingError` for a count rejected by the new guard; in 0.9.5 it carried `XDRDecoder.Error.prematureEndOfData`. Later truncated reads can still produce `prematureEndOfData`. Envelopes that follow the definitions decode as before.

## 0.9.5 - 2026-09-15

### Changed
- Updated the `stellar-ios-mac-sdk` dependency to 3.11.0, which adds `SCValXDR.toNative()` and `SCAddressXDR.toStrKey()`, accepts an injected `URLSession` in the Soroban client layer, and carries the stellar-xdr `c40231c` definitions. All additions are opt-in; the wallet API and behavior are unchanged.

## 0.9.4 - 2026-08-25

### Changed
- Updated the `stellar-ios-mac-sdk` dependency to 3.10.0, which supports Protocol 28 (CAP-85 external references, Horizon v28.0.0).
- Strkey handling follows SEP-23 strictly (validated by `stellar-ios-mac-sdk`): corrupted or wrong-width account ids and secret seeds now throw at key pair construction instead of decoding silently.
- SEP-6: the fee request sends the amount as a plain decimal string; whole amounts carry no fractional part and one stroop goes out as `0.0000001`, no longer in scientific notation (fixed in `stellar-ios-mac-sdk`).

## 0.9.3 - 2026-08-04

### Changed
- Updated the `stellar-ios-mac-sdk` dependency to 3.8.1, which adds the CAP-0083 and CAP-0085 XDR definitions and hardens mnemonic generation (fails closed if secure random generation is unavailable).

## 0.9.2 - 2026-06-25

### Changed
- Updated the `stellar-ios-mac-sdk` dependency to 3.6.0.

### Fixed
- SEP-6: withdraw and withdraw-exchange types advertised in `GET /info` with no fields (for example `"cash": {}`) were dropped from the parsed `types` map. They are now retained with a nil value, so a field-less withdrawal type is no longer lost.
- `TxBuilder.strictReceive` (and `pathPay` with a `destAmount`) crashed when called without an explicit `sendMax`: the default value overflowed `Int64` during stroop conversion. The default is now the exact maximum amount.

### Testing and tooling
- Split the test suite into a unit target (`Tests/stellar-wallet-sdkUnitTests`, offline and mocked, run in CI) and an integration target (`Tests/stellar-wallet-sdkIntegrationTests`, live network and Docker, run locally). The unit suites are isolated from one another.
- Added an offline unit test suite; unit line coverage is approximately 95%.
- Added GitHub Actions CI and Codecov coverage reporting.

Earlier releases predate this changelog; see the git history for details.
