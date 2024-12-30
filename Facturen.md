# Create

To create a **Factuur** use the code below
<br/><br/>
Note: the fields below are only the required ones, for more fields see the e-boekhouden api documentation

```java
// open a session if not already
api.openSession();

List<FactuurRegel> regels = new ArrayList<>();
        
regels.add(FactuurRegel.builder()
        .setCode("Example")
        .setOmschrijving("Example")
        .setBTWCode(BTWCode.GEEN)
        .setTegenrekeningCode("Example")
        .build());
        
AddFactuurRequest request = AddFactuurRequest.builder()
        .setRelatieCode("Example")
        .setDatum(new Date())
        .setFactuursjabloon("Example")
        .setRegels(regels)
        .build();

AddFactuurResponse response = api.addFactuur(request);

response.Factuurnummer;
```

# Get

To fetch a list of **Factuur** use the code below

```java

Filter filter = Filter.builder()
        .setFactuurnummer("12345")
        .setRelatiecode("Example")
        .setDatumVan(new Date())
        .setDatumTm(new Date())
        .build();

GetFacturenResponse response = api.getFacturen(filter);


List<Factuur> facturen = response.Facturen;

```