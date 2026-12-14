# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.1.11] - 14-12-2026

### Security

- With `secretsObfuscated` on, `LoginXsollaPassword.signIn` logs the password as its length alone (`<masked, N chars>`). It used to log the password's last 12 characters, or a hash of a password under 16 characters

### Fixed

- `LoginXsollaPassword.restore` and `refreshToken` answer `SIGN_IN_REQUIRED` only once no saved session remains. A refresh the server answered but the SDK could not read, such as an empty or cut-off reply, now discards the session, as a rejected refresh token does. A refusal that says nothing about the session, such as a gateway's `403`, now keeps the session and answers that error. Both used to answer `SIGN_IN_REQUIRED` with the session still saved
- Every OAuth2 sign-in mode discards its saved session after a refresh the server answered but the SDK could not read, since the server has already rotated the refresh token. The next call signs in instead of retrying a spent token
- `launchBillingFlow` shows Pay Station's own close button when a payment set to open in Custom Tabs opens in WebView because no Custom Tabs browser is available. It used to show none, leaving the system Back button as the only way out. A payment that falls back from TWA to Custom Tabs no longer shows Pay Station's close button next to the browser's own

## [3.1.10] - 11-12-2026

### Added

- `LoginXsollaPassword` signs a user in to Xsolla Login with a username or email and a password from the app's own form, with no UI from the SDK: `signIn`, `restore` (answers the saved session on the next app start), `refreshToken` and `signOut`. The failures an app can act on are its constants, compared with `==`: `WRONG_USERNAME_OR_PASSWORD`, `ACCOUNT_NOT_CONFIRMED`, `ACCOUNT_BANNED`, `CAPTCHA_REQUIRED`, `AUTHENTICATION_DISABLED` and `SIGN_IN_REQUIRED`

## [3.1.9] - 09-12-2026

### Changed

- An Xsolla ID sign-in in the browser fails, and saves no session, when its ID token was not issued to this client id, does not belong to this sign-in, or has expired by the server's clock
- A `LoginXsollaId` renewal (`refreshToken`, `renewRejectedToken`, or a `start` that renews the saved session) checks the new ID token the same way, and that it names the same user; if it fails, the saved session is discarded and the call fails

## [3.1.8] - 04-12-2026

### Changed

- A `LoginXsollaId` start in `OpenMode.Silent` made while another `OpenMode.Silent` start for the same client id runs now waits for it and answers its result, instead of failing at once

## [3.1.7] - 04-12-2026

### Fixed

- A `LoginXsollaId` or `LoginXsollaWidget` sign-in in a Custom Tab no longer reports a cancel when Xsolla ID or the widget redirects back before showing a page, as it does when the user is already signed in to Xsolla ID in the browser. When the user leaves the Custom Tab without signing in, the cancel now comes about a second after the return

## [3.1.6] - 02-12-2026

### Added

- `XsollaIdScope.ofNone()` builds a scope without `openid offline`, and `withOpenIdRequested(boolean)` / `withOfflineRequested(boolean)` add or drop them; a `LoginXsollaId` call given a scope with no token fails at once
- `XsollaIdScope.includes(XsollaIdScope)` tells whether a scope asks for every scope token of another

### Changed

- An Xsolla ID sign-in also asks for the scope the saved session of the same client id was granted, so a narrower sign-in, the billing client's included, no longer narrows the session; only a sign-out does

## [3.1.5] - 02-12-2026

### Added

- `LoginXsollaId.Args.withScope(XsollaIdScope)` asks Xsolla ID for the `email`, `profile` and `phone` scopes and for custom scopes (`XsollaIdCustomScope`), on top of the default `openid offline`, which stays unchanged. The Xsolla ID client must be registered for each scope
- `XsollaIdUserInfo.getPhoneNumber()` and `XsollaIdUserInfo.isPhoneNumberVerified()` return the user's phone number and whether it is verified, with the `phone` scope
- `LoginXsollaId.signOut(Context, LoginXsollaId.Args, LoginXsollaId.SignOutOptions, Consumer<Either<Error, Unit>>)`: with `SignOutOptions.withRevokeEnabled(false)` it signs the user out of this app only and does not revoke the Xsolla ID refresh token. The revoke can also end the user's Xsolla ID session in the browser and Custom Tabs, and so in other apps on the device, possibly with a delay. Without it, the next sign-in, in this app too, reuses that session without asking for credentials. The 3-argument `signOut` and `SignOutOptions.getDefault()` still revoke, and this app's next sign-in then asks for credentials

### Changed

- A `LoginXsollaId` sign-in that the redirect answers with an error now reports its `error_description` in the error
- Custom Tabs (sign-in and payments) open in the user's default browser when it supports them, so the page sees that browser's sign-ins, instead of whichever supporting browser the system lists first
- The SDK no longer declares a portrait orientation in the manifest it merges into the app, so Google Play no longer treats the app as requiring portrait. SDK screens still open in portrait, also when the app sets another orientation for `ProxyActivity` in its own manifest

### Fixed

