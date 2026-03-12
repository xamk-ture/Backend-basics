# Backend Basics — Ensimmäinen Web API

Tervetuloa ensimmäiseen backend-harjoitukseen. Tässä harjoituksessa rakennat **ASP.NET Core Web API:n** alusta asti käyttämällä **controllereita**. Opit luomaan endpointteja, käsittelemään HTTP-pyyntöjä ja palauttamaan dataa JSON-muodossa.

Harjoituksen lopussa on itsenäinen osio, jossa rakennat oman controllerin ilman ohjausta.

---

## Mitä tarvitset?

Ennen aloittamista varmista, että sinulla on asennettuna:

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) (tai uudempi)
- Tekstieditori tai IDE (esim. **Visual Studio**, **Visual Studio Code** tai **Rider**)
- Terminaali / komentorivi

**Komentorivillä:** Tarkista .NET-asennus terminaalissa:

```bash
dotnet --version
```

**Visual Studiolla:** Valitse **Help → About Microsoft Visual Studio**. Tarkista että .NET 8.0 SDK on listattu asennettuna.

Jos saat versionumeron (esim. `8.0.100`), olet valmis.

---

## Mitä rakennamme?

Rakennamme **tuoterekisterin** (Product API), jossa voi:
- Hakea kaikki tuotteet
- Hakea yksittäisen tuotteen
- Lisätä uuden tuotteen
- Päivittää tuotteen tietoja
- Poistaa tuotteen

Tämä kattaa kaikki **CRUD-operaatiot** (Create, Read, Update, Delete).

> **CRUD** on lyhenne neljästä perusoperaatiosta, joita lähes jokainen API toteuttaa:
> - **C**reate = Luo uusi (POST)
> - **R**ead = Hae tietoa (GET)
> - **U**pdate = Päivitä (PUT)
> - **D**elete = Poista (DELETE)

---

## Lisämateriaali

Voit lukea nämä ennen harjoitusta tai sen aikana tarpeen mukaan.

**Teoriamateriaalit:**
- [Backend ja API](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/04-Advanced/WebAPI/Backend-and-API.md) — Mikä on backend, API, REST, HTTP-metodit
- [Controllers](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/04-Advanced/WebAPI/Controllers.md) — ASP.NET Core -kontrollerit ja reititys
- [JSON-perusteet](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/00-Basics/JSON.md) — JSON-tietomuoto

