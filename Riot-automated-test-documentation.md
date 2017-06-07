# How riot automated tests are built ?

This project relies on [appium](http://appium.io/) to interact with [riot-android](https://github.com/vector-im/riot-android) and [riot-ios](https://github.com/vector-im/riot-ios) applications.  
Appium is an open source test automation framework for mobile applications. He is both android and ios compliant (+ windows applications).  
## 1. How does appium work ?
 - Appium has a client/server architecture. Appium **server** exposes a REST API and receives connections from a **client**. The server listens and executes commands on a mobile device, and responds to the clients. Appium interacts with vendor-provided framework (UIAutomator for Android and XCTest for iOS).
- Appium server is written in Node.js.
- Appium client exists in multiple languages. We chose JAVA.
- It's possible for the server and the client to be on differents machines. It's not the case for the moment on this project.

More informations on Appium [here](http://appium.io/introduction.html?lang=en).

## 2. Project organisation
### What is Page Object Model (POM)
POM is a design pattern to create object repository for UI elements.
It allows to write more readable, maintainable and readable automated tests.  
For each page (login page, home page, settings page for example) of the application under test, a class exists and references objects of the page (buttons, labels, textfields, checkboxes, containers, etc), and some page specific methods. Addresses of these objects are only referenced in these POM classes and test classes don't have to worry about how to accede these objects.


Example in riot-automated-test:
***
  
- Some testcase snippet:  

		RiotRoomPageObjects roomA=new  RiotRoomPageObjects(appiumFactory.getiOsDriver1());
		//3. User A write something in the message bar but don't sen`d it.
		roomA.sendKeyTextView.setValue(notSentMsg);
		roomA.getPendingCallView("Offline");

... uses **sendKeyTextView** object and **getPendingCallView()** method from **RiotRoomPageObjects** POM class.

- RiotRoomPageObjects POM class snippet:  

		public MobileElement hangUpCallButton;
		@iOSFindBy(accessibility="EncryptedRoomIcon")
		public MobileElement e2eIconImage;
		@iOSFindBy(accessibility="GrowingTextView")
		public MobileElement sendKeyTextView;

### File tree
[[/images/riot-automated-test_file_tree_larger.001.jpeg|FILE TREE]]

### Test class anatomy
[[/images/test_class_anatomy_with_annotations_cropped.jpeg|FILE TREE]]

