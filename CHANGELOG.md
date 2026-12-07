### 4.1.1 - Unreleased
#### Fixed
- Links a Fanmaker page opens in a new window (`target="_blank"`, `window.open`) to one of the program's own hosts now load in the SDK's webview. 4.1.0 sent new-window links that leave those hosts to the system browser but still did nothing with the ones that stay, such as a Qualifio exit-screen button to the program's card-linking page. Android already loads these in place. Only `http`/`https` links to `*.fanmaker.com`, the site's host or a domain Fanmaker has configured for the site are loaded this way; anything else is handled as in 4.1.0.

### 4.1.0 - Unreleased
#### Added
- `FanMakerSDK.present(style:animated:completion:)`, `present(from:style:...)`, `dismiss()` and `isPresenting`. The SDK now puts its own screen on display and takes it down again, so a host no longer has to build, place or dismiss a view controller. Presents as a sheet by default, which matters: the login page draws no close control of its own, so a full-screen presentation leaves a fan who does not want to sign in with no way out. `.fullScreen` is available as an opt-in.
- `FanMakerSDK.logout(completion:)`, `clearSessionToken()` and `clearIdentifiers()`. There was previously no way to end a session; process death was the only reset. `logout()` also clears the SDK web view's cookies and stored site data, so Fanmaker's pages and sign-in providers can't open the next person's session as the previous fan. From iOS 17 the SDK's web view keeps that data in a `WKWebsiteDataStore` of its own and all of it is cleared, leaving the host app's own web views alone; before iOS 17, where WebKit has only the shared default store, only the records for Fanmaker's own hosts are cleared. A fan's existing web session lived in the shared store, so on iOS 17+ a fan may need to sign in once after updating.
- `prepareUIView(completion:)` and `loginUserFromParams(completion:)`, non-blocking counterparts of the existing calls.
- Beacon tracking now logs every stage - region entry and exit, ranging start and stop, and each beacon sighting with its rssi, proximity and accuracy - under the existing `FanMaker (Beacons): ` prefix. Every beacon announces its first sighting even when the uniqueness throttle suppresses the recording, so a 60s throttle no longer means a minute of silence while an integrator is trying to confirm their setup. The README documents the expected sequence and how to read the gaps in it.
- `openPath(_:)`, for queueing a destination as a bare path with no hostname convention. Mirrors the Android SDK's call of the same name.
- Sign-ins that can't work in a webview run in `ASWebAuthenticationSession` instead, when Fanmaker's page asks through `window.fanmakerAuthSession`, the same call as on Android, so a page can check for it rather than for an SDK version. It runs as a private session, so it leaves the fan's own Safari sign-ins alone; passkeys work there, so Ticketmaster's passkey button works and the fan never leaves the app; the SDK loads the link the sign-in ends on into its webview, and tells the page when the fan cancels. Only our own pages can ask, and only for a start URL on one of our hosts. Hosts need no change.
- A Fanmaker page can ask for the sign-in session to be shared (`"shared": true`) instead of private. SeatGeek SSO uses this: the sign-in reuses the SeatGeek account the host app already signed the fan in to in Safari's session, so the fan is not asked to sign in again and cannot pick a different saved account. iOS shows its "wants to use ... to sign in" prompt for a shared session. Ticketmaster stays private.

