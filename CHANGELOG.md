# Changelog

## 1.1.1

- Support viewport-relative sizing (CSS `vh`/`dvh`) in the embedded checkout, such as the Swish payment sheet.
- Send the app name unchanged in the checkout handshake. Non-ASCII characters were replaced with `*`.
- Fix SDK analytics events missing the SDK version in their URL.

## 1.1.0

- Security: reject unsafe file names from the checkout page when sharing, and disable file and content access in the checkout WebView.
- Remove the transitive `com.klarna.mobile:sdk` dependency. If your app imports `com.klarna.*` classes without declaring that dependency itself, add it explicitly.
- Send the app's Kotlin version and `minSdk` in the checkout handshake.

## 1.0.3

- Fix R8 stripping strong references with AGP 9.

## 1.0.2

- Fix checkout view getting stuck after payment.

## 1.0.1

- Remove runtime config.

## 1.0.0

- Initial release.
