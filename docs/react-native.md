# Host Integration Guide for React Native

This document outlines how to handle the tile's `investifi:launch` message sent via `postMessage`, in a React Native mobile WebView.

The tile and the full InvestiFi experience are served from the same web origin, but neither WebView starts signed in. Each one signs in through your identity provider (IdP) when it loads, and skips the login page only when the WebView can read the IdP's session cookie. See [Give the WebView an IdP session](#give-the-webview-an-idp-session).

What you build is one `onMessage` handler on the screen that hosts the tile, a navigation lock that also allows your IdP, and an IdP session the WebView can use.

## Example Implementation

```jsx
<WebView
  source={{ uri: "https://investifi.example-fi.com/tile" }}
  style={{ height: 470 }} // see "Size the tile" below
  sharedCookiesEnabled // iOS: use the app's shared cookie store
  onMessage={(event) => {
    let message;
    try {
      message = JSON.parse(event.nativeEvent.data);
    } catch {
      return;
    }
    if (message.source !== "eux-tile") return;
    if (message.type !== "investifi:launch") return;

    navigation.push("InvestingScreen");
  }}
/>
```

In this example `InvestingScreen` is a screen holding a WebView pointed at the full InvestiFi app located at the default `/` route, eg `https://investifi.example-fi.com/`. Give that WebView the same `sharedCookiesEnabled` and navigation lock as the tile, because it signs in through your IdP again when it loads.

Push it as its own screen for a native back button, or navigate this WebView in place.

### Size the tile

A WebView doesn't size itself to its page, so give the tile a size. At 280×470 or larger it shows the standard tile, and smaller sizes get a compact layout. Keep it at least 150 wide and 245 tall: below that, the design may not fit.

### Lock the WebView to InvestiFi and your IdP

On web, the tile and your dashboard validate each other by origin. A native bridge has no origin to check, so the trust comes entirely from your app controlling what that WebView is allowed to load. Without this, any page that manages to navigate the WebView inherits the bridge.

Every WebView load starts signed out, so it goes to your IdP's sign-in URL and back before the tile shows. Allow your IdP's origin too, or sign-in is cancelled and the tile stays blank. On each load the lock sees:

1. `https://investifi.example-fi.com/tile`
2. `https://investifi.example-fi.com/api/auth/start?return_to=%2Ftile`
3. Your IdP's sign-in URL, eg `https://login.example-fi.com/…`
4. InvestiFi again with a `code` parameter, which then moves on to `/tile`

If sign-in passes through another host, such as an MFA page, allow that host as well.

```jsx
const allowedOrigins = [
  'https://investifi.example-fi.com/',
  'https://login.example-fi.com/', // your IdP
];

onShouldStartLoadWithRequest={(request) =>
  allowedOrigins.some((origin) => request.url.startsWith(origin))
}
```

### Give the WebView an IdP session

The WebView skips your IdP's login page only when it can read the IdP's session cookie. That cookie has to be in the app's cookie store after every way your app signs in, including biometric sign-in:

- iOS: `HTTPCookieStorage.shared`, with `sharedCookiesEnabled` on each WebView. A login run in `ASWebAuthenticationSession`, which `react-native-app-auth` uses, keeps its cookies in Safari, where the WebView can't read them.
- Android: `CookieManager`, which every WebView in the app shares. A login run in a Custom Tab keeps its cookies in Chrome instead.

If your app signs in through its own API rather than your IdP's web page, there is no IdP cookie to share. Your IdP then needs a way to turn the app's login into a session cookie for the WebView.

To check, sign in to your app and load the tile. If it shows your IdP's login page instead of the tile, the WebView has no IdP session.

### Payload

The tile posts the same payload for React Native as used in the web implementation:

```jsx
window.ReactNativeWebView.postMessage(
  JSON.stringify({ type: "investifi:launch", source: "eux-tile" }),
);
```

## React Native vs Web Iframe

|                | React Native                                                                                       | Web Iframe                                                       |
| -------------- | -------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Connection     | Capability detection via `window.ReactNativeWebView`                                               | `postMessage` handshake                                          |
| Retries        | None, not affected by the race edge case on web                                                    | An announce budget, plus a re-announce when the tile mounts late |
| Messages       | Only `investifi:launch` crosses the bridge                                                         | Four messages                                                    |
| Trust boundary | Your app controls what the WebView loads (InvestiFi and your IdP), hence the navigation lock above | `event.origin`, validated on both sides                          |
