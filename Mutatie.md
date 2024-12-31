# Create

To create a **Mutatie** use the code below
<br/><br/>
Note: the fields below are only the required ones, for more fields see the e-boekhouden api documentation

```java
List<MutatieRegel> regels = new ArrayList<>();

// add some entries
regels.add(MutatieRegel.builder()
        .setBedragInvoer(0.0f)
        .setBedragExclBTW(0.0f)
        .setBedragBTW(0.0f)
        .setBedragInclBTW(0.0f)
        .setBTWCode(BTWCode.GEEN)
        .setBTWPercentage(0.0f)
        .setTegenrekeningCode("Example")
        .build());

AddMutatieRequest request = AddMutatieRequest.builder()
        .setSoort(Soort.FactuurVerstuurd)
        .setDatum(new Date())
        .setRekening("Example")
        .setRelatieCode("Example")
        .setFactuurnummer("Example")
        .setOmschrijving("Example")
        .setBetalingstermijn("Example")
        .setMutatieRegels(regels)
        .build();

AddMutatieResponse response = api.addMutatie(request);

Long Mutatienummer = response.Mutatienummer;
```

# Get

To fetch a list of **Mutatie** use the code below

```java
Filter filter = Filter.builder()
        .setMutatieNr(0L)
        .setMutatieNrVan(0L)
        .setMutatieNrTm(0L)
        .setFactuurnummer("Example")
        .setDatumVan(new Date())
        .setDatumTm(new Date())
        .build();

GetMutatiesResponse response = api.getMutaties(filter);

List<Mutatie> mutaties = response.Mutaties;
```
