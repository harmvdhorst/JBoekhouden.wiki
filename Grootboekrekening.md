# Create

To create a **Grootboekrekening** use the code below
<br/><br/>
Note: the fields below are only the required ones, for more fields see the e-boekhouden api documentation

```java
import nl.harmvdhorst.jboekhouden.response.AddGrootboekrekeningResponse;

AddGrootboekrekeningRequest request = AddGrootboekrekeningRequest.builder()
        .setCode("Example")
        .setOmschrijving("Example")
        .setCategorie(Categorie.BAL)
        .build();

AddGrootboekrekeningResponse response = api.addGrootboekrekening(request);

Long Gb_ID = response.Gb_ID;
```

# Get

To fetch a list of **Grootboekrekening** use the code below

```java

Filter filter = Filter.builder()
        .setID("Example")
        .setCode("Example")
        .setCategorie(Categorie.BAL)
        .build();

GetGrootboekrekeningenResponse response = api.getGrootboekrekeningen(filter);


List<GrootboekRekening> rekeningen = response.Rekeningen;

```

# Update

To update a **Grootboekrekening** use the code below

```java
// a AddGrootboekrekeningRequest is used because it completely the same as the update request
AddGrootboekrekeningRequest request = AddGrootboekrekeningRequest.builder()
        .setCode("Example")
        .setOmschrijving("Example")
        .setCategorie(Categorie.BAL)
        .build();

UpdateGrootboekrekeningResponse response = api.updateGrootboekrekening(request);

// this response has different error parsing
response.LastErrorCode;
response.LastErrorDescription;

```