- A field the server sends as JSON `null` is treated as absent instead of as the text `"null"`: a purchase's custom parameters no longer carry the value `"null"`, and a sign-in whose response carries a `null` token fails instead of signing in with the token `"null"`
- `LoginXsollaId.refreshToken` and `LoginXsollaId.start` no longer open the sign-in page when the user signs out during a renewal
- A renewal that starts just as another one ends now renews instead of answering the earlier result
- `LoginXsollaId.refreshToken` and `LoginXsollaId.start` with several client ids no longer use or renew a session saved for another client id
- A session token a server refused is renewed instead of reused, even when a renewal answers that same token again

## [3.1.4] - 20-11-2026

### Changed

- `LoginXsollaWidget.signOut` and `LoginXsollaId.signOut` answer success when the user is signed out on this device and only the server revoke fails; the failure is logged

### Fixed

- A saved sign-in that Android backup restores onto a new install is now discarded instead of renewed, so uninstalling the app signs the user out

## [3.1.3] - 19-11-2026

### Fixed

- The first SDK web view of an app session no longer stays an empty screen when billing was not connected before it
- Closing an SDK web view releases the browser connection and the activity it held

## [3.1.2] - 19-11-2026

### Added

- `ConsumeParams.Builder.setQuantity(int)` consumes part of a multi-unit purchase under the Inventory API restoration strategy

### Changed

- Under the Inventory API restoration strategy, `consumeAsync` no longer resends a consume after a server error or a connection lost once the request was sent. It fails as not recoverable; query the purchases again to see what is still held

### Fixed

- Log lines with masking on no longer show the login access key and PlayFab credentials in a decoded JWT payload

## [3.1.1] - 18-11-2026

### Added

- `LogSettings`, passed with `withLogSettings(LogSettings)` on `LoginXsollaId.Args` and `LoginXsollaWidget.Args`, sets a login call's log level and whether its log lines mask tokens and credentials
- `Config.Common.withSecretsObfuscated(boolean)` masks tokens and credentials, except payment tokens, in a `BillingClient`'s log lines

### Changed

- Login calls log at the level in their `Args`, `LogLevel.ERROR` by default, instead of at the level of a created `BillingClient`
- Release builds no longer mask tokens and credentials in log lines unless masking is turned on

## [3.1.0] - 13-11-2026

### Added

- `LoginXsollaId`: Xsolla ID sign-in through `start`, `refreshToken`, `signOut` and `queryUserInfo`, set up with `LoginXsollaId.Args` (an `XsollaIdClientId`, an `OpenMode` and an optional `XsollaIdRedirectUri`). It answers an `XsollaIdToken` or an `XsollaIdUserInfo`. The default redirect link is `app://xsollaid.<applicationId>`. Register it in the Xsolla ID project exactly as written, with no trailing slash: Xsolla ID matches redirects character for character
- `LoginXsollaWidget.Args.withRedirectUri(LoginWidgetRedirectUri)`: the widget sign-in can send an `https` redirect URI instead of `app://xlogin.<applicationId>`
- `XsollaIdRedirectUri.parse` and `LoginWidgetRedirectUri.parse` refuse a scheme or host with uppercase letters
- `withColorScheme(CustomTabsColorScheme)` on `LoginXsollaWidget.Args` and `LoginXsollaId.Args` opens the sign-in page in a light or dark Custom Tab instead of the system's scheme
- With `LogLevel.VERBOSE` in the `Config` of a created `BillingClient`, sign-ins and `LoginXsollaId` calls log how long each step and the whole call took, leaving out the time spent in the browser
- `LoginXsollaWidget.signOut(Context, LoginXsollaWidget.Args, Consumer<Either<Error, Unit>>)`: signs the user out of the widget session on this device, including the one the Login SDK kept, and revokes its refresh tokens. Device ID and social sessions are kept. A `start` or `refreshToken` still running fails as signed out. If only the revoke fails, the user stays signed out and the error is recoverable
- `TokenValue.toStringObfuscated()` for log lines, and `TokenValue.equals(TokenValue, boolean)`, which can ignore the custom expiry
- Value-based `equals` and `hashCode` on `TokenValue`, `AuthToken`, `AuthRefreshToken`, `LoginUuid`, `OAuth2ClientId`, `LocaleInfo` and `LoginXsollaWidget.Args`

### Changed

