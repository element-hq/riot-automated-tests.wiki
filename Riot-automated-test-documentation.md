# How riot automated tests are built ?

This project relies on [appium](http://appium.io/) to interact with [riot-android](https://github.com/vector-im/riot-android) and [riot-ios](https://github.com/vector-im/riot-ios) applications.  
Appium is an open source test automation framework for mobile applications. He is both android and ios compliant (+ windows applications).  
## How appium works ?
 - Appium has a client/server architecture. Appium **server** exposes a REST API and receives connections from a **client**. The server listens and executes commands on a mobile device, and responds to the clients. Appium interacts with vendor-provided framework (UIAutomator for Android and XCTest for iOS).
- Appium server is written in Node.js.
- Appium client exists in multiple languages. We chose JAVA.

