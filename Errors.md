To fetch errors and see if something is wrong the Error class is used.

Important note: the error field is never null. To check for errors, check the LastErrorCode or LastErrorDescription

```java

// the Error object can be accessed in every response
// for example
AddFactuurResponse response = api.addfactuur(request);

Error error = response.error; // never null
error.LastErrorCode; // null when there is no error
error.LastErrorDescription; // null when there is no error

```