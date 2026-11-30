# Changelog

All notable changes to Trustap Components for Android for Kijiji
(`com.trustap:kijiji_components_android`) are recorded here. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions
follow [Semantic Versioning](https://semver.org/). A release moves the
Unreleased entries under its version and date.

## [Unreleased]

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
