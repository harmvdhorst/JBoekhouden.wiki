# Welcome to the JBoekhouden wiki!
For installation instructions click [here](https://github.com/harmvdhorst/JBoekhouden/wiki/Installation)

### Design
* For this library I have chosen for the POJO approach. This is because (in my opinion) it is the easiest to use.
* All requests in this library use a Builder to create an instance of themselves, again for ease of use.
* Some of the string fields are replaced with an enum to make it less error sensitive.

### What features are implemented
* All add/create requests
* All update requests
* All get request
* Support for both OpenSession and OpenSessionSub + CloseSession
* Support for AutoLogin
* Basic data verification

### TODO
* More data verification
* Better filter system