- The widget calls and the device ID and social sign-ins run on the SDK's own login code instead of the Xsolla Login SDK. Signatures, `OpenMode` behaviour and the redirect link `app://xlogin.<applicationId>` are unchanged, and Publisher Account needs no changes
- Users signed in on an earlier version stay signed in. Rolling back after the upgrade asks them to sign in again
- Device ID and social sign-ins keep the user's account and now use PKCE
- Device ID sign-in restores its saved session instead of signing in on every start. A session restored from another device's backup is ignored
- Each authentication mode keeps its own saved session
- The widget page opens in any browser that supports Custom Tabs, or in the default browser, instead of only Chrome, Samsung Internet or the Huawei browser
- The SDK's manifest declares `SignInRedirectActivity` for `app://xlogin.<applicationId>` and `app://xsollaid.<applicationId>`. A sign-in accepts only its own redirect
- A widget sign-in that gets no redirect fails after 15 minutes instead of waiting forever
- `LoginXsollaWidget.start` and `refreshToken` run one at a time. A call made while one is running fails at once and opens no widget page
- `OpenMode.Silent` and `SilentWithInteractiveFallback` renew an expired saved session instead of answering it as valid, so `Silent` can now fail offline. `Silent` accepts any `Context`
- `refreshToken` with its fallback flag set signs in only when a retry cannot help, such as a rejected refresh token, and never under `OpenMode.Silent`. A network failure answers an error. A failed refresh no longer answers or saves the given session. After a rejected refresh token, `LoginXsollaWidget.refreshToken` answers a valid session already saved for the same client, if there is one
- `launchBillingFlow`, `consumeAsync`, `validateAsync`, `queryPurchasesAsync` and `queryProductDetailsAsync` renew a session the server stopped accepting and retry once, without a sign-in. In `forJWT` mode this needs a JWT already passed to `JWTRefresher.update`. Purchase restoration under the Event API restoration strategy recovers the same way
- Under the Inventory API restoration strategy, a `consumeAsync` already retried after a network or server error fails as not recoverable, as the earlier attempt may have consumed the item
- A failed `validateAsync`, and a failed `consumeAsync` under the Event API restoration strategy, report `isRecoverable()` true for network and server errors
- Error texts from the login calls have changed. Do not match on them
- Requests to Xsolla servers time out after 60 seconds
- Release builds shorten tokens and mask credentials in logs, `AuthToken.toString()` and `AuthRefreshToken.toString()` included

### Removed

- The Xsolla Login SDK (`com.xsolla.android:login`) dependency and its keep rule. If your app uses it, declare it, its keep rules and any library you reached through it yourself. Read the session from the `LoginInfo` the SDK answers, not from `XLogin.getToken()`
- If your app also uses the Login SDK directly: this SDK moves the Login SDK's saved widget session into its own storage and discards a saved device ID one, `signOut` clears it, and Android shows a chooser for `app://xlogin.<applicationId>`. To avoid it, add `<intent-filter tools:node="removeAll" />` to `ActivityAuthBrowserProxy`. The Login SDK's own widget sign-in then stops working

### Fixed

- Under the Event API restoration strategy, `consumeAsync` no longer fails for a user whose Login token names no project, such as one signed in through an OAuth2 Login client
- Under the Event API restoration strategy, `endConnection` stops the background purchase checks and answers a purchases query still waiting, and `queryPurchasesAsync` no longer answers events from an earlier connection or the previous user
- Device ID sign-in rejects an empty or whitespace-only code
- `consumeAsync`, `validateAsync` and `queryPurchasesAsync` answer their listener with an error when the call fails unexpectedly, instead of never answering
- `Config.Payments.Activity.CustomTabs` and `TrustedWebActivity` keep the `withInternalTWAProviderBlacklistEnabled` value through every other `with` call

## [3.0.62] - 04-11-2026

### Fixed

- Widget sign-in (`LoginXsollaWidget`) with a locale set now opens the widget in that locale instead of failing to open

## [3.0.61] - 02-11-2026

### Added

- Added an optional install source (`Config.Payments::withInstallSource`), sent trimmed as `user.mobile_app.install_source` in place of the one detected from the OS installer

## [3.0.60] - 12-10-2026

### Changed

- Up to 32 payment views can now wait to open at once instead of 4, so several billing flows launched together each open in turn
- A failure reported by a billing flow launched for a SKU now names that SKU in its debug message (`sku=<id>`)

### Fixed

- A billing flow, order or product details query whose result handling throws now reports a failure instead of never completing
- Product details queries, order validation and events requests no longer wait forever when their fetch fails unexpectedly
- `IntegrationUtils.queryGooglePlayCountryCodeAsync` now calls its callback even when disconnecting from Google Play throws
- An events poll answer whose `events` field is not an array now logs a warning instead of silently passing for an empty poll
- Social sign-in now rejects an empty or whitespace-only authorization code in the login response instead of passing it on to the token exchange
- A payment redirect with an empty or whitespace-only `invoice_id` is now treated as carrying no invoice ID, so it is no longer dropped as a duplicate of another such redirect

## [3.0.59] - 07-10-2026

### Changed

- Under the default inventory restoration strategy, a restored purchase's order ID is now scoped to the project and the user, so two users holding the same item no longer share an order ID. The IDs of units still held when updating change once

### Fixed

- Under the default inventory restoration strategy, `validateAsync` on a restored purchase (`Purchase.Origin.INVENTORY_RESTORE`) now reports OK instead of failing with `ERROR`. A restored purchase carries a synthesized order ID with no corresponding order, and its ownership is confirmed by the inventory at restore time, so no server-side check applies. Live purchases continue to be validated against their order status

## [3.0.58] - 29-09-2026

### Added

- Added the argument-less `TokenValue.getExpiryTime()`, returning the custom expiry time if set, otherwise the token's `exp` claim
- Added an opt-in attribution user ID (`Config.Payments::withAttributionUserId`), sent as `custom_parameters.custom_id` to match MMP purchase events on
- Added support for partner custom parameters on orders (`BillingFlowParams.Builder::setCustomParameters` / `addCustomParameter`)

## [3.0.57] - 28-09-2026

### Fixed

- A purchase completed from a payment token no longer reports another order's item, or fails, when its order ID is above 2147483647

## [3.0.56] - 16-09-2026

### Fixed

- Under the Event API restoration strategy, a purchase the player completes in the current session now reports `Purchase.Origin.LIVE` and `isRestored() == false` instead of arriving stamped as a replay from the event backlog, so an integrator branching on the origin to suppress first-purchase UI and rewards on replays no longer suppresses them for real purchases. An externally granted free item reports the same on its first delivery, and a genuine replay out of the backlog still reports `EVENTS_RESTORE`

### Removed

- `XsollaEvent.Payment.toPurchases()` and `XsollaEvent.OrderPaid.toPurchases()` are now internal. Read a feed entry through the event's own accessors, or parse `getJson()` for anything they do not cover

## [3.0.55] - 08-09-2026

### Added

- `Purchase.getOrigin()` and `Purchase.Origin` (`LIVE`, `EVENTS_RESTORE`, `INVENTORY_RESTORE`): whether a purchase completed in this session or was replayed by one of the two restoration strategies, so an integrator moving between strategies can avoid granting the same content twice
- `Purchase.isRestored()`: `true` for a replay of an earlier payment under either restoration strategy

### Fixed

- `Purchase.getPurchaseTime()` now reports when the purchase was paid for instead of always returning `0`: the moment the billing flow completed, or the time the backing payment event was recorded for an events-strategy restore. A bundle's content items share one time, and an inventory restore still reports `0`, since the inventory keeps no history
- A purchase restored from the inventory now keeps the same `getOrderId()` and `getOriginalOrderId()` across repeated `queryPurchasesAsync` calls, instead of drawing them at random each time and so looking like a new purchase to an integrator deduplicating on them
- The default authentication mode no longer crashes on a device that reports no `ANDROID_ID` (before device setup completes, and on some builds); it is now reported as an error result
- Social access token authentication no longer fails on a token exchange that returns no refresh token, which is what that route does, and a failure while storing a refreshed token is now reported as an error result rather than escaping

## [3.0.54] - 02-09-2026

### Fixed

- A purchase using a custom redirect URL that keeps the SDK's own scheme and host (`app://xpayment.<applicationId>`, with or without a path) now returns to the app on completion instead of being rejected and pushed back to the browser
- An unexpected internal failure while opening a payment, login, or browser flow now reaches its callback instead of being silently discarded, so the flow can no longer be left without a result
- A payment, login, or browser flow's callback throwing while handling its result no longer stalls a flow queued behind it or leaks its own queue slot for the rest of the app session
- A payment redirect is now checked only against the flow currently on screen, not one still waiting to open, which could wrongly reject it (pushing the user back to the browser) or accept it into the wrong flow
- A payment redirect resent with a slightly different URL for an already-handled invoice is no longer forwarded again; previously only an exact URL repeat was caught

## [3.0.53] - 28-08-2026

### Fixed

- Requesting a payment or login flow while another one is still open no longer risks the second flow being lost or opening on top of the first; flows are served one at a time, so the next one opens as soon as the current one closes
- A payment or login flow the system refuses to start (for example when the activity it was requested from is already finishing) now completes with a result instead of hanging, and no longer leaves every later flow unable to open for the rest of the app session
- Changing a system setting while a payment is open (dark mode, font size, display size, language) or resizing the app in split screen no longer interrupts the flow by recreating the screen that hosts it
- A malformed payment redirect link sent to the app by another installed app no longer crashes it while a payment is in progress; such a link is now ignored
- A purchase now completes with a result when the order reports no invoice, or reports only invoices other than the one being awaited, instead of leaving the purchase listener silent for the rest of the session
- An unexpected internal failure while an asynchronous operation is in flight is now reported instead of being discarded, so a call can no longer be left without a result
- A payment that succeeded only after an earlier attempt failed (a card declined, then paid with another method) is now reported as the successful purchase, instead of the failed attempt sometimes being reported in its place
- A `RetryProfile.exponentialBackout(...)` profile with no `maxIntervalMillis` no longer retries with no delay at all, sending its whole attempt budget to the backend as one burst; the delay now grows from `baseIntervalMillis` as documented
- `maxRandomExtraDelayMillis` on a `RetryProfile.exponentialBackout(...)` profile is now added to the delay between attempts; it previously had no effect on any profile that set it
- Cancelling a flow through `BillingFlowCanceller` now always reports `USER_CANCELED`; depending on the exact moment the cancellation landed, it could previously report a generic error instead

### Changed

- A `RetryProfile.exponentialBackout(...)` profile now grows its delay as `baseIntervalMillis * 2^n`, matching its documented formula; it previously grew by `e^n`, which is steeper
- A `RetryProfile.exponentialBackout(...)` profile now makes exactly `maxNumAttempts` attempts, the same as `RetryProfile.uniform(...)` with the same value; it previously made one more

## [3.0.52] - 19-08-2026

### Fixed

- Server API calls now report unexpected failures during request building or response handling as an error result instead of letting the exception escape on the calling thread or leave the returned future uncompleted

## [3.0.51] - 14-08-2026

### Fixed

- `queryPurchasesAsync(ProductType.INAPP)` no longer reports an owned virtual currency listed in the inventory as an in-app purchase; virtual currency is read with `ProductType.VIRTUAL_CURRENCY`, which returns the owned balance
- Catalog and event item types are now matched case-insensitively (item `type`, `bundle_type`, and event `notification_type`), so an unexpectedly cased value from the backend no longer resolves to `UNKNOWN` or an unrecognized event

### Changed

- `setExternalTransactionToken()` in `BillingFlowParams` is public now

## [3.0.50] - 23-07-2026

### Added

- `BillingFlowParams.ProductDetailsParams.Builder.setQuantity(int)` (default `1`): the number of units of the product to include in the order. Applies to every product type — a quantity of N on a bundle or virtual currency package multiplies its delivered contents. Read back via `getQuantity()`

### Fixed

- Validating a purchase that delivers multiple content items (such as a bundle) no longer risks intermittent failures from being rate-limited by the store API

## [3.0.49] - 30-06-2026

### Changed

- `launchBillingFlow` now rejects a standalone virtual currency product (a SKU resolving to `ProductType.VIRTUAL_CURRENCY`) with `BillingResponseCode.ITEM_UNAVAILABLE` before starting any payment, since such an order completes without crediting the currency balance. Virtual currency is sold through a virtual currency package (a `ProductType.BUNDLE` whose contents credit the balance on purchase); `ProductType.VIRTUAL_CURRENCY` remains usable with `queryPurchasesAsync` to read the owned balance. The check keys on the product's true catalog type, so it also applies to a virtual currency fetched as `inapp` via `allowVirtualCurrencyAsInApp`

### Fixed

- A completed bundle purchase confirmed through the inventory strategy is now reported as its individual content items (both on the live purchase update and the order-status recovery path), matching the events strategy

### Added

- `ProductType.VIRTUAL_CURRENCY`: virtual currency SKUs now resolve through `queryProductDetailsAsync` as this type
- `allowVirtualCurrencyAsInApp` on `ConfigWithoutIntegration.Common` (default `false`): when enabled, a SKU requested as `inapp` that resolves to a virtual currency is returned instead of rejected as a type mismatch (the `ProductDetails` still reports its true `virtual_currency` type) — mirrors `allowBundlesAsInApp`
- `BundleDetails.Type` now distinguishes `VIRTUAL_CURRENCY_PACKAGE` and `PARTNER_SIDE_CONTENT` (`UNKNOWN` reserved for unrecognized types)
- `queryPurchasesAsync(ProductType.VIRTUAL_CURRENCY)` returns the user's owned virtual currency balances (inventory strategy)
- Nested bundles are now expanded recursively into their leaf content items with quantities multiplied through each level (e.g. a bundle containing a virtual currency package); `ProductDetails.getBundleDetails()` content items expose their own nested contents via `getContents()`

## [3.0.48] - 29-06-2026

### Added

- Added `allowBundlesAsInApp` to `ConfigWithoutIntegration.Common` (default: `false`): when enabled, a SKU requested as `ProductType.INAPP` that resolves to a bundle is returned instead of being rejected as a type mismatch, letting a caller that does not distinguish in-app products from bundles fetch both in a single `inapp` query (the returned `ProductDetails` still reports its true `bundle` type)

## [3.0.47] - 26-06-2026

### Added

- Added support for **bundle products**: bundle SKUs resolve through `queryProductDetailsAsync` as products of type `ProductType.BUNDLE` and are purchasable like any other product, `ProductDetails.getBundleDetails()` exposes the bundle's catalog composition (bundle type, total content price, and content items with their SKU, type, name, quantity, and price), and a completed bundle purchase is reported as its individual content items across both live purchase updates and restored purchases (standard bundles only for now)

### Changed

- The product cache now expires entries after 1 hour by default (previously cached indefinitely), and `queryProductDetailsAsync` now dispatches at most 4 concurrent chunk requests by default (previously unbounded). Pass `null` for `productCacheTtlMillis` or `maxParallelProductRequests` on `ConfigWithoutIntegration.Common` to restore the never-expire / unbounded behavior

### Fixed

- `queryProductDetailsAsync` now drains backend pagination per chunk: if a chunk response reports that more results remain for the requested SKUs, the still-missing SKUs are re-requested until the backend reports no more remain, rather than being treated as unavailable

## [3.0.46] - 17-06-2026

### Performance

- `queryProductDetailsAsync` now fetches and caches product details per SKU: only uncached SKUs trigger a backend call, results are reused across subsequent queries until the cache TTL expires, and large SKU sets are split into parallel chunk requests to stay within backend page limits and avoid rate limiting

### Changed

- Removed transitive dependencies on `com.xsolla.android:store` and `com.xsolla.android:inventory`; the required functionality is now built into the SDK directly

### Added

