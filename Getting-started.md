For getting started with this library we need an instance of the JBoekhouden class

```java
// this api object can be used to call all the requests this library has to offer
JBoekhouden api = JBoekhouden.builder()
        .setUsername("username")
        .setSecurityCodes("code1", "code2")
        .setSource("Example") // optional
        .setAdministratieGUID("Example") // only fill in, if a sub session is needed
        .build();

// now we can open a session (required for the other requests to work)
api.openSession();

```

For all requests click [here](https://github.com/harmvdhorst/JBoekhouden/wiki/Requests)