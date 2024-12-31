# Get Administraties

To fetch a list of **Administratie** use the code below

```java
GetAdministratiesResponse response = api.getAdministraties();

List<Administratie> administraties = response.Administraties;
```

# Get Artikelen

To fetch a list of **Artikel** use the code below

```java
Filter filter = Filter.builder()
        .setArtikelID(0L)
        .setArtikelOmschrijving("Example")
        .setArtikelCode("Example")
        .setGroepOmschrijving("Example")
        .setGroepCode("Example")
        .build();

GetArtikelenResponse response = api.getArtikelen(filter);

List<Artikel> artikelen = response.Artikelen;
```

# Get Kostenplaatsen

To fetch a list of **Kostenplaats** use the code below

```java
Filter filter = Filter.builder()
        .setKostenPlaatsId(0L)
        .setKostenplaatsParentID(0L)
        .setOmschrijving("Example")
        .build();

GetKostenplaatsenResponse response = api.getKostenPlaatsen(filter);

List<Kostenplaats> kostenplaatsen = response.Kostenplaatsen;
```

# Get OpenPosten

To fetch a list of **OpenPost** use the code below

```java
import nl.harmvdhorst.jboekhouden.objects.OpenPost;

// the OpSoort enum is used here
GetOpenPostenResponse response = api.getOpenPosten(OpSoort.Crediteuren);

List<OpenPost> openposten = response.Openposten;
```