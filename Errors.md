To fetch errors and see if something is wrong the Error class is used.

```java

// the Error object can be accessed in every response
// for example
AddFactuurResponse response = api.addfactuur(request);

Error error = response.error;
error.LastErrorCode;
error.LastErrorDescription;

```