# Backend Basics — Teoriakysymykset

Vastaa alla oleviin kysymyksiin **omin sanoin**. Tavoitteena on varmistaa, että ymmärrät keskeiset käsitteet — ei riitä, että kopioit vastauksen suoraan materiaalista. Kirjoita vastauksesi tähän tiedostoon kysymysten alle.

> **Vinkki:** Jos jokin kysymys tuntuu vaikealta, palaa lukemaan [Backend ja API](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/04-Advanced/WebAPI/Backend-and-API.md) ja [Controllers](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/04-Advanced/WebAPI/Controllers.md) -teoriamateriaalit.

---

## Osa 1: Backend ja API

### Kysymys 1: Frontend vs. Backend

Selitä omin sanoin, mikä ero on frontendillä ja backendillä. Anna esimerkki kummastakin.

**Vastaus:**


---

### Kysymys 2: Miksi API:a tarvitaan?

Miksi web-sovelluksissa frontend ja backend kommunikoivat API:n kautta? Miksi frontend ei hae tietoja suoraan tietokannasta?

**Vastaus:**


---

### Kysymys 3: REST-periaatteet

REST-arkkitehtuurissa käytetään **resursseja** ja **HTTP-metodeja**. Selitä mitä nämä tarkoittavat ja anna esimerkki.

**Vastaus:**


---

### Kysymys 4: CRUD

Mitä CRUD tarkoittaa? Listaa kaikki neljä operaatiota, selitä mitä kukin tekee ja kirjoita mikä HTTP-metodi vastaa kutakin operaatiota.

**Vastaus:**


---

## Osa 2: HTTP-metodit ja statuskoodit

### Kysymys 5: HTTP-metodit

Täytä alla oleva taulukko — kirjoita mitä kukin HTTP-metodi tekee ja mikä CRUD-operaatio siihen liittyy:

| HTTP-metodi | Mitä tekee? | CRUD-operaatio |
|-------------|-------------|----------------|
| GET | | |
| POST | | |
| PUT | | |
| DELETE | | |

---

### Kysymys 6: HTTP vs. HTTPS

Selitä omin sanoin mikä ero on HTTP:llä ja HTTPS:llä. Vastaa myös seuraaviin:

a) Mitä TLS-salaus tarkoittaa ja mitä se tekee?

**Vastaus:**


b) Miksi kehityksessä HTTP riittää, mutta tuotannossa HTTPS on pakollinen?

**Vastaus:**


c) Mitä tarkoittaa "kehityssertifikaatti" ja miksi selain saattaa varoittaa siitä?

**Vastaus:**


---

### Kysymys 7: Statuskoodit

Selitä mitä seuraavat statuskoodit tarkoittavat ja millaisessa tilanteessa kukin palautetaan:

- **200 OK:**
- **201 Created:**
- **204 No Content:**
- **400 Bad Request:**
- **404 Not Found:**
- **500 Internal Server Error:**

---

### Kysymys 8: Oikea statuskoodi

Mikä statuskoodi pitäisi palauttaa seuraavissa tilanteissa? Perustele vastauksesi.

a) Client hakee tuotetta ID:llä 5, mutta tuotetta ei löydy.

**Vastaus:**


b) Client lähettää POST-pyynnön ja uusi tuote luodaan onnistuneesti.

**Vastaus:**


c) Client lähettää POST-pyynnön mutta tuotteen nimi puuttuu.

**Vastaus:**


d) Client poistaa tuotteen onnistuneesti.

**Vastaus:**


---

## Osa 3: Controllers ja ASP.NET Core

### Kysymys 9: Controllerin rooli

Mikä on controllerin tehtävä ASP.NET Core Web API:ssa? Selitä omin sanoin mitä controller tekee, kun HTTP-pyyntö saapuu.

**Vastaus:**


---

### Kysymys 10: Attribuutit

Selitä mitä seuraavat attribuutit tekevät:

- `[ApiController]`:
- `[Route("api/[controller]")]`:
- `[HttpGet]`:
- `[HttpPost]`:
- `[HttpGet("{id}")]`:

---

### Kysymys 11: Reititys

Oletetaan, että sinulla on seuraava controller:

```csharp
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    [HttpGet]
    public IActionResult GetAll() { ... }

    [HttpGet("{id}")]
    public IActionResult GetById(int id) { ... }

    [HttpPost]
    public IActionResult Create(Order order) { ... }

    [HttpDelete("{id}")]
    public IActionResult Delete(int id) { ... }
}
```

Mikä endpoint käsittelee seuraavat pyynnöt? Kirjoita metodin nimi ja lopullinen reitti:

a) `GET /api/orders`

**Vastaus:**


b) `POST /api/orders`

**Vastaus:**


c) `GET /api/orders/7`

**Vastaus:**


d) `DELETE /api/orders/3`

**Vastaus:**


---

### Kysymys 12: Parametrien lähteet

ASP.NET Core -controllerissa parametrit voivat tulla eri paikoista. Selitä, mistä data tulee seuraavissa tapauksissa:

a) `[HttpGet("{id}")] public IActionResult GetById(int id)`

**Vastaus:**


b) `[HttpGet("search")] public IActionResult Search([FromQuery] string name)`

**Vastaus:**


c) `[HttpPost] public IActionResult Create(Product product)`

**Vastaus:**


---

## Osa 4: Soveltavat kysymykset

### Kysymys 13: Virheenkäsittely

Miksi on tärkeää tarkistaa `if (product == null)` ennen kuin palautetaan tuote? Mitä tapahtuisi, jos tämä tarkistus puuttuisi?

**Vastaus:**


---

### Kysymys 14: API:n suunnittelu

Suunnittele (älä koodaa) API kirjastojärjestelmälle. Mitä **endpointteja** tarvittaisiin kirjojen hallintaan? Täytä taulukko:

| HTTP-metodi | Reitti | Toiminto |
|-------------|--------|----------|
| | | |
| | | |
| | | |
| | | |

**Model-luokka:** Mitä kenttiä `Book`-luokassa pitäisi olla?

**Vastaus:**


---
