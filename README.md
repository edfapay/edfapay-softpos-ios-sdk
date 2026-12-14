# EdfaPay SoftPOS iOS SDK

Accept card payments on iPhone with EdfaPay: Tap to Pay on iPhone, or a supported external card reader.
This repository distributes the SDK as a binary XCFramework through Swift Package Manager.

**[Integration guide](docs/integration-guide.html)** — setup, use cases, every error code and tips.
Download the file and open it in a browser; **Export PDF** saves a copy.

## Requirements

- iOS 17 or later
- For Tap to Pay on iPhone: an iPhone XS or later, Apple's Tap to Pay entitlement
  (`com.apple.developer.proximity-reader.payment.acceptance`) and a merchant enabled for Tap to Pay
- From EdfaPay: a merchant account, a terminal, and sign-in details or an auth token

## Installation

In Xcode choose **File → Add Package Dependencies** and enter the repository URL, or add it to `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/edfapay/edfapay-softpos-ios-sdk", from: "1.0.1")
]
// Product: EdfaPaySoftPOS
```

```swift
import EdfaPaySoftPOS
```

Add these `Info.plist` keys if you use the matching feature:

| Key | Used for |
|---|---|
| `NSCameraUsageDescription` | Scanning a sign-in token from a QR code |
| `NSBluetoothAlwaysUsageDescription` | External card reader |
| `NSLocalNetworkUsageDescription` | Cash register channel |

## Quick start

```swift
let plugin = EdfaPayPlugin.shared

#if DEBUG
// Without this, every call is refused under the Xcode debugger or in the simulator.
try? plugin.applyDevRelaxSecurityChecks()
#endif

// 1. Sign in and get the terminal ready.
//    Leave the token out to show the SDK's sign-in screens.
plugin.initiate(
    credentials: EdfaPayCredentials(environment: .sandbox, authCode: "YOUR_TOKEN"),
    onSuccess: { sessionId in },
    onTerminalBindingTask: { task in
        // No terminal is bound yet: let the user pick one.
        Task { @MainActor in task.showSelectionUI(onError: { print($0) }) }
    },
    onError: { print($0) }
)

// 2. Take a payment. The SDK shows the card-read and result screens.
plugin.purchase(
    txnParams: TxnParams(amount: "10.00"),
    onError: { print($0) },
    onPaymentProcessComplete: { approved, code, transaction, isFlowComplete in
        // Runs when the server answers and again when the screen closes.
        guard isFlowComplete else { return }
    }
)
```

After a relaunch, call `plugin.restoreSession { restored in }` to resume without signing in again.

## Payments

```swift
plugin.checkout(type: .purchase, txnParams: params, readerMode: .tapToPay,   // or .external
                onError: { _ in }, onPaymentProcessComplete: { _, _, _, _ in })

plugin.authorize(txnParams: params, onError: { _ in }, onPaymentProcessComplete: { _, _, _, _ in })
plugin.capture(txnParams: params, onError: { _ in }, onPaymentProcessComplete: { _, _, _, _ in })
plugin.refund(txnParams: params, onError: { _ in }, onPaymentProcessComplete: { _, _, _, _ in })

plugin.void(transaction: transaction, onSuccess: { _ in }, onError: { _ in })
plugin.reverse(transaction: transaction, onSuccess: { _ in }, onError: { _ in })
plugin.reverseLastTransaction(onSuccess: { _ in }, onError: { _ in })
```

- A reversal works for 60 seconds after a purchase; after that, refund.
- A server or network failure during a card payment reaches `onPaymentProcessComplete` as `false` with no
  transaction, not `onError`. Check transaction history before charging again.
- SwiftUI also has a `Transaction` type: write `EdfaPaySoftPOS.Transaction` where both are imported.

## Tap to Pay on iPhone

```swift
plugin.prepareTapToPay(onProgress: { _ in }, onResult: { status in })
plugin.getTapToPayStatus { status in }       // includes isLinkedAccount
plugin.linkTapToPayAccount { status in }     // forceRelink: true to relink
plugin.presentTapToPayEducation { shown, message in }
```

## History, reconciliation and terminal

```swift
plugin.txnHistory(pagination: Pagination(pageNumber: 0, pageSize: 20), onSuccess: { _ in }, onError: { _ in })
plugin.txnDetail(txnId: "…", onSuccess: { _ in }, onError: { _ in })

plugin.reconcile(onSuccess: { _ in }, onError: { _ in })
plugin.reconciliationHistory(pagination: Pagination(pageNumber: 0, pageSize: 20), onSuccess: { _ in }, onError: { _ in })

plugin.terminalInfo(onSuccess: { _ in }, onError: { _ in })
plugin.syncTerminal(onSuccess: { }, onError: { _ in })
plugin.logoutCurrentSession { error, success in }
```

## Your own sign-in screens

`EdfaPayPlugin.shared.Extension` provides each step: `loginWithCredentials`, `loginWithPhone`, `verifyOtp`,
`resendOtp`, `selectUser`, `loginWithToken`, `getAvailableTerminal`, `registerTerminal`, `unbindTerminal`,
`getTerminalConfig` and `getInitialKey`.

## External card reader

An external reader needs a reader integration supplied by EdfaPay. Pick it with `readerMode: .external`;
`connectExternalReader(onDismiss:)` returns a SwiftUI view that pairs it.

## Upgrading from 1.0.0

- The SDK now refuses to run on a jailbroken or hooked device, and under a debugger or in the simulator
  unless you call `applyDevRelaxSecurityChecks()` in a development build.
- Security threat names are now `ROOTED_DEVICE`, `DEBUGGER_ATTACHED`, `EMULATOR_DETECTED` and
  `HOOKING_FRAMEWORK_DETECTED`.
