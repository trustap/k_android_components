# Trustap Components for Android

Trustap's escrow checkout, native in your marketplace app: the buyer pays
through Trustap, and buyer and seller follow the transaction to its end
without leaving the app. Four Jetpack Compose components — payment, the
orders list, a transaction's overview and identity verification — on Stripe's
native PaymentSheet and Connect, with no web views. They are the native
counterpart of Trustap Components for the web and iOS, with the same
components, copy and backend contract.

## Installation

This repository is a Maven repository: each release adds
`com/trustap/kijiji_components_android/<version>/` (the AAR with its POM,
Gradle module metadata and javadoc) and a git tag `<version>`;
[CHANGELOG.md](CHANGELOG.md) lists the versions. The coordinate is
`com.trustap:kijiji_components_android`, from `1.0.0`. The repository is
public, so Gradle reads it over HTTPS as it reads any public Maven
repository, at

```
https://raw.githubusercontent.com/trustap/k_android_components/main
```

### Gradle

Add the repository for the `com.trustap` group only:

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        exclusiveContent {
            forRepository {
                maven { url = uri("https://raw.githubusercontent.com/trustap/k_android_components/main") }
            }
            filter { includeGroup("com.trustap") }
        }
    }
}

// app/build.gradle.kts
dependencies {
    implementation("com.trustap:kijiji_components_android:<version>")
}
```

In Groovy:

```groovy
// settings.gradle
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        exclusiveContent {
            forRepository {
                maven { url = 'https://raw.githubusercontent.com/trustap/k_android_components/main' }
            }
            filter { includeGroup('com.trustap') }
        }
    }
}

// app/build.gradle
dependencies {
    implementation 'com.trustap:kijiji_components_android:<version>'
}
```

An app that declares its repositories in the root `build.gradle(.kts)`
(`allprojects { repositories { … } }`) adds the same `exclusiveContent` block
there. A Flutter plugin that wraps the library declares the dependency in its
own `android/build.gradle`, and the app's settings add the repository.

**Pinning.** Depend on an exact version, not `1.+` or `latest.release`: a
released version's files never change. The `main` URL serves every version
released so far. To pin the repository itself, put the release tag in place of
`main`:

```
https://raw.githubusercontent.com/trustap/k_android_components/<version>
```

That URL serves that version and the ones before it, and nothing released
after it, until you move it to a later tag.

**Notes.**

- The repository holds no sources jar. The library's module metadata still
  names one, which only a request for the sources reads: an IDE that looks
  for the library's sources finds none, and a build is not affected. The
  javadoc jar is there.
- raw.githubusercontent.com caches responses for up to 5 minutes, so a version
  can take a few minutes to appear after its release, and a dynamic version
  may see the older `maven-metadata.xml` in that time. Gradle's own cache keeps
  every file it fetched, so builds do not go back to GitHub for them.
- GitHub may limit how many requests one address makes; one build fetches
  only the three files of this coordinate it needs (the POM, the module
  metadata and the AAR), once, then reads Gradle's cache. A CI that starts
  from an empty Gradle cache on every build should cache `~/.gradle/caches`,
  as it does for Maven Central.
- A repository manager in your own organisation, such as Nexus or
  Artifactory, can proxy this repository: add
  `https://raw.githubusercontent.com/trustap/k_android_components/main` as a
  remote Maven repository, no authentication. Your builds then read the
  library from your repository manager, with its own access control.
- Or point Gradle at a git clone of this repository
  (`https://github.com/trustap/k_android_components.git`), or of a mirror of
  it in your organisation, instead of the HTTPS URL:
  `url = uri(settingsDir.resolve("../k_android_components"))`, the clone
  checked out at the release you depend on.

### Stripe versions

The library is built against `com.stripe:stripe-android` and `com.stripe:connect`
23.19.0. Gradle picks the newest version any module asks for, one artifact at a
time, so an app whose other dependencies bring a newer `stripe-android` (for
example `flutter_stripe`, which brings 23.22.0 with `financial-connections`)
gets that `stripe-android` but keeps `connect` at 23.19.0. Stripe releases its
Android artifacts together, on one version: align `connect` to the app's
`stripe-android` version,

```kotlin
// app/build.gradle.kts
dependencies {
    implementation("com.stripe:connect:23.22.0") // the app's stripe-android version
}
```

and tell Trustap the version, so it is tested with the library.

The Kotlin package is `com.trustap.components`. The library brings, as
compile dependencies because their types are part of its API:

