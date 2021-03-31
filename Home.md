Welcome to the liboqs_flutter wiki!

# Brief Architecture Description of LiboqsFlutter Dart Library

## Background

Support to include liboqs post-quantum library for key encapsulation and signatures in mobile smart phones involves can be accomplished using existing Java and C++ libraries. These languages tend to be low-level and difficult to learn compared to more popular languages like Python. It is possible to build liboqs libraries for higher level languages such as Swift and Kotlin, but these are platform specific – either iOS or Android, but not both.

To experiment and test post-quantum cryptography in a mobile environment, the liboqs flutter package provides a Dart library and Flutter implementation of the main liboqs functions in a prototype.

This document provides an overview of the repository with a brief description of the prototype architecture for testing post-quantum cryptography in a mobile app environment.
Definitions

Dart is a C-style programming language, built by Google, that is type safe, object-oriented and garbage collected. It can compile to native code or JavaScript. It provides ahead-of-time (AOT) compilation for fast browser rendering, which makes it useful for mobile applications.

Flutter is a framework, developed by Google, which compiles Dart code into Android and IOS native code at the same time. Similar to other web frameworks like Angular, Bootstrap and React, it has a widget-based architecture for consistent user interface design across devices and browsers. Its major competitors are REACT Native (Facebook) and Ionic (Open Source).

## Advantages

Flutter is currently a very popular method of building mobile applications in both Android and iOS. Google claims that there are over 500,000 developers using Flutter on a monthly basis and 2 million total developers since its 1.0 release. Recent articles comparing the major cross-platform mobile development Frameworks have Flutter at the top in terms of popularity and community. 

Updates to Flutter occur quite rapidly with new releases approximately every month. It has over 117 thousand stars on Github.com. Updates to Dart occur even more frequently with new developments happening almost daily.

## License

Both Dart and Flutter are released under the BSD license. Refer to [the liboqs library for details on the specific algorithms.](https://github.com/open-quantum-safe/liboqs#license).

 ![Infographic on architecture.](misc/liboqs_mobile.png)

Figure 1: Current architecture for FlutterLiboqs. (Dotted lines mean items that are not currently implemented.)
Current Design

Flutter

To make the prototype work correctly on a mobile phone, the process is as follows:

•	Liboqs must be compiled in a development environment (typically desk or laptop) to the appropriate operating system (Android or iOS) and abi (i86, i86_64, arm7, arm64).
o	Recent updates to MacOS will not support building non-64-bit applications.
•	iOS shared objects must be built into a .framework file or a .dylib that is signed using XCode.
•	The liboqs library should also be built for the developer environment for unit testing. 
•	A flutter package titled LiboqsFlutter exposes liboqs functions to run in Flutter.
•	An example script provides a mobile UI to show the scripts in action.

Flask / Python

To prototype communication across servers. 
•	A simple flask api has been developed to send keys via JSON.

Additional Work / TODO

•	Use the LiboqsFlutter library to set up OQS’s liboqs fork on a local server to the mobile app over a phone.
•	Prototype a mock connection to a local server from the mobile phone.
•	Prototype a mock signature / certification environment over mock TLS.
Known Challenges 

•	The current liboqs setup scripts do not configure for iOS.
•	The package builds the .so for the example, rather than into the library itself. This will require documentation on how to setup an app more generally.
•	Simplifying development environment:
o	It may be more effective to configure liboqs so that Flutter can build the library from source.
o	Would require changes to the CMakefile file in liboqs to accommodate this.
•	Recent MacOS upgrades do not support running lower than 64 bit.
•	More testing across platforms necessary.
•	Usual caveats for using postquantum in production.