**Ulkoiset linkit:**
- [Microsoft: Create a Web API with ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-web-api)
- [Swagger / OpenAPI](https://learn.microsoft.com/en-us/aspnet/core/tutorials/web-api-help-pages-using-swagger)

---

# Ohjattu osio

## Vaihe 1: Projektin luominen

### Miksi tämä vaihe?

Jokainen ASP.NET Core -projekti alkaa projektin luomisella. Voit luoda projektin joko komentoriviltä tai Visual Studiolla.

### Vaihtoehto A: Komentorivi

Avaa terminaali ja luo uusi Web API -projekti:

```bash
dotnet new webapi -n ProductApi --use-controllers
```

Tämä komento:
- `dotnet new webapi` — luo uuden Web API -projektin
- `-n ProductApi` — antaa projektille nimen "ProductApi"
- `--use-controllers` — käyttää controller-pohjaista rakennetta (ei Minimal API:a)

Siirry projektin kansioon:

```bash
cd ProductApi
```

### Vaihtoehto B: Visual Studio

1. Käynnistä **Visual Studio**
2. Valitse **Create a new project** (tai File → New → Project)
3. Etsi hakukentästä **"ASP.NET Core Web API"** ja valitse se
4. Klikkaa **Next**
5. Määritä projektin asetukset:
   - **Project name:** `ProductApi`
   - **Location:** valitse kansio johon projekti luodaan
   - **Solution name:** voi jättää samaksi (`ProductApi`)
6. Klikkaa **Next**
7. **Additional information** -näytöllä varmista:
   - **Framework:** .NET 8.0 (tai uudempi)
   - **Use controllers:** valitse **Controllers** (älä valitse "Minimal APIs")
   - **Configure for HTTPS:** voi jättää valituksi
   - **Enable OpenAPI support:** valitse valituksi (Swagger)
8. Klikkaa **Create**

Visual Studio luo projektin ja avaa sen. Jos saat valmiiksi `WeatherForecastController`-esimerkin, se on oikein — poistamme sen myöhemmin.

### Projektin rakenne

Komento loi seuraavan kansiorakenteen:

```
ProductApi/
├── Controllers/
│   └── WeatherForecastController.cs   ← Esimerkkicontroller (poistetaan myöhemmin)
├── Properties/
│   └── launchSettings.json            ← Portit ja käynnistysasetukset
├── appsettings.json                   ← Sovelluksen asetukset
├── appsettings.Development.json       ← Kehitysasetukset
├── ProductApi.csproj                  ← Projektitiedosto
├── ProductApi.http                    ← HTTP-testipyyntöjä
├── Program.cs                         ← Sovelluksen käynnistys
└── WeatherForecast.cs                 ← Esimerkkimalli (poistetaan myöhemmin)
```

### Kokeillaan

**Komentorivillä:** Käynnistä sovellus:

```bash
dotnet run
```

**Visual Studiolla:** Paina **F5** tai klikkaa vihreää **Play**-nappia (Start) yläpalkin vasemmalla. Visual Studio käynnistää sovelluksen ja avaa selaimen automaattisesti.

Terminaaliin (tai Visual Studion Output-ikkunaan) tulostuu jotain tämän kaltaista:

```
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: http://localhost:5xxx
```

Avaa selaimessa osoite (porttinumero voi vaihdella):

```
http://localhost:5xxx/weatherforecast
```

> **Visual Studio:** Jos selain ei avaudu automaattisesti, tarkista Output-ikkunasta oikea portti ja avaa osoite manuaalisesti. Voit myös käyttää **Swagger UI** -linkkiä, jos se näkyy käynnistysvälilehdellä.

Jos näet JSON-dataa sääennusteista, sovellus toimii.

**Pysäytä sovellus:** Komentorivillä paina `Ctrl+C`. Visual Studiolla paina punaista **Stop**-nappia tai `Shift+F5`.

---

### launchSettings.json — Käynnistysasetukset

`Properties/launchSettings.json` määrittää miten sovellus käynnistyy kehitysympäristössä. Se ei vaikuta tuotantoympäristöön — tiedostoa käytetään vain paikallisesti kehittäessä.

```json
{
  "$schema": "https://json.schemastore.org/launchsettings.json",
  "profiles": {
    "http": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": false,
      "applicationUrl": "http://localhost:5162",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "https": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": false,
      "applicationUrl": "https://localhost:7152;http://localhost:5162",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

| Asetus | Selitys |
|--------|---------|
| `profiles` | Käynnistysprofiilien lista — voit valita profiilin käynnistyksen yhteydessä |
| `commandName` | `"Project"` = käynnistä .NET-projektina suoraan |
| `dotnetRunMessages` | Tulostaa `dotnet run` -viestit terminaaliin (esim. "Now listening on...") |
| `launchBrowser` | `false` = selain ei avaudu automaattisesti käynnistyksen yhteydessä |
| `applicationUrl` | Portti ja protokolla, jota sovellus kuuntelee |
| `ASPNETCORE_ENVIRONMENT` | Kertoo sovellukselle ympäristön — `Development` aktivoi Swagger UI:n (ks. `Program.cs`) |

> **Tärkeää:** Porttinumero (esim. `5162`) luodaan automaattisesti projektin luonnin yhteydessä. Se on sinun koneellasi eri kuin muilla — tämä on normaalia. Muista käyttää terminaalissa tai Output-ikkunassa näkyvää oikeaa porttinumeroa Swagger-osoitteessa (`http://localhost:PORTTI/swagger`).

**MUUTA** "launchBrowser": false -> "launchBrowser": true, jotta sovellus automaattisesti avaa selaimen. Sillä hyvin tietää, että se on lähtenyt käyntiin ja näet suoraan sieltä oikean osoitteen ja portin, jota sinun lokaali backend käyttää, eli esimerkiksi https://localhost:7152

#### HTTP vs HTTPS

**HTTP** (HyperText Transfer Protocol) on protokolla, jolla selain ja palvelin viestivät keskenään. Tieto liikkuu **salaamattomana** — kuka tahansa verkossa voi periaatteessa lukea sen.

**HTTPS** (HTTP **Secure**) on sama protokolla, mutta liikenne on **salattu TLS-salauksella** (aiemmin SSL). Kukaan ulkopuolinen ei pysty lukemaan viestin sisältöä, vaikka ne kaappaisivat liikenteen.

**TLS** (Transport Layer Security) on salausprotokolla, joka toimii HTTP:n alla. Se hoitaa kolme asiaa:

1. **Salaus** — viestit muutetaan salattuun muotoon ennen lähettämistä. Vain vastaanottaja pystyy purkamaan salauksen omalla avaimellaan.
2. **Todennus** — palvelimen **sertifikaatti** todistaa, että olet yhteydessä oikeaan palvelimeen eikä huijaussivustolle. Selain tarkistaa sertifikaatin luotettavuuden automaattisesti.
3. **Eheys** — varmistaa, että viesti ei ole muuttunut matkalla. Jos joku yrittää muokata paketteja, yhteys katkeaa.

```
Ilman TLS:                  TLS:n kanssa:
selain → "salasana=abc123"  selain → "x8Kp#mQ2..."  (salattu)
                                            ↓
                                    palvelin purkaa salauksen
                                    → "salasana=abc123"
```

TLS korvasi aiemman SSL-protokollan (Secure Sockets Layer) vuodesta 2015 alkaen, mutta arkikielessä puhutaan usein edelleen "SSL-sertifikaatista" vaikka tarkoitetaan TLS:ää.

```
HTTP:   selain ──── salaamaton teksti ────▶ palvelin
HTTPS:  selain ──── salattu data       ────▶ palvelin
```

| | HTTP | HTTPS |
|--|------|-------|
| Salaus | Ei | Kyllä (TLS) |
| Osoite alkaa | `http://` | `https://` |
| Portti (oletus) | 80 | 443 |
| Käyttö | Kehitys, sisäverkko | Tuotanto, julkinen internet |

**Kehityksessä HTTP riittää** — sovellus pyörii vain omalla koneellasi, joten salauksesta ei ole hyötyä. Tuotantoympäristössä HTTPS on aina pakollinen, koska liikenne kulkee julkisen internetin yli.

> **Kehityssertifikaatti:** Kun käytät `https`-profiilia paikallisesti, .NET käyttää itse allekirjoitettua kehityssertifikaattia. Selain saattaa varoittaa siitä — tämä on normaalia kehityksessä eikä tarkoita turvallisuusongelmaa. Voit asentaa kehityssertifikaatin komennolla `dotnet dev-certs https --trust`.

#### Profiilin valinta

- `http`-profiili — sovellus kuuntelee vain HTTP:llä (`http://localhost:5162`)
- `https`-profiili — sovellus kuuntelee sekä HTTPS:llä että HTTP:llä (`https://localhost:7152` ja `http://localhost:5162`)

```bash
dotnet run --launch-profile http
dotnet run --launch-profile https
```

Jos et anna profiilia, käytetään ensimmäistä profiilia (`http`).

---

## Vaihe 2: Program.cs — sovelluksen ymmärtäminen

### Miksi tämä vaihe?

Ennen kuin kirjoitat omaa koodia, on tärkeää ymmärtää miten sovellus käynnistyy. `Program.cs` on sovelluksen "pääkytkin".

### Mitä tehdään?

Avaa `Program.cs` ja tutustu sen sisältöön:

```csharp
WebApplicationBuilder builder = WebApplication.CreateBuilder(args);

// Add services to the container.
builder.Services.AddControllers();
builder.Services.AddOpenApi();

WebApplication app = builder.Build();

// Configure the HTTP request pipeline.
if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
}

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();

app.Run();
```

### Mitä kukin rivi tekee?

| Rivi | Selitys |
|------|---------|
| `WebApplication.CreateBuilder(args)` | Luo sovelluksen "rakentajan", joka konfiguroi palvelut |
| `AddControllers()` | Rekisteröi kaikki controller-luokat palveluiksi |
| `AddOpenApi()` | Lisää OpenAPI/Swagger-dokumentaation tuen |
| `app.Build()` | Rakentaa sovelluksen konfiguraation perusteella |
| `MapOpenApi()` | Aktivoi Swagger UI:n (vain kehityksessä) |
| `UseHttpsRedirection()` | Ohjaa HTTP-pyynnöt HTTPS:ään |
| `UseAuthorization()` | Aktivoi käyttöoikeuksien tarkistuksen |
| `MapControllers()` | Yhdistää controllerien reitit HTTP-pyyntöihin |
| `app.Run()` | Käynnistää palvelimen |

> **Tärkeintä tässä vaiheessa:** `AddControllers()` ja `MapControllers()` — ilman näitä controller-luokkasi eivät toimi. ASP.NET Core löytää controllerit automaattisesti projektista näiden kutsujen ansiosta.

### Swagger UI:n käyttöönotto

Oletusprojektissa on `AddOpenApi()` ja `MapOpenApi()`. Jotta saamme interaktiivisen Swagger-testaustyökalun käyttöön, päivitetään `Program.cs`. 

**Korvaa koko `Program.cs` sisältö seuraavalla:**

```csharp
WebApplicationBuilder builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

WebApplication app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();

app.Run();
```

Lisätyt rivit:
- `AddEndpointsApiExplorer()` — mahdollistaa endpointtien automaattisen dokumentoinnin
- `AddSwaggerGen()` — luo Swagger/OpenAPI-dokumentaation
- `UseSwagger()` ja `UseSwaggerUI()` — aktivoi Swagger UI:n selaimessa

> **Mikä on Swagger?** Swagger UI on graafinen työkalu, jolla voit testata API:si endpointteja suoraan selaimessa. Sinun ei tarvitse käyttää erillistä työkalua kuten Postmania — Swagger näyttää kaikki reitit ja antaa lähettää pyyntöjä nappia painamalla.

Kokeile, että swagger toimii. Käynnistä sovellus ja kun sovellus on käynnitynyt mene esim https://localhost:7193/swagger. Huomioi, että portti on eri sinun koneelle kuin esimerkissä, eli https://localhost:xxxx/swagger. Jos laitoit aiemmassa osiossa launchSettings.json tiedostossa launchBrowser": true, niin silloin pitäisi automaattisesti avautua selain ja siinä näkyä oikea portti ja voit vaan perään kirjoittaa /swagger

---

## Vaihe 3: Model-luokan luominen

### Miksi tämä vaihe?

**Model** (malli) on C#-luokka, joka määrittelee millaista dataa API käsittelee. Se on kuin "muotti" — kertoo mitä tietoja yksittäisellä tuotteella on.

Ilman mallia API ei tietäisi, millaista dataa se ottaa vastaan ja palauttaa.

### Mitä tehdään?

**1. Luo `Models`-kansio** projektin juureen:

**Komentorivillä:**
```bash
mkdir Models
```

**Visual Studiolla:** Solution Explorerissa klikkaa projektia (ProductApi) oikealla → **Add → New Folder** → kirjoita nimi `Models`.

**2. Luo tiedosto `Models/Product.cs`** ja kirjoita sinne:

**Visual Studiolla:** Klikkaa `Models`-kansiota oikealla → **Add → Class** → nimi `Product` → Add.

```csharp
namespace ProductApi.Models;

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string? Description { get; set; }
}
```

### Mitä tämä tarkoittaa?

| Rivi | Selitys |
|------|---------|
| `namespace ProductApi.Models;` | Nimitila — kertoo missä "kansiossa" luokka on koodissa |
| `public class Product` | Julkinen luokka nimeltä Product |
| `public int Id { get; set; }` | Tuotteen yksilöivä tunniste (kokonaisluku) |
| `public string Name { get; set; } = string.Empty;` | Tuotteen nimi (teksti, oletusarvo tyhjä merkkijono) |
| `public decimal Price { get; set; }` | Tuotteen hinta (desimaaliluku — `decimal` on tarkempi kuin `double` rahalle) |
| `public string? Description { get; set; }` | Valinnainen kuvaus (`?` tarkoittaa, että arvo voi olla `null` eli tyhjä) |

### Miten tämä liittyy JSON:iin?

Kun API palauttaa tuotteen, ASP.NET Core muuntaa tämän luokan automaattisesti JSON:ksi:

```
C# (palvelimella)              JSON (lähetetään clientille)
──────────────────             ────────────────────────────
new Product                    {
{                                "id": 1,
    Id = 1,                      "name": "Kahvikuppi",
    Name = "Kahvikuppi",         "price": 12.99,
    Price = 12.99m,              "description": null
    Description = null           }
}
```

---

## Vaihe 4: Ensimmäinen Controller — GET kaikki tuotteet

### Miksi tämä vaihe?

Nyt luomme ensimmäisen oman controllerin. Tämä on harjoituksen tärkein vaihe — opit miten HTTP-pyyntöjä käsitellään ASP.NET Coressa.

### Mitä tehdään?

**1. Poista esimerkkitiedostot** (emme tarvitse niitä):

**Komentorivillä:**
```bash
rm Controllers/WeatherForecastController.cs
rm WeatherForecast.cs
```

> Windows PowerShellissä käytä `del` tai `Remove-Item` komennon `rm` sijaan, jos `rm` ei toimi.

**Visual Studiolla:** Solution Explorerissa klikkaa tiedostoa oikealla → **Delete**. Poista `WeatherForecastController.cs` (Controllers-kansiosta) ja `WeatherForecast.cs` (projektin juuresta).

**2. Luo tiedosto `Controllers/ProductsController.cs`:**

**Visual Studiolla:** Klikkaa `Controllers`-kansiota oikealla → **Add → Class** → nimi `ProductsController` → Add. Korvaa luomassa oleva pohjakoodi alla olevalla koodilla.

```csharp
using Microsoft.AspNetCore.Mvc;
using ProductApi.Models;

namespace ProductApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private static readonly List<Product> _products = new()
    {
        new Product { Id = 1, Name = "Kahvikuppi", Price = 12.99m, Description = "Keraaminen kahvikuppi" },
        new Product { Id = 2, Name = "Teepannu", Price = 24.50m, Description = "Ruostumaton teräs" },
        new Product { Id = 3, Name = "Vesipullo", Price = 8.99m }
    };

    [HttpGet]
    public IActionResult GetAll()
    {
        return Ok(_products);
    }
}
```

### Mitä tässä tapahtuu? Käydään läpi rivi riviltä.

**Attribuutit luokan yläpuolella:**

```csharp
[ApiController]                    // "Tämä on API-kontrolleri"
[Route("api/[controller]")]        // Perusreitti: api/products
public class ProductsController : ControllerBase
```

- `[ApiController]` — kertoo ASP.NET Corelle, että tämä luokka on API-kontrolleri. Se aktivoi automaattisen validoinnin ja JSON-käsittelyn.
- `[Route("api/[controller]")]` — määrittää reitin. `[controller]` korvataan luokan nimellä ilman "Controller"-päätettä: `ProductsController` → `products`. Eli reitiksi tulee `api/products`.
- `: ControllerBase` — periytyminen. `ControllerBase` antaa käyttöön apumetodit kuten `Ok()`, `NotFound()` jne.

**Tietovarasto (staattinen lista):**

```csharp
private static readonly List<Product> _products = new() { ... };
```

Käytämme yksinkertaista listaa tietovarastona tietokannnan sijaan. `static` tarkoittaa, että sama lista säilyy pyyntöjen välillä niin kauan kuin sovellus on käynnissä. Oikeassa sovelluksessa käytettäisiin tietokantaa.

**Ensimmäinen endpoint:**

```csharp
[HttpGet]                          // Vastaa GET-pyyntöihin
public IActionResult GetAll()      // Metodin nimi (voi olla mikä vain)
{
    return Ok(_products);          // Palauta 200 OK + tuotelista JSON:na
}
```

- `[HttpGet]` — tämä metodi vastaa GET-pyyntöihin osoitteessa `api/products`
- `IActionResult` — palautyyppi, joka sisältää statuskoodin ja datan
- `Ok(_products)` — palauttaa statuskoodin 200 (OK) ja tuotelistan JSON-muodossa

---

### Käsite: IActionResult

`IActionResult` on **rajapinta** (interface), jonka toteuttavat kaikki apumetodien kuten `Ok()`, `NotFound()` ja `NoContent()` palauttamat oliot. Metodi lupaa palauttaa *jonkin* HTTP-vastauksen — mutta ei määrittele etukäteen mikä se on.

```
IActionResult (rajapinta)
│
├── OkObjectResult        ← Ok(data)           → 200 OK + JSON
├── NotFoundResult        ← NotFound()         → 404 Not Found
├── CreatedAtActionResult ← CreatedAtAction()  → 201 Created
├── NoContentResult       ← NoContent()        → 204 No Content
└── BadRequestResult      ← BadRequest(...)    → 400 Bad Request
```

Kun kirjoitat `return Ok(_products)`, tapahtuu seuraavaa:

1. `Ok(_products)` luo `OkObjectResult`-olion, johon on tallennettu tuotelista
2. ASP.NET Core kutsuu olion `ExecuteResultAsync`-metodia
3. Se asettaa HTTP-vastaukselle statuskoodin `200`
4. Serialisoi `_products`-listan JSON-muotoon
5. Kirjoittaa JSON:n HTTP-vastauksen bodyyn
6. Lisää headerin `Content-Type: application/json`

Koska paluutyyppi on rajapinta eikä konkreettinen luokka, voit palauttaa samasta metodista **eri statuskoodeja** eri tilanteissa:

```csharp
public IActionResult GetById(int id)
{
    Product? product = _products.FirstOrDefault(p => p.Id == id);

    if (product == null)
        return NotFound();   // → 404 Not Found (ei bodya)

    return Ok(product);      // → 200 OK + JSON-body
}
```

> **Miksi ei vain palauta `Product` suoraan?** Voisit kirjoittaa `public Product GetById(int id)`, mutta silloin et voi palauttaa `NotFound()` — metodi palauttaisi aina `Product`-olion tai `null`. `IActionResult` antaa kontrollin HTTP-vastaukseen: statuskoodin, bodyn ja headerit.

---

## Vaihe 5: Testaaminen Swaggerilla

### Miksi tämä vaihe?

Olet kirjoittanut ensimmäisen endpointin — nyt pitää testata toimiiko se. Swagger UI on sisäänrakennettu työkalu, jolla voit testata API:a suoraan selaimessa.

### Mitä tehdään?

**1. Käynnistä sovellus:**

**Komentorivillä:**
```bash
dotnet run
```

**Visual Studiolla:** Paina **F5** tai klikkaa vihreää **Play**-nappia. Visual Studio avaa selaimen automaattisesti — usein Swagger UI avautuu suoraan.

**2. Avaa Swagger UI selaimessa:**

```
http://localhost:5xxx/swagger
```

> **Komentorivillä:** Korvaa `5xxx` terminaalissa näkyvällä porttinumerolla.
> **Visual Studiolla:** Portti näkyy selaimen osoiterivillä tai Output-ikkunassa. Jos Swagger ei avaudu automaattisesti, lisää `/swagger` osoitteen loppuun.

**3. Testaa GET-endpoint:**

1. Löydät sivulta `GET /api/products` -endpointin
2. Klikkaa sitä avataksesi sen
3. Klikkaa **"Try it out"** -nappia
4. Klikkaa **"Execute"** -nappia

Sinun pitäisi nähdä vastaus:

```json
[
  {
    "id": 1,
    "name": "Kahvikuppi",
    "price": 12.99,
    "description": "Keraaminen kahvikuppi"
  },
  {
    "id": 2,
    "name": "Teepannu",
    "price": 24.50,
    "description": "Ruostumaton teräs"
  },
  {
    "id": 3,
    "name": "Vesipullo",
    "price": 8.99,
    "description": null
  }
]
```

Statuskoodi: **200 OK**

> **Vinkki:** Voit myös testata selaimella suoraan menemällä osoitteeseen `http://localhost:5xxx/api/products`. GET-pyynnöt toimivat suoraan selaimen osoiterivillä.

---

## Vaihe 6: Yksittäisen tuotteen haku (GET by ID)

### Miksi tämä vaihe?

Edellisessä vaiheessa haettiin kaikki tuotteet. Usein tarvitaan myös yksittäisen tuotteen haku sen tunnisteen (ID) perusteella.

### Mitä tehdään?

Lisää `ProductsController`-luokkaan uusi metodi `GetAll()`-metodin jälkeen:

```csharp
[HttpGet("{id}")]
public IActionResult GetById(int id)
{
    Product? product = _products.FirstOrDefault(p => p.Id == id);

    if (product == null)
    {
        return NotFound();
    }

    return Ok(product);
}
```

### Mitä tässä tapahtuu?

```csharp
[HttpGet("{id}")]    // GET api/products/{id}  — esim. GET api/products/1
```

`{id}` on **route-parametri**. Se tarkoittaa, että URL:n osa täytetään dynaamisesti. Kun käyttäjä pyytää `api/products/5`, niin `id` saa arvon `5`.

```csharp
Product? product = _products.FirstOrDefault(p => p.Id == id);
```

`FirstOrDefault` hakee listasta ensimmäisen tuotteen, jonka Id vastaa haettua. Jos tuotetta ei löydy, palautetaan `null`.

```csharp
if (product == null)
{
    return NotFound();    // 404 Not Found — tuotetta ei löytynyt
}

return Ok(product);       // 200 OK — tuote löytyi, palautetaan JSON:na
```

Tässä on tärkeä konsepti: **virheenkäsittely**. Hyvä API palauttaa oikean statuskoodin tilanteen mukaan — 200 kun kaikki ok, 404 kun resurssia ei löydy.

### Testaa Swaggerilla

1. **Käynnistä sovellus uudelleen:** Komentorivillä `dotnet run`. Visual Studiolla paina **F5** (tai Stop ja sitten Play uudelleen).
2. Avaa Swagger: `http://localhost:5xxx/swagger`
3. Testaa `GET /api/products/1` → pitäisi palauttaa Kahvikuppi (200 OK)
4. Testaa `GET /api/products/999` → pitäisi palauttaa 404 Not Found

---

## Vaihe 7: Tuotteen lisääminen (POST)

### Miksi tämä vaihe?

Tähän asti olemme vain lukeneet dataa (GET). Nyt opimme **luomaan** uutta dataa POST-pyynnöllä. Tämä on CRUD:n "C" (Create).

### Mitä tehdään?

Lisää controlleriin uusi metodi:

```csharp
private static int _nextId = 4;

[HttpPost]
public IActionResult Create(Product product)
{
    product.Id = _nextId++;
    _products.Add(product);

    return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);
}
```

> **Huom:** Lisää `_nextId`-kenttä luokan yläosaan (samaan kohtaan missä `_products`-lista on). Se pitää kirjaa seuraavasta vapaasta ID:stä.

### Mitä tässä tapahtuu?

```csharp
[HttpPost]    // Vastaa POST-pyyntöihin osoitteessa api/products
```

POST tarkoittaa "luo uusi resurssi". Kun client lähettää POST-pyynnön JSON-bodyn kanssa, ASP.NET Core muuntaa JSON:n automaattisesti `Product`-olioksi.

```csharp
public IActionResult Create(Product product)
```

`Product product` -parametri saa arvonsa pyynnön **bodysta** (JSON). `[ApiController]`-attribuutin ansiosta `[FromBody]` on automaattinen — sinun ei tarvitse kirjoittaa sitä erikseen.

Esimerkki: kun client lähettää:
```json
{
  "name": "Termospullo",
  "price": 19.99,
  "description": "Pitää juoman kuumana"
}
```

ASP.NET Core luo automaattisesti `Product`-olion, jossa `Name = "Termospullo"`, `Price = 19.99m` jne.

```csharp
product.Id = _nextId++;       // Anna uusi ID (4, 5, 6...)
_products.Add(product);        // Lisää listaan
```

```csharp
return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);
```

`CreatedAtAction` palauttaa:
- Statuskoodin **201 Created** (resurssi luotiin onnistuneesti)
- **Location-headerin**, joka kertoo missä uusi resurssi löytyy (esim. `api/products/4`)
- **Luodun tuotteen** JSON-muodossa

> **Miksi 201 eikä 200?** REST-käytäntöjen mukaan uuden resurssin luominen palauttaa 201 Created, ei 200 OK. Tämä kertoo clientille selkeästi, että jotain uutta syntyi.

### Testaa Swaggerilla

1. Avaa Swagger UI (Visual Studiolla sovellus voi jo olla käynnissä — jos ei, paina F5)
2. Löydä `POST /api/products`
3. Klikkaa **"Try it out"**
4. Kirjoita Request body -kenttään:

```json
{
  "name": "Termospullo",
  "price": 19.99,
  "description": "Pitää juoman kuumana"
}
```

5. Klikkaa **"Execute"**
6. Tarkista vastaus: 201 Created

Tarkista vielä, että tuote lisättiin: testaa `GET /api/products` — listassa pitäisi nyt olla 4 tuotetta.

---

## Vaihe 8: Tuotteen päivittäminen (PUT)

### Miksi tämä vaihe?

Entä jos tuotteen hinta muuttuu tai nimi pitää korjata? PUT-metodi mahdollistaa olemassa olevan resurssin päivittämisen.

### Mitä tehdään?

Lisää controlleriin:

```csharp
[HttpPut("{id}")]
public IActionResult Update(int id, Product product)
{
    Product? existing = _products.FirstOrDefault(p => p.Id == id);

    if (existing == null)
    {
        return NotFound();
    }

    existing.Name = product.Name;
    existing.Price = product.Price;
    existing.Description = product.Description;

    return Ok(existing);
}
```

### Mitä tässä tapahtuu?

```csharp
[HttpPut("{id}")]    // PUT api/products/{id}  — esim. PUT api/products/1
```

PUT vaatii kaksi asiaa:
1. **Route-parametri** `{id}` — kertoo mikä tuote päivitetään (tulee URL:sta)
2. **Body** `Product product` — uudet tiedot (tulee pyynnön JSON-rungosta)

```csharp
Product? existing = _products.FirstOrDefault(p => p.Id == id);

if (existing == null)
{
    return NotFound();    // Tuotetta ei löydy → 404
}
```

Ensin tarkistetaan, löytyykö päivitettävä tuote. Jos ei löydy, palautetaan 404.

```csharp
existing.Name = product.Name;
existing.Price = product.Price;
existing.Description = product.Description;

return Ok(existing);    // Palautetaan päivitetty tuote → 200 OK
```

Päivitetään olemassa olevan tuotteen kentät uusilla arvoilla ja palautetaan päivitetty tuote.

### Testaa Swaggerilla

1. Testaa `PUT /api/products/1` bodylla:

```json
{
  "name": "Premium Kahvikuppi",
  "price": 15.99,
  "description": "Käsinmaalattu keraaminen kuppi"
}
```

2. Vastauksen pitäisi olla 200 OK päivitetyillä tiedoilla
3. Testaa `PUT /api/products/999` → 404 Not Found

---

## Vaihe 9: Tuotteen poistaminen (DELETE)

### Miksi tämä vaihe?

Viimeinen CRUD-operaatio — poistaminen. Tämä on usein yksinkertaisin endpoint.

### Mitä tehdään?

Lisää controlleriin:

```csharp
[HttpDelete("{id}")]
public IActionResult Delete(int id)
{
    Product? product = _products.FirstOrDefault(p => p.Id == id);

    if (product == null)
    {
        return NotFound();
    }

    _products.Remove(product);
    return NoContent();
}
```

### Mitä tässä tapahtuu?

```csharp
[HttpDelete("{id}")]    // DELETE api/products/{id}
```

DELETE poistaa resurssin. URL kertoo mikä resurssi poistetaan.

```csharp
_products.Remove(product);
return NoContent();           // 204 No Content
```

`NoContent()` palauttaa statuskoodin **204 No Content** — pyyntö onnistui, mutta ei ole mitään palautettavaa (koska tuote poistettiin).

> **Miksi 204 eikä 200?** Kun resurssi on poistettu, ei ole järkevää palauttaa dataa. 204 kertoo clientille: "Toiminto onnistui, mutta ei ole mitään näytettävää."

### Testaa Swaggerilla

1. Testaa `DELETE /api/products/3` → 204 No Content
2. Testaa `GET /api/products` → nyt vain 2 tuotetta
3. Testaa `DELETE /api/products/3` uudelleen → 404 Not Found (jo poistettu)

---

## Yhteenveto — Mitä opimme?

Olet nyt rakentanut täydellisen CRUD API:n. Kertauksena mitä tehtiin:

| Vaihe | Mitä tehtiin | HTTP-metodi | Statuskoodi |
|-------|-------------|-------------|-------------|
| Projektin luominen | `dotnet new webapi --use-controllers` | - | - |
| Model-luokka | `Product.cs` datan rakenteen kuvaamiseen | - | - |
| Hae kaikki | `GetAll()` — palauttaa tuotelistan | GET | 200 OK |
| Hae yksi | `GetById(id)` — palauttaa yhden tuotteen | GET | 200 / 404 |
| Luo uusi | `Create(product)` — lisää tuotteen | POST | 201 Created |
| Päivitä | `Update(id, product)` — muuttaa tuotetta | PUT | 200 / 404 |
| Poista | `Delete(id)` — poistaa tuotteen | DELETE | 204 / 404 |

### Valmis controller

Tältä valmiin `ProductsController.cs`-tiedoston pitäisi näyttää:

```csharp
using Microsoft.AspNetCore.Mvc;
using ProductApi.Models;

namespace ProductApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private static readonly List<Product> _products = new()
    {
        new Product { Id = 1, Name = "Kahvikuppi", Price = 12.99m, Description = "Keraaminen kahvikuppi" },
        new Product { Id = 2, Name = "Teepannu", Price = 24.50m, Description = "Ruostumaton teräs" },
        new Product { Id = 3, Name = "Vesipullo", Price = 8.99m }
    };

    private static int _nextId = 4;

    [HttpGet]
    public IActionResult GetAll()
    {
        return Ok(_products);
    }

    [HttpGet("{id}")]
    public IActionResult GetById(int id)
    {
        Product? product = _products.FirstOrDefault(p => p.Id == id);

        if (product == null)
        {
            return NotFound();
        }

        return Ok(product);
    }

    [HttpPost]
    public IActionResult Create(Product product)
    {
        product.Id = _nextId++;
        _products.Add(product);

        return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);
    }

    [HttpPut("{id}")]
    public IActionResult Update(int id, Product product)
    {
        Product? existing = _products.FirstOrDefault(p => p.Id == id);

        if (existing == null)
        {
            return NotFound();
        }

        existing.Name = product.Name;
        existing.Price = product.Price;
        existing.Description = product.Description;

        return Ok(existing);
    }

    [HttpDelete("{id}")]
    public IActionResult Delete(int id)
    {
        Product? product = _products.FirstOrDefault(p => p.Id == id);

        if (product == null)
        {
            return NotFound();
        }

        _products.Remove(product);
        return NoContent();
    }
}
```

---

# Itsenäiset harjoitukset

Nyt on sinun vuorosi. Alla on tehtäviä, joissa rakennat uuden controllerin **itse**. Käytä ohjatussa osiossa oppimiasi taitoja.

---

## Harjoitus 1: CategoryController

Luo uusi controller `CategoriesController`, joka hallinnoi tuotekategorioita. Toteuta samaan tyyliin kuin ohjatussa osiossa: käytä staattista listaa, joka simuloi tietokantaa (älä käytä oikeaa tietokantaa).

**1. Luo Model-luokka `Models/Category.cs`:**

```csharp
public class Category
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
}
```

**Alkudata:**

Lisää controlleriin staattiseen listaan valmiiksi muutama kategoria, esim. "Keittiötarvikkeet", "Elektroniikka", "Vaatteet".

**2. Luo `Controllers/CategoriesController.cs` ja toteuta seuraavat endpointit:**

| Metodi | Reitti | Toiminto | Statuskoodi |
|--------|--------|----------|-------------|
| GET | `api/categories` | Hae kaikki kategoriat | 200 |
| GET | `api/categories/{id}` | Hae kategoria ID:llä | 200 / 404 |
| POST | `api/categories` | Luo uusi kategoria | 201 |
| DELETE | `api/categories/{id}` | Poista kategoria | 204 / 404 |


**Testaa Swaggerilla**, että kaikki endpointit toimivat oikein.

---

## Harjoitus 2: Hakutoiminto

Lisää `ProductsController`-luokkaan hakuendpoint, jolla voi etsiä tuotteita nimen perusteella.

**Toteuta endpoint:**

| Metodi | Reitti | Toiminto |
|--------|--------|----------|
| GET | `api/products/search?name=kahvi` | Hae tuotteet joiden nimessä on hakusana |

**Vihje:** Käytä `[FromQuery]`-attribuuttia parametrille ja LINQ:n `Where`- ja `Contains`-metodeja suodattamiseen.

```csharp
[HttpGet("search")]
public IActionResult Search([FromQuery] string name)
{
    // Toteuta haku tähän
}
```

[FromQuery] tarkoittaa, että parametrin arvo luetaan URL-osoitteen query-parametreista (eli ?-merkin jälkeen tulevista arvoista).
Esimerkiksi pyynnössä api/products/search?name=kahvi muuttuja name saa arvon "kahvi".

**Testaa:**
- `GET /api/products/search?name=kuppi` → palauttaa Kahvikupin
- `GET /api/products/search?name=xyz` → palauttaa tyhjän listan

---

## Harjoitus 3: Validointi

Paranna `ProductsController`:n `Create`- ja `Update`-metodeja lisäämällä syötteen tarkistuksia.

**Vaatimukset:**
- Tuotteen nimi ei saa olla tyhjä → palauta `400 Bad Request` virheviestin kanssa
- Tuotteen hinta ei saa olla negatiivinen → palauta `400 Bad Request`
- Tuotteen nimen pituus max 100 merkkiä → palauta `400 Bad Request`

**Vihje:** Käytä `BadRequest("Virheilmoitus")` -metodia.

```csharp
if (string.IsNullOrWhiteSpace(product.Name))
{
    return BadRequest("Tuotteen nimi on pakollinen.");
}
```

---

## Palautus

Palauta työ GitHub-repoon. Varmista, että:
- Projekti käynnistyy (komentorivillä `dotnet run`, Visual Studiolla F5)
- Swagger UI toimii ja näyttää kaikki endpointit
- Ohjatun osion `ProductsController` on toteutettu
- Itsenäiset harjoitus osiot on tehty
- Vastaa [teoriakysymyksiin](questions.md)
