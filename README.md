<!-- Generated distribution; edit the canonical repository. -->
# swift-ai-subquadratic 1.0.0

Independent Swift-native port of Vercel AI SDK. Source and upstream dispositions are in PROVENANCE.json and Porting/.

## Distribution manifest

Add this package to your SwiftPM dependencies:

```swift
.package(url: "https://github.com/SwiftAISDK/swift-ai-subquadratic.git", from: "1.0.0")
```

Products: `SwiftAISubquadratic`.
Contribute and report issues in the canonical SwiftAISDK repository.

## Authored usage guide

# SwiftAISubquadratic

Subquadratic Savant language models and Snap Decision V4 for SwiftAISDK. Set `SUBQUADRATIC_API_KEY` and use `createSubquadratic()`, `AIProviders.subquadratic()` or the default `subquadratic` provider.

```swift
import SwiftAISubquadratic

let provider = createSubquadratic()
let chat = provider("subq-savant-1.4")
let decision = try provider.decisionModel("subq-snap-1.2")
```

The [Subquadratic guide](https://swiftaisdk.github.io/SwiftAISDK/providers/subquadratic/) covers streaming, encrypted reasoning replay and decision request limits.