#### Fixed
- `logout()` before iOS 17 no longer clears the host app's own web data. It removed whole WebKit records by registrable domain, so a program site on the client's domain (rewards.wild.com is "wild.com") took the host's own cookies and storage with it. It now removes fanmaker.com's data, cookies set for our exact hosts, and the Fanmaker page's web storage on its next load.
- The close action closes the SDK's screen only when `present()` put it up. A host that shows the screen itself and closes it from `closeSdk` (4.0) no longer gets a second dismiss that went one screen too far.
- A beacon exit is posted and ranging stopped even when the enter wasn't recorded this launch (iOS relaunched the app mid-visit, or the enter POST failed).
- Push destinations carrying an ordinary `https://` link to the site's own host are now routed into the SDK. `handleUrl(_:)` previously accepted only a literal `fanmaker` hostname, so a link reached the SDK only if whoever composed it used that convention. It now accepts the site's own host and any other domain Fanmaker has configured for the site, alongside the legacy shape.
- Links a Fanmaker page opens in a new window (`target="_blank"`, `window.open`) to a non-first-party host now open in the system browser; before, they did nothing. Same-window links stay in the webview as in 4.0, so store checkouts and partner pages opened in place keep the fan's session. Redirects, form posts and taps on a provider's own pages are untouched, and `*.fanmaker.com` hosts count as first-party.
- Presenting the SDK no longer freezes the host app. Loading the site's settings, signing the fan in and resolving the session ran behind `DispatchSemaphore.wait()` in `viewDidLoad`, stalling the main thread for the duration - 350ms measured on a device against a healthy network, and unbounded when the site's settings did not load, because that wait had no timeout. They now run off the main thread while the SDK's loading screen is up.
- Beacon ranging no longer depends on the network or on a delegate. Ranging started only after the region-entry request to Fanmaker succeeded, and only when a delegate was set. A failed enter request meant a fan at the beacon was never ranged; a failed exit request meant ranging never stopped; and an integration that never assigned a delegate recorded nothing at all while appearing correctly configured. Ranging now starts on entry and stops on exit, before the request is issued.
- A fan already inside a beacon region when scanning starts is now counted. `startMonitoring` only reports boundary crossings, so the common case - a fan already at their seat opening the app - produced nothing until iOS re-evaluated region state on its own schedule. Observed as a ~2 minute delay on a live device, and unbounded in principle.
- Identifiers set by a host are now persisted and restored, not just the ones arriving from the web bridge. As in 4.0, they come back only while the fan has a session token, and the first identifier a host sets in a launch replaces the restored set (a push token doesn't), so a shared device never sends the previous fan's IDs to auto-login.
- The custom identifiers the Fanmaker UI hands back were decoded as `Data`, which `JSONDecoder` reads as base64, though they arrive as a nested object. It threw whenever present and a bare `catch` dropped every identifier in the payload, not just the arbitrary ones.
- The webview now answers the location-authorization request when authorization is missing, instead of leaving it to time out.
- The SDK version now reaches device records for third-party hosts. Fanmaker records it only alongside the app's display name, which only our own apps sent; the webview's first request now carries the display name, app version, bundle id, OS version and device model.
- A deep link into an already-open webview no longer reloads it without the session, identifiers and SDK version.
- Deep links keep their query string. `handleUrl` dropped it, and `openPath("/store?utm=push")` composed `/store%3Futm=push`; an already-encoded `%` was also encoded a second time.
- A rare crash, or a missed beacon-zone entry, when the region list was refreshed at the same moment the phone reported a zone. The list is now read and replaced under a lock; Thread Sanitizer flagged the race on the previous code.

### 4.0.3 - 2026-05-07
#### Changed
- `FanMakerSDKWebViewController.init(sdk:)` is now `public`, allowing UIKit host apps to instantiate and present the controller directly without going through `FanMakerSDKWebViewControllerRepresentable`. SwiftUI hosts continue to use the Representable as before.

#### Fixed
- Deep-link paths now compose correctly when the configured base URL has a query string (e.g. UTM parameters). Previously a path like `/activity` was concatenated naively onto a base URL like `https://example.com/?utm_source=x`, producing a malformed URL where the path ended up appended to the query string. The SDK now uses `URLComponents` to parse the base URL and replace its path component, preserving query items.
- The deep-link live-navigation branch in `FanMakerSDK.handleUrl(_:)` no longer force-unwraps the composed `URL`; a malformed result skips the navigation instead of crashing.

### 1.1
- Fixes to beacons detection and pinging.
- Beacon Uniqueness throttling is now customizable via API.
- NOTE: `BeaconRangeActionsQueue` was divided into two queues: `BeaconRangeActionsHistory` and `BeaconRangeActionsSendList`.
- REMOVED: `didUpdateBeaconRangeActionsQueue` callback is no longer available.
- New `didUpdateBeaconRangeActionsHistory` and `didUpdateBeaconRangeActionsSendList` are now available.

### 1.0.1
SDK was sending the wrong SDK version to the servers
### 1.0
Introducing `FanMakerSDKBeaconsManager` and `FanMakerSDKBeaconsManagerDelegate` to handle FanMaker's Beacons tracking features.

### 0.1.7
Identifiers are now set on users login (via FanMakerSDK UI) and accessible via public variables.