| Dependency | Version | For |
|---|---|---|
| `com.stripe:stripe-android` | 23.19.0 or newer | the payment component's PaymentSheet |
| `com.stripe:connect` | 23.19.0 or newer, the same line as stripe-android | identity verification (Stripe Connect's embedded account onboarding) |
| `org.jetbrains.kotlinx:kotlinx-coroutines-android` | 1.10.2 or newer | the suspend API and the components' `StateFlow`s |
| `androidx.compose.foundation`, `androidx.compose.ui` | 1.10.6 or newer | the components' UI |

and `androidx.fragment:fragment-ktx` (1.8.9) and `com.squareup.okhttp3:okhttp`
(4.12.0) at runtime. Gradle resolves the newest version any module of the app
asks for. Stripe Connect merges the `CAMERA` permission (with the camera
feature optional) into the app's manifest, for the document photos
verification may ask for. The library needs no ProGuard / R8 rules of its own.

The host app needs:

| | Minimum |
|---|---|
| `minSdk` | 26 |
| `compileSdk` | 36 (declared in the AAR metadata; Stripe's androidx dependencies need it too) |
| Android Gradle Plugin | 8.9.1, the first with compileSdk 36 |
| Kotlin | 2.1 (the classes are compiled at Kotlin language and API version 2.2) |

## Usage

One `Trustap` instance per signed-in user and partner origin; every
component shares its credential, copy and look:

```kotlin
val trustap = Trustap(
    context,
    TrustapConfiguration(
        baseUrl = partnerOrigin,
        site = "kijiji",
        locale = "en-CA",
        appearance = TrustapAppearance.kijiji,
        buyerScope = userId,
    ),
    tokenProvider = { forceRefresh -> session.trustapToken(refresh = forceRefresh) },
)
val payment = trustap.createPaymentElement(TrustapPaymentElementOptions(listingId = "11089408"))
payment.on { event -> if (event is TrustapEvent.PaymentSucceeded) openOrders(event.transactionId) }

// Compose:
payment.Content()
// A View-based screen:
container.addView(payment.createView(context))
```

- Keep the components where they outlive a configuration change (a
  `ViewModel`, the host's own screen state): a purchase in progress then
  survives a rotation. Call them from the main thread.
- The activity must be a `ComponentActivity` (a `FragmentActivity` or an
  `AppCompatActivity` is one): Stripe's sheet is launched from it.
- A view from `createView` stays mounted until its fragment's view or its
  activity is destroyed, not when it is removed from its container: call
  `createView` again in each `onCreateView` rather than keeping the view.
- `trustap.update(tokenProvider = …, buyerScope = …)` is the account switch:
  every live component starts over as the new user. `destroy()` ends a
  component, or the instance with all of its components.
- `TrustapConfiguration.appearance` themes the components, Stripe's sheet
  and Stripe's onboarding (`TrustapAppearance.kijiji` is Kijiji's look); a
  component's own `appearance` option merges over it. The variables are the
  web's, plus `font`, an app font:

  ```kotlin
  val look = TrustapAppearance(
      TrustapAppearance.Variables(
          colorPrimary = "#373373",
          buttonRadius = 4.0,
          font = TrustapFont(
              name = "Mulish",
              resId = R.font.mulish, // res/font/mulish.xml, a font family with its weights
              assets = listOf(
                  TrustapFont.Asset("fonts/Mulish-Regular.ttf", weight = 400),
                  TrustapFont.Asset("fonts/Mulish-Bold.ttf", weight = 700),
              ),
          ),
      ),
  )
  ```

  | Variable | Components | PaymentSheet | Connect onboarding |
  |---|---|---|---|
  | colours, `borderRadius`, `buttonRadius` | yes | yes | yes |
  | `font.resId` (`R.font.…`) | yes | yes (text and pay button) | no: a web page |
  | `font.assets` (files under `assets/`) | no | no | yes, by `font.name` |
  | `fontFamily` (a CSS-like stack) | the first installed family | no | yes, as CSS |
  | `fontSizeBase` | yes | no | no: Stripe's own size, as on the web |

  Give the same family as `resId` and `assets` to have it everywhere; what is
  left out keeps that part on `fontFamily`, else on its own type.
- The other components, as on iOS and the web:

  ```kotlin
  val orders = trustap.createTransactionsElement(
      TrustapTransactionsElementOptions(activeOnly = true, showControls = true),
  )
  orders.onSelectTransaction = { id -> openOverview(id) }

  val overview = trustap.createTransactionOverviewElement(TrustapTransactionOverviewElementOptions(id))
  overview.onBack = ::goBack   // "Back"; unset, it goes back as the system's back does
  // overview.showBack = false // no "Back" at all: the screen has its own way back, or none

  val verification = trustap.createVerificationElement()
  ```

  The list and the overview are blocks of content for the host's own
  vertically scrolling screen (`Modifier.verticalScroll`), not lazy lists
  of their own: the list brings the selected row into view and asks for
  older pages as its end scrolls into sight. `orders.refresh()` is what a
  pull to refresh calls.

  The rows are in the order of their last update, most recent first, and
  each shows the day of it: an order that moves on (paid, shipped, a
  complaint) goes from its place to the top, and is never listed twice. The
  list fetches its first page again every `pollInterval` (60 seconds unless set,
  at least 5; 0 turns it off), which is where whatever changed is, while it
  is on screen, the app is in the foreground and one of the rows it has
  loaded can still change (or it has none yet). It never polls in the
  background, and the interval counts from the last fetch. Back in sight
  (mounted again, or on screen when the app returns to the foreground) it
  keeps its rows and fetches at once only when that fetch is an interval
  old or more, or a payment or an action went through the SDK since;
  otherwise it waits out the rest. A list mounted without rows always
  loads, and one first mounted in the background waits for the
  foreground. A pull to refresh fetches at once and starts the interval
  over. Once every loaded order is
  finished it stops asking, so a change to an older order that is not
  loaded shows on a pull to refresh, or when the list comes back in sight
  an interval or more after its last fetch.
  The rows it has loaded stay, those the first page pushes down too, even
  when only the first page is in. When ten or more orders changed between
  two fetches it goes back to its first page, and loads the older ones
  again as the user scrolls. From a backend that does not send
  `last_event_at` yet, the rows stay in the order they were made.
- Without `onBack`, the overview's "Back" goes back as the system's back
  does when there is somewhere to go back to (the host's navigation has a
  back stack, or the activity sits on another one), as the web falls back to
  `history.back()`; on the app's first screen there is none. Android does
  not say whether a screen was pushed, so the overview goes by its activity,
  as it stands when the overview comes on screen and when its order loads or
  changes: "Back" is there if the activity has an enabled back callback
  (`onBackPressedDispatcher.hasEnabledCallbacks()`) or is not the first of
  its task. The overview cannot tell whose callback that is: one that has
  nothing to do with the overview's screen (a drawer's, a tab bar's, "press
  again to exit") brings a "Back" that does whatever that callback does. A
  tap goes to the activity's `onBackPressedDispatcher`: its enabled callback
  runs or, with none, the activity finishes. An `onBackPressed()` override
  in the activity is not called, and a tap that would leave the app (the
  callback has gone since) does nothing. Set `onBack` to decide it yourself.
- `overview.showBack = false` leaves "Back" out, with or without `onBack`:
  for a screen with its own way back (a toolbar's arrow), or with none (the
  overview on its own). It is `true` by default, and can change while the
  overview is on screen.
- Identity verification opens Stripe Connect's onboarding over the
  activity, which must be a `FragmentActivity` (an `AppCompatActivity` is
  one) that calls `Trustap.onActivityCreate(this)` in its `onCreate`:
  Connect registers its camera-permission and file pickers there. The
  onboarding stays open through a configuration change (a rotation, dark
  mode, the language): the recreated activity, readied the same way,
  restores Stripe's dialog and verification goes on in it, so keep the
  verification component where it outlives the activity, as the others.
- Stripe's PaymentSheet reads its publishable key from the app-wide
  `PaymentConfiguration`: the payment component sets Trustap's key just
  before the sheet opens and restores a key the host had set once it closes.

## Backend contract

Every component makes one call, `POST {baseUrl}/api/trustap/do_action`, to the
partner's proxy, with a JSON body `{"op": …, "site": …, "params": {…}}`:
`listing_id` and `transaction_id` ride top-level (the proxy declares them), an
op's own inputs under `params`, and `site` on every op when the configuration
names one (an app sends no `Origin` for the proxy to read it from). The ops:

- `transaction.create` (with an `Idempotency-Key` kept on the device until the
  purchase is over), `transaction.get`, `transaction.list`;
- the actions, `transaction.<camelCasedAction>` (`transaction.acceptPayment`,
  `transaction.cancel`, `transaction.track`, …);
- `kyc.createSession` (verification opens on it alone), `kyc.getStatus`;
- `system.ping`.

Instead of a `baseUrl`, a host can pass an `actionHandler` to `Trustap` and
perform every `do_action` call itself (to enrich the payload and send it to its
own backend). The two are exclusive: set exactly one.

Shipping (`fullshipping`: Trustap provides the seller a prepaid label) is
the seller's choice on the ad, sent by your backend with the listing it
builds for `transaction.create`; the app sets nothing for it. For such a
listing the first `transaction.create` answers `409 delivery_required`
and creates nothing; its `context` says what the listing needs (`mode`,
`types`, `carriers`, `package_size`, and `rates` when the price is known).
The payment component then asks for the buyer's Canadian address and sends
`transaction.create` again, on a new idempotency key, with
`params.delivery`, `{"type": "home", "address": {"name", "address",
"address_line_2"?, "town", "province", "postcode", "phone"}}`; it never
sends a delivery mode. A proxy or an `actionHandler` must pass `params`
through as it is: a second `delivery_required` right after the buyer gave
the address is shown as a failure. An address the backend refuses is `400`
`invalid_delivery`, and the buyer corrects it on the same step. A change
refused with `409` `invalid_state` (the payment has started) shows the
delivery your backend holds and says it can no longer change. Kijiji has
no street `number`: the number is part of `address`, a unit or apartment
is `address_line_2`. A listing your backend no longer sends shipping for
takes the purchase without the address, and the checkout is the ordinary
one. The step shows the home `rate` of the listing's only carrier as the
shipping estimate, when there is one.

The app may pass the buyer's saved addresses, the preferred first, in
`TrustapPaymentElementOptions(buyerAddresses = listOf(TrustapSavedAddress(address,
label = "Home")))`, or later with `update(...)`: each a
`TrustapDeliveryAddress` with the fields `params.delivery.address` carries
(`name`, `address`, `addressLine2` for `address_line_2`, `town`,
`province`, `postcode`, `phone`) and an optional label. The delivery step
lists them above the address form and fills the form with the one chosen,
the first when the form would start empty; an address the step already
holds (the buyer's, or your backend's on "Change") is kept. An entry the
form would refuse is dropped without an error, as is a repeat of an
earlier address (whatever its label); at most 10 are shown. The address the buyer continues with goes out as
`params.delivery`, as one typed; nothing else about the list is sent,
emitted or stored on the device.

`transaction.create`, `transaction.get` and each row of `transaction.list`
answer `delivery` beside their other keys for a transaction that ships:
`{"mode", "type", "address", "postage", "delivery_revision",
"seller_address", "seller_address_confirmed"}`, each part only when there
is one; an unpaid purchase that ships also carries `delivery_requirement`
beside `delivery`, in the shape of `delivery_required`'s `context`, which
"Change" starts the step from. Before "Pay" the checkout reads the
purchase again with `transaction.get`: when another checkout changed its
delivery since (`delivery_revision` or the address), it shows the stored
one and asks the buyer to check it instead of paying. The buyer
gets their own `address`, the seller never does; the seller, and only the
seller, gets `seller_address`, the address the label is made out from.
`postage`, `{"amount", "currency", "source", "strikethrough_amount"?}`, is
the shipping price quoted for the delivery. Charged with the item
(`pricing.amount_postage`), it is the price breakdown's "Shipping" line;
not charged, the buyer sees "Shipping: Included", never its amount. It
pays for the label, so the seller's "You receive" never includes it. The
seller confirms their address, as it is or changed, on the overview's
"Ship from" card with `transaction.confirmSellerAddress`: `transaction_id`
and, when changed, `seller_address` (its phone number optional), both
top-level in the body for your backend to put in `params`. It is offered
as the action `confirm_seller_address` only at `payment_accepted`, before
any tracking or label, and only until they do.

`transaction.list` answers one page, most recently updated first: each row
with its `last_event_at` (RFC 3339, beside `transaction`), and a page token
while more rows follow, as `next_cursor` and, the same value, as
`next_before_transaction_id`. The components read the first of `next_cursor`,
`next_before_transaction_id` and `next_before_id` that holds a value and send
it back unchanged as `params.before_transaction_id` for the next page; the
first page sends no `params`. The token is opaque: it is a place in the list
(`cur1_…`), not a transaction id, so a proxy or an `actionHandler` must pass
`before_transaction_id` through as it is and never validate or rebuild it. A
backend that sends neither `last_event_at` nor `next_cursor` keeps working:
its `next_before_transaction_id` is echoed the same way and its rows are
ordered by `events.by_key.created`.

Errors come back as `{code, message | error, context?, trustap_code?}`. When
the backend refuses a page token (`400` `invalid_cursor` or
`unknown_before_transaction_id`, as while its instances are being replaced),
the orders list starts again from its first page, once.

Auth is a **Bearer token** from a host-supplied provider callback
(`TrustapTokenProvider`): the host returns its own user credential, or one its
backend minted; no Trustap credential ships in the app. On a `401` the token is
refreshed once, then the call fails with `auth_rejected`.

## Changes and licence

[CHANGELOG.md](CHANGELOG.md) lists every release and what changed in it. Only
a new major version changes the API incompatibly. The licence is in
[LICENSE](LICENSE).
