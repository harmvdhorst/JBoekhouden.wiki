# Get Saldi

To fetch a list of **Saldi** use the code below

```java
Filter filter = Filter.builder()
        .setKostenPlaatsId(0L)
        .setDatumVan(new Date())
        .setDatumTot(new Date())
        .setCategorie(Categorie.VW)
        .build();

GetSaldiResponse response = api.getSaldi(filter);

List<Saldo> saldi = response.Saldi;
```

# Get Saldo

To fetch a **Saldo** use the code below

```java
Filter filter = Filter.builder()
        .setGbCode("Example")
        .setKostenPlaatsId(0L)
        .setDatumVan(new Date())
        .setDatumTot(new Date())
        .build();

GetSaldoResponse response = api.getSaldo(filter);

Double saldo = response.Saldo;
```