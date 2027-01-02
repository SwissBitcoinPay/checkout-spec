# Changelog

Versions of this specification and its vectors ([README](README.md#versions)). Each says what an
implementation must change to follow it.

## 1.2.1

Wording only: what the payment pages of the merchant's app share with this specification. An
implementation changes nothing.

- The first part `p` of a fragment of `/pay` marks those pages: no format of checkout link will use
  it ([SPEC.md §30](SPEC.md#30-checkout-links)).
- Those pages write leases in the merchant's registry too, without an invoice, from lots of their own
  ([SPEC.md §31](SPEC.md#31-on-chain-payments)).

## 1.2.0

The channel's `suspendedFrom` stops new orders ([SPEC.md §14](SPEC.md#14-reading-the-channel),
[§17](SPEC.md#17-creating-an-invoice)). The merchant's app writes it ahead of time (a year after the
merchant last checked its wallet's recovery phrase, or 30 days after it first asks), so that a shop takes no new payment once it is
past, without the merchant opening the app. An optional field: no new version of the channel, the
protocol stays 1.

- `createInvoice`: a channel whose `suspendedFrom` is at most now fails with a new error,
  `suspended` (retryable), right after the channel is read, before any other request. Its message
  is for the merchant (check the 12 recovery words in the sattle.me app); a shop tells its customer
  `Bitcoin payments are unavailable for now.` ([SPEC.md §5](SPEC.md#5-errors)).
- `merchant()`: a new field, `suspendedFrom` (an integer, or null), given during a suspension too.
- Nothing else changes: `getStatus`, `waitForPayment` and `findInvoices` go on, an invoice made
  before stays payable and checked, and the rest of its underpayment is still asked.
- A port that does not follow it yet ignores the field and goes on making invoices
  ([PORTING.md](PORTING.md#when-the-protocol-changes)).
- To follow it: read `suspendedFrom` in the channel, add `suspended` to the errors and
  `suspendedFrom` to the Merchant, pass `vectors/suspensions.json`.

## 1.1.0

The decimals of `currencies.json` are CLDR 49's ([SPEC.md §25](SPEC.md#25-prices-in-a-currency)),
the merchant's app's table: four currencies change.

- HUF, COP and IDR have 0 decimals (2 before): an order of `"1999.50"` HUF, COP or IDR is now
  `invalid_order` (`fiat`); `"1999"` and `"1999.00"` are `{minor: 1999, digits: 0}`. A shop whose
  prices in these currencies carry a fraction rounds them before it makes an order: an
  implementation never rounds a price.
- RSD has 2 decimals (0 before): every order valid before stays valid, `"10"` RSD is
  `{minor: 1000, digits: 2}`, and `"10.50"` RSD is valid.
- Invoices already declared keep their decimals: an order's earlier invoices are read as declared
  (§21), and the app reads their amounts exactly.
- To follow it: copy `currencies.json` (and an implementation's own copy of the table, if it has
  one), pass `vectors/fiat.json`.

## 1.0.0

First public version: version 1 of the protocol.

- `SPEC.md`: what an online shop's server does to take Lightning and on-chain payments for a
  sattle.me merchant: the integration key, the channel, relays and their complete reads, invoices
  and their declaration, an order's earlier invoices, payment checks, prices in a currency and
  rate sources, checkout links and redirect URLs, on-chain payments (deposit addresses, leases and
  their confirmation, one explorer: mempool.space, or the merchant's Bitcoin node that the channel
  names, with its fallback, and that the pages of checkout links read too when the merchant allows
  it; witnesses, replacements, the rest of an underpayment, the merchant's tolerance, the merchant's
  acceptance, counted when a majority of the merchant's relays hold it, and acceptance records),
  security and constants.
- `PORTING.md`: how to write an implementation in another language, in its own repository.
- `currencies.json`, the conformance vectors of `vectors/` with their schemas, the vectors of the
  merchant's app (`vectors/app/`) and the official NIP-44 vectors (`vectors/nip44/`).
- `manifest.json`: the SHA-256 of every file an implementation pins.