- Added `productCacheTtlMillis` to `ConfigWithoutIntegration.Common` to control how long cached product details remain valid (default: indefinite)
- Added `maxItemsPerProductRequest` to `ConfigWithoutIntegration.Common` to cap the number of SKUs per backend request when fetching uncached products (default: backend page cap of 50)
- Added `maxParallelProductRequests` to `ConfigWithoutIntegration.Common` to bound the number of concurrent chunk requests dispatched during a single `queryProductDetailsAsync` call (default: unbounded, relying on OkHttp's per-host concurrency cap)

## [3.0.45] - 01-06-2026

### Fixed

- Fixed a bug where a failed product query blocked subsequent retry attempts from re-fetching

### Changed

- Retries are now restricted to IO (transport) errors only
- Improved inventory and store retry error handling and reporting
- Improved request/response debug logging

## [3.0.44] - 08-05-2026

### Added

- Added additional parameters to the webshop-based billing flow launch method (`WebShop.launchBillingFlow()`)
- Introduced a builder-based `WebShop.launchBillingFlow()`

## [3.0.43] - 27-04-2026

### Changed

- Improved token refresh for social based authentication

## [3.0.42] - 23-04-2026

### Changed

- Updated `Login`: 6.0.18 -> 6.0.19 (ported internals to OkHttp3 to resolve transient dependency conflicts)

## [3.0.41] - 20-04-2026

### Added

- Added optional multi-unit SKU collapsing (`ConfigWithoutIntegration::withCollapseRestoredMultiUnitPurchases`) to merge restored multi-unit purchases into a single batch instead of splitting them

## [3.0.40] - 09-04-2026

### Fixed

- `AsyncRetryScheduler` now correctly handles throwables too

## [3.0.39] - 01-04-2026

### Changed

- Updated `Payments`: 1.4.20 -> 1.4.21

### Fixed

- Fixed PayStation WebView not recovering from main-frame load errors and connectivity changes
- Fixed stale payment redirect pulling the app to the foreground when another payment flow is active
- Fixed redirect nonce not appended to custom redirect URLs (only the default deep-link URL needs it)
- Fixed `paymentFlowActive` flag shared across `BillingClient` instances causing incorrect redirect routing when multiple instances coexist; active flows are now tracked per-nonce in `PaymentFlowRegistry`

## [3.0.38] - 24-03-2026

### Added

- Added opt-in app relaunch from PayStation redirect on cold start (`ConfigWithoutIntegration.Payments::withRedirectAppRelaunch`). When the app is killed during a payment flow in an external browser, tapping "Back to Game" in PayStation now relaunches the app instead of silently failing.

## [3.0.37] - 17-03-2026

### Added

- Added optional cancellation reason querying (`ConfigWithoutIntegration.Payments::withQueryCancellationReasonEnabled`) to distinguish between clean cancels and failed payments

### Fixed

- Fixed token-based billing flow not checking invoice status after activity result

## [3.0.36] - 12-03-2026

### Changed

- Made `ActivityUtils` public

### Fixed

- Fixed an infinite loop in `forJWT` Config method
- Fixed a bug where the payment flow could get stuck when the proxy activity is destroyed externally

## [3.0.35] - 03-02-2026

### Changed

- Updated `Payments`: 1.4.19 -> 1.4.20 (update blacklisted browser list, etc).
- Updated `Login`: 6.0.17 -> 6.0.18

## [3.0.34] - 22-01-2026

### Fixed

- A bug that would result in string formatter sometimes incorrectly interpolating the arguments

### Changed

- Improved retryable asynchronous method error handling

## [3.0.33] - 21-01-2026

### Added

- Added support for payment flow cancellation

## [3.0.32] - 14-01-2026

### Added

- Added support for domain overriding (payments, see `ConfigWithoutIntegration.Payments.DomainOverrideConfig`)

### Changed

- Updated `Payments`: 1.4.18 -> 1.4.19

## [3.0.31] - 13-01-2026

### Changed

- Updated `Payments`: 1.4.17 -> 1.4.18 (support for navigation events in custom tabs based payment activity)

## [3.0.30] - 30-12-2025

### Added

- Added support for manual JWT token updating (`Config.Integration.Xsolla.ForJWT` + `JWTRefresher`)

## [3.0.29] - 30-12-2025

### Added

- Added support for navigation events for payment activity (`ConfigWithoutIntegration.Payments.EventListeners`)

### Changed

- Updated `Payments`: 1.4.16 -> 1.4.17

## [3.0.28] - 29-12-2025

### Added

- Added support for logo visibility setting in `Config.Payments`

## [3.0.27] - 10-12-2025

### Added

- Added `ProviderUtils` helper (browser related utilities)
- Added e-mail consent opt-in setting (`Config.Payments::withEmailCollectionConsentOptInEnabled`)
- Added config log dumping on billing client creation in debug mode
- Implemented provider blacklisting, prioritization, etc settings for `Config.Payments.CustomTabs` and `Config.Payments.TrustedWebActivity`
- Implemented overridable retry policy settings (see `Config.Common::withRetryPolicies` and `RetryPolicies`) for all asynchronous server requests

### Fixed

- Improved compatibility with some of the browsers that wouldn't correctly redirect back into app (e.g. `Amazon Silk`)
- Blacklisted `Microsoft Edge` from being a compatible provider
- Blacklisted `Samsung Internet` from being a compatible TWA provider (has a partial, broken implementation)
- Fixed custom tabs provider initialization order (controlled now)

### Changed

- Updated `Store`: 2.5.14 -> 2.5.15
- Updated `Payments`: 1.4.15 -> 1.4.16
- Moved out `RetryProfile` from `Common.Payments`
- Moved `PendingOrderStatusQueryRetryProfileOverride` setting from `Common.Payments` to `RetryPolicies`
- Removed `-keepattributes *Annotation*` from the user-facing `consumer-rules.pro`

## [3.0.26] - 02-12-2025

### Added

- Support for `browser_type` field inside payment tokens

## [3.0.25] - 28-11-2025

### Fixed

- Redirect URL fixes

## [3.0.24] - 24-11-2025

### Changed

- Improved logging

## [3.0.23] - 21-11-2025

### Added

- Support for `install_source` parameter in payment tokens

### Changed

- Updated `Store` library: 2.5.13 -> 2.5.14

## [3.0.22] - 20-11-2025

### Changed

- Improved payment flow cancellation detection algorithm in certain situations
- Reduced the default number of attempts allowed for querying stuck payment flow status (20 -> 12)

## [3.0.21] - 17-11-2025

### Added

- Added `invokePurchasesUpdatedForMissingOrderId` enables the `PurchasesUpdatedListener.onPurchasesUpdated()` invocation on purchases with a missing order ID (based on customized payment tokens)

## [3.0.20] - 14-11-2025

### Changed

- Improved invoice status querying for both standard and token based flows

### Fixed

- Fixed logger not respecting log levels in certain scenarios

## [3.0.19] - 12-11-2025

### Added

- Support for `country` field when creating a payment token based on the locale override

## [3.0.18] - 07-11-2025

### Fixed

- WebShop URL parameter name fix

## [3.0.17] - 06-11-2025

### Fixed

- CustomTabs and TrustedWebActivity related fixes

### Changed

- Updated `Payments` library: 1.4.13 -> 1.4.15

## [3.0.16] - 21-10-2025

### Fixed

- Redirect button text can now be customized through PA settings

## [3.0.15] - 20-10-2025

### Added

- Added support for customized payment tokens (the result is handled on the backend)

## [3.0.14] - 15-10-2025

### Added

- Ability to control via a flag whether only personalized products are fetched from the catalog

## [3.0.13] - 07-10-2025

### Added

- Ability to enable Buy Button solution for billing flows

### Changed

- Updated `Store` library: 2.5.12 -> 2.5.13

## [3.0.12] - 30-09-2025

### Fixed

- Improved order status querying retry profiles

### Added

- Ability to override the order status querying retry profile using the payments config

## [3.0.11] - 23-09-2025

### Fixed

- Order status querying fix for billing flows launched using an externally generated purchase token

## [3.0.10] - 22-09-2025

### Added

- Advanced events manager scheduling

### Changed

- Updated `Payments` library: 1.4.12 -> 1.4.13
- Updated `Login` library: 6.0.16 -> 6.0.17

## [3.0.9] - 10-09-2025

### Fixed

- Ability to open TWA without a splash screen

## [3.0.8] - 09-09-2025

### Added

- Added support for 'free' purchases, i.e. purchases that have no cost

## [3.0.7] - 01-09-2025

### Added

- Extended `IntegrationUtils` with additional utility methods

## [3.0.6] - 29-08-2025

### Changed

- Updated `Payments` library: 1.4.11 -> 1.4.12

## [3.0.5] - 28-08-2025

### Added

- Google Play store's country code can now be queried using `IntegrationUtils.queryGooglePlayCountryCodeAsync()` utility method

## [3.0.4] - 25-08-2025

### Fixed

- Focus monitor would sometimes crash under certain circumstances
- Fixed events API payload parsing

## [3.0.3] - 21-08-2025

### Added

- Added support for a custom project ID in Xsolla Events API

## [3.0.2] - 18-08-2025

### Fixed

- Fixed pending order status querying during the billing flow

## [3.0.1] - 15-08-2025

### Added

- Added support for the Webshop oriented billing flows
- Added the utility helper for opening URLs in an external browser

## [3.0.0] - 12-08-2025

### Changed

- Promoted the SDK to a **major release**. This release marks the end of the alpha series
- Updated `Payments` library 1.4.9 -> 1.4.11

### Added

- Added utilities for acquiring authentication tokens through social network access tokens 
- Added support for social access token authentication method
- Logging for anything that relies on retry logic

## [2.1.26-alpha] - 05-08-2025

### Changed

- Xsolla Events API improvements
- Purchase token generation improvements (compatibility with older tokens is not affected)
- Updated the `Payments` library 1.4.8 -> 1.4.9

### Fixed

- Additional checks for non-compatible browser apps

## [2.1.25-alpha] - 24-07-2025

### Added

- Added support for Xsolla Events API when dealing with deferred purchases

## [2.1.24-alpha] - 22-07-2025

### Added

- Added support for payment method ID when launching a billing flow

## [2.1.23-alpha] - 22-07-2025

### Added

- Added support for launching the billing flow using a pre-generated payment token

## [2.1.22-alpha] - 16-07-2025

### Added

- Added support for `tracking ID` when launching a billing flow

## [2.1.21-alpha] - 15-07-2025

### Changed

- Order status is now forcefully checked whenever the payment activity closes with an unexpected result

## [2.1.20-alpha] - 20-06-2025

### Changed

- Updated `Login` library 6.0.14 -> 6.0.16

## [2.1.19-alpha] - 13-06-2025

### Added

- `queryPurchasesAsync` now also returns unconsumed product instances

## [2.1.18-alpha] - 12-06-2025

### Fixed

- Proper payment cancellation tracking for non-ChromeTab-based activities

## [2.1.17-alpha] - 11-06-2025

### Added

- Added support for `AccountIdentifiers` and exposed the related functionality

### Changed

- Moved from `BillingFlowParams.ProductDetailsParams` to `BillingFlowParams`:
	- `setCustomPayload`
	- `setExternalId`
- Renamed in `BillingFlowParams`:
	- `setCustomPayload` -> `setDeveloperPayload`
	- `setExternalId` -> `setExternalTransactionId`
- Removed support in `BillingFlowParams.ProductDetailsParams.Builder` for:
	- `setOfferToken`
- Removed support in `BillingFlowParams.Builder` for:
	- `setIsOfferPersonalized`
- Removed support in `ProductDetails` for:
	- `RecurrenceMode`
	- `PricingPhase`
	- `PricingPhases`
	- `SubscriptionOfferDetails`
	- `getSubscriptionOfferDetails`
	
### Fixed

- Eliminated redundant characters in purchase tokens

## [2.1.16-alpha] - 09-06-2025

### Changed

- Added support for `external ID` for launched billing flows
- Improved error reporting on billing flow initialization

## [2.1.15-alpha] - 03-06-2025

### Changed

- Improved error message reporting across the SDK

## [2.1.14-alpha] - 10-04-2025

### Changed

- Updated `Payments` library 1.4.7 -> 1.4.8

## [2.1.13-alpha] - 12-03-2025

### Added

- Added more modes for the experimental Xsolla Login Widget

## [2.1.12-alpha] - 27-12-2025

### Added

- Added ability to refresh the login token directly

### Changed

- Updated `Payments` library 1.4.6 -> 1.4.7

## [2.1.11-alpha] - 26-12-2025

### Fixed

- A fix for a potential crash related to dereferencing uninitialized objects

### Changed

- Updated `Payments` library 1.4.5 -> 1.4.6

## [2.1.10-alpha] - 18-02-2025

### Fixed

- An issue that would lead to a broken state due to an abrupt connection loss during the authentication stage

### Changed

- Adjusted the retry parameters for backend-oriented methods:
	- Reduced the number of attempts before an operation is viewed as failed (5 -> 3)
	- Reduced the maximum amount of time between the subsequent attempts with the `exponential` retry method

## [2.1.9-alpha] - 12-02-2025

### Fixed

- An issue that would prevent the payment activity to broadcast the correct billing result

## [2.1.8-alpha] - 10-02-2025

### Fixed

- An issue that would prevent the product prices to be parsed correctly

## [2.1.7-alpha] - 05-02-2025

### Added

- ProGuard rules

### Changed

- Updated `Login` library 6.0.11 -> 6.0.14
- Updated `Store` library 2.5.10 -> 2.5.11
- Updated `Payments` library 1.4.4 -> 1.4.5

## [2.1.6-alpha] - 02-12-2024

### Changed

- Added support for opening payments view in an external system browser (`ConfigWithoutIntegration.Payments.Activity.System`)
- Updated `Payments` library 1.4.3 -> 1.4.4

## [2.1.5-alpha] - 22-11-2024

### Changed

- Updated `Payments` library 1.4.2 -> 1.4.3

## [2.1.4-alpha] - 14-10-2024

### Added

- Added an internal support for external transaction ID in `BillingFlowParams.ProductDetailsParams`

## [2.1.3-alpha] - 08-10-2024

### Added

- Added support for a developer payload using `BillingFlowParams.ProductDetailsParams.setDeveloperPayload()`

## [2.1.2-alpha] - 01-10-2024

### Changed

- Updated `Login` library 6.0.10 -> 6.0.11
- Updated `Payments` library 1.4.0 -> 1.4.2

## [2.1.1-alpha] - 23-09-2024

### Added

- Implemented `getAuthenticationToken`
- Ability to set the custom user ID property via the payments config
- Updated `Login` library 6.0.9 -> 6.0.10

## [2.1.0-alpha] - 06-09-2024

### Added

- Added experimental support for Xsolla Login Widget.

## [2.0.2] - 04-09-2024

### Changed

- Updated `Store` library 2.5.7 -> 2.5.10

## [2.0.1] - 27-08-2024

### Added

- Re-try logic for asynchronous methods (back-off approach).

## [2.0.0] - 14-08-2024

### Changed

- Synced version across the platforms.

## [0.0.11] - 23-07-2024

### Changed

- Changed visibility of some classes.

## [0.0.10] - 19-07-2024

### Added

- Authentication using a `Xsolla Login` widget.

## [0.0.9] - 18-07-2024

### Changed

- Removed dependency on a customized payments library.
- Updated external dependencies.

## [0.0.8] - 18-07-2024

### Fixed

- Fixed `ProxyActivity` visibility.

## [0.0.7] - 18-07-2024

### Fixed

- Fixed a potential crash on purchasing flow launch.

## [0.0.6] - 08-07-2024

### Fixed

- Revised visibility of some classes.

## [0.0.5] - 05-07-2024

### Fixed

- Fixed game engine version not being passed to analytics.

## [0.0.4] - 20-06-2024

### Added

- Introduced `Config.Analytics` for analytics related settings.
- Library version tag and name are now available via `BuildConfig`.

## [0.0.3] - 07-06-2024

### Changed

- Migrated SDK to `com.xsolla.android.mobile` package.
- Made Google Play Billing dependency `compile-only`.

## [0.0.2] - 05-06-2024

### Added

- Introduced a changelog.

## [0.0.1] - 05-06-2024

### Added

- Initial implementation.
