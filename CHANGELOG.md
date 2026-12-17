# Changelog

All notable changes to Trustap Components for Android for Kijiji
(`com.trustap:kijiji_components_android`) are recorded here. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions
follow [Semantic Versioning](https://semver.org/). A release moves the
Unreleased entries under its version and date.

## [Unreleased]

## [1.4.0] - 2026-12-17

### Added

- `buyerAddresses` on `TrustapPaymentElementOptions` (`TrustapSavedAddress`:
  a `TrustapDeliveryAddress` and an optional label), settable with
  `update`: the buyer's saved addresses, the preferred first. The delivery
  step lists them above the address form ("Saved addresses", "New
  address"); choosing one fills the form, which stays editable, an edit
  makes it "New address", and a step that opens empty takes the first. An
  entry the form would refuse is dropped silently, as is a repeat of an
  earlier address (whatever its label); at most 10 are offered. Never sent as they are, emitted or kept on the device;
  the address chosen goes out as `params.delivery`, as one typed. The
  step's `savedAddresses` and `selectedSavedAddress`, and the payment
  component's `selectSavedAddress` and `selectNewAddress`.
- French copy (Canadian French) for the locales `fr`, `fr-CA` and any
  other `fr-*` (`TrustapL10n.fr`, `TrustapL10n.nativeFr`), the same as
  kijiji_ios's and kijiji_js's, including "Adresses enregistrées" and
  "Nouvelle adresse"; a bare `fr` formats amounts and dates as `fr-CA`.
  Before, French got English copy with French number formatting.

- `TrustapCheckout.itemHeader(session)` (`ItemHeader`: title, image URL,
  price) and `TrustapCheckout.summary(session)`; `summary(pricing, postage)`
  and `Row.strikethroughAmount`: when the backend's delivery quote is the
  postage the pricing charges and a promotion lowered it, the "Shipping"
  row shows the price before the promotion struck through, as the delivery
  step did.
- README: what the proxy passes in `params.listing` (`title`, `image_url`,
  `shipping`).

### Fixed

- The checkout's item header draws the listing's `image_url` (the partner
  backend's snake_case) even when an empty or unusable `imageUrl` is beside
  it, drops the image instead of leaving a placeholder when it fails to
  load, leaves out an empty title, and wraps a long title to two lines
  before an ellipsis (one before).

## [1.3.0] - 2026-12-16

### Added

- Shipping (`fullshipping`), where Trustap provides the seller a prepaid
  label. The seller chooses it on the ad and Kijiji's backend sends it
  with the listing, so the host sets nothing: when `transaction.create`
  answers `409 delivery_required`, the payment component asks for the
  buyer's Canadian address and creates the purchase with
  `params.delivery`, on a new idempotency key. The checkout shows the
  address with "Change", and "Shipping: Included" for a shipping price the
  backend quoted that the purchase does not charge (never its amount, which
  the total leaves out); `TrustapDeliveryRequirement`, `TrustapDeliveryStep`,
  `TrustapDeliveryAddress`, `TrustapPostage`, and the payment component's
  `delivery`, `confirmedDelivery`, `setDeliveryAddress`,
  `continueDelivery` and `changeDelivery`.
- `delivery` on `TrustapPaymentSession` and `TrustapTransactionView`
  (`TrustapDelivery`: the mode, the buyer's address, the postage, and the
  seller's own address and whether they confirmed it). The transaction
  overview shows a "Delivery" card (the buyer's address to the buyer, the
  buyer "Shipping: Included" for a quoted price the transaction does not
  charge, the tracking details), "Shipped" and "Delivered" steps
  for every shipped order, and the seller a note that the shipping label
  is being prepared.
- The seller's "Ship from" card on the overview: the address the label is
  made out from, with "Confirm" and "Change" until they confirm it
  (`transaction.confirmSellerAddress`; the action
  `TrustapActionCode.ConfirmSellerAddress`, the overview's
  `confirmSellerAddress`, `changeSellerAddress`, `setSellerAddress`,
  `saveSellerAddress`, `cancelSellerAddressChange`, `sellerAddressDraft`,
  and `TrustapOps.confirmSellerAddress`, which sends `seller_address`
  top-level beside `transaction_id`). The seller's phone number is
  optional (`TrustapDeliveryAddress.isValidSellerAddress`).
- An unpaid purchase reopened later can change its address: "Change"
  starts the step from the address the backend holds
  (`TrustapPaymentElement.canChangeDelivery`).
- The payment component recovers when the purchase can no longer take the
  address on its key: `idempotency_key_reused` and `invalid_delivery_mode`
  ask again on a fresh key without it, `postage_changed` sends it again on
  a fresh key, and a second `delivery_required` right after the address
  was given is a failure to show ("Shipping could not be set up for this
  purchase"), not the step again. `409 invalid_state` (the payment
  started since) asks again on the same key without the address and
  shows the stored delivery with "the delivery can no longer be changed".
- `TrustapDeliveryRequirement.currency` and `homeCarrier`: the home
  estimate is the rate of the listing's only carrier, as the backend
  quotes it. The delivery step shows it as "Shipping estimate".
- "Pay" on a purchase that ships reads it again first and pays only while
  the backend stores the delivery the checkout shows; changed by another
  checkout, the checkout shows the stored delivery and says so
  (`TrustapDelivery.revision` from `delivery_revision`,
  `TrustapPaymentElement.isCheckingDelivery`,
  `TrustapCheckout.checkDelivery`).
- `deliveryRequirement` on `TrustapPaymentSession` and
  `TrustapTransactionView` (`delivery_requirement`): "Change" on an unpaid
  purchase starts the step from what the listing needs now.

### Changed

- Concurrent creates with different addresses are separate requests; a
  create whose checkout moved on is never sent.
- A purchase the backend made without the address (the listing stopped
  shipping) shows the ordinary checkout.
- A legacy address's `number` is read into `address_line_2`, never put
  before the street address.
- A `fullshipping` order's postage pays for the label: the seller's "You
  receive" and the orders list no longer count it
  (`TrustapTransactionView.sellerReceivesPostage`).

## [1.2.1] - 2026-12-07

### Changed

- Internal cleanup of the transactions list. No change to how it behaves.

## [1.2.0] - 2026-12-04

### Added

- `TrustapTransactionView.lastEventAt`: when the backend last recorded
  something new about the transaction (`last_event_at`, beside each
  transaction of `transaction.list`), and `updatedAt()`, the moment the list
  places the row by: that, else when it was made. `TrustapOrders.sorted`
  puts views in the list's order. The view's constructor takes
  `lastEventAt` last, null by default.
- `TrustapOrdersState.append` takes the token its page was asked for with
  (`fetchedWith`; by default the one the list ends on), and drops a page
  asked for with any other.

### Changed

- "Your orders" lists the Trustap transactions by last update, most recent
  first, as the backend now does: an order that changes goes from its place
  to the top when the first page is next fetched, never listed twice. It is
  fetched on a pull to refresh, every `pollInterval` while a loaded row can
  still change (or there is none), and when the list comes back in sight
  when it is due (below). The date on a row is the day of that update,
  where it was the day the order was made. From a backend that does not
  send `last_event_at`, the order and the dates are as before.
- The list polls every 60 seconds by default (`pollInterval`,
  `TrustapOrders.DEFAULT_POLL_INTERVAL`), where it was 15; a host's own
  value still holds, at least 5 seconds, and 0 still turns polling off. It
  polls only while it is on screen and the app is in the foreground (its
  lifecycle at least STARTED), never in the background. The interval counts
  from the first page's last fetch, whatever asked for it. A poll is never
  made while a first page is on its way. A pull to refresh still fetches at
  once, and a poll that fails still keeps the rows.
- Back in sight (mounted again: a tab switch, a screen popped back to; or
  on screen when the app returns to the foreground) the list keeps its rows
  and fetches its first page at once only when the last fetch is
  `pollInterval` old or more (always, with polling off), or a payment
  Trustap confirmed (`payment:succeeded`) or an action
  (`transaction:action`) went through a component of the same `Trustap`
  instance since that fetch was asked for. Otherwise it fetches nothing
  and the next poll comes the rest of the interval later; it was fetched
  on every mount. Then the interval counts from there, with no burst for
  the intervals missed. A list mounted without rows (the first time, or
  after the first page failed) always loads. The mount reads whether the
  app is in the foreground from the view's lifecycle, so a list first
  mounted in the background fetches nothing until the app is in the
  foreground.
- Among rows of the same moment the greater transaction id comes first, as
  the backend lists them (`TrustapOrders.merge`, `TrustapOrdersState.views`);
  they kept the order they came in.
- `TrustapTransactionPage` reads the page token from `next_cursor`, then
  from `next_before_transaction_id` and `next_before_id` as before.
  `nextBeforeTransactionId` holds it, and `listTransactions(before:)` sends
  it back unchanged in `params.before_transaction_id`: it is a place in the
  list now, not a transaction id, and is only ever handed back as it came.
- A refresh of the first page keeps the rows already in, even when only
  the first page is in: a new or changed order joins at the top and the
  rows it pushes down stay, where the first page fetched again used to
  replace them. `TrustapOrdersState.refresh` starts over only when
  nothing is in yet or in the cases below.
- When none of the first page's rows is one the list already has unchanged
  (ten or more orders changed between two fetches), or the first page is
  the whole list, the list goes back to that page and loads the older ones
  again on scroll, instead of keeping rows that may no longer follow on.
- A page token the backend refuses (`invalid_cursor`,
  `unknown_before_transaction_id`) starts the list over from its first page,
  once, instead of leaving "Try again" at its end. A second refusal in a row
  is reported there as before.

### Fixed

- A background refresh that landed while the second page was on its way,
  with a new order on top, left the order pushed off the first page out of
  the list until it was opened again. With only the first page in, the
  refresh no longer replaces it: the order pushed off it stays, and the page
  on its way lands. When the refresh does start the list over (see above),
  the page asked for before it is dropped, and the next one is asked for
  from where the list ends now.
- An older page that landed after a refresh could put back the copy of an
  order from before a change the refresh had shown.
- While the list still had to start over (a tab or role change whose fetch
  failed), scrolling to its end asked for the next page of the previous
  list. Nothing older is asked for until the list has started over; if that
  fails with the rows left on screen, "Try again" at its end starts it over.

## [1.1.0] - 2026-11-30

### Added

- `TrustapTransactionOverviewElement.showBack`, `true` by default: `false`
  leaves the overview's "Back" out, with or without `onBack`, for a screen
  with its own way back or with none. It can change while the overview is on
  screen.

### Changed

- The Maven repository on GitHub is now the public
  `trustap/k_android_components`: Gradle reads
  `https://raw.githubusercontent.com/trustap/k_android_components/main` with
  no credentials. Change the repository URL and remove the credentials from
  the build; the coordinate `com.trustap:kijiji_components_android` stays,
  and `1.0.0` to `1.0.2` are there with the same AAR, POM and module
  metadata. The repository holds no sources jar.

### Fixed

- Without `onBack`, the overview's "Back" no longer goes by how the
  activity's back callbacks stood at the moment the overview's screen was
  being composed: it looks once that has run its course, before the first
  frame is drawn. A Compose `BackHandler` beside the overview, or a
  fragment's callback bound to its view's lifecycle, brings "Back" from the
  first frame rather than when the order has loaded; a fragment put on
  screen by a transaction, with nothing to go back to, no longer gets a
  "Back" while its order loads; and a "Back" whose callback has gone since
  does nothing rather than close the activity.

## [1.0.2] - 2026-11-16

### Fixed

- `createView` shows the component. It drew the `ComposeView`'s own content
  inside itself instead, so the first render ended in a `StackOverflowError`.

## [1.0.1] - 2026-11-16

### Fixed

- A payment session whose `transaction_id` is empty or blank is refused as an
  answer the SDK can't read (`TrustapError.Decoding`), like one without a
  `transaction_id`, instead of opening the payment sheet for a transaction
  that can't be named.

## [1.0.0] - 2026-10-30

### Added

- Trustap Components for Android, `com.trustap:kijiji_components_android`:
  four Jetpack Compose components (payment, the orders list, the transaction
  overview and identity verification) on the `do_action` backend contract,
  released as a Maven repository kept in git.
- `TrustapAppearance.kijiji`, Kijiji's look: primary `#373373`, text
  `#3E4153`, secondary text `#6F727F`, border `#ECECEE`, background
  `#FFFFFF`, radius 8, button radius 4.
- Canadian defaults: the locale `en-CA` (`TrustapConfiguration.locale`,
  `TrustapL10n`), the currency `cad` (`TrustapPricing`, `TrustapL10n.money`)
  and Canadian English verification copy ("Postal code", "Bank account for
  payouts").
