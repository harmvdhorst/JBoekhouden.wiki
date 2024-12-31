# Create

To create a **Relatie** use the code below
<br/><br/>
Note: the fields below are only the required ones, for more fields see the e-boekhouden api documentation

```java
AddRelatieRequest request = AddRelatieRequest.builder()
        .setCode("Example")
        .setBedrijf("Example")
        .setBP(BP.B)
        .build();

AddRelatieResponse response = api.addRelatie(request);

Long Rel_ID = response.Rel_ID;
```

# Get

To fetch a list of **Relatie** use the code below

```java
Filter filter = Filter.builder()
        .setTrefwoord("Example")
        .setCode("Example")
        .setID(0L)
        .build();

GetRelatiesResponse response = api.getRelaties(filter);

List<Relatie> relaties = response.Relaties;
```

# Update

To update a **Relatie** use the code below

```java
// a AddRelatieRequest is used because it completely the same as the update request
AddRelatieRequest request = AddRelatieRequest.builder()
        .setCode("Example")
        .setBedrijf("Example")
        .setBP(BP.B)
        .build();

UpdateRelatieResponse response = api.updateRelatie(request);

// this response has different error parsing
response.LastErrorCode;
response.LastErrorDescription;

```

