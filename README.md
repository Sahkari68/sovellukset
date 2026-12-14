# Sähkö Turkia Oy:n sovelluslista

Tämä lista näkyy sovellusten kohdassa **Muut sovelluksemme**. Sovellukset hakevat sen kerran vuorokaudessa ja tallentavat sen, joten lista näkyy myös ilman verkkoyhteyttä. Mainosverkostoa tai seurantaa ei käytetä, eikä pyynnössä lähetetä käyttäjän tietoja.

Osoite: `https://sahkari68.github.io/sovellukset/apps.json`

## Julkaisu GitHub Pagesiin (kerran)

1. Luo GitHubiin uusi **julkinen** repositorio nimeltä `sovellukset` (GitHub Desktop: File → New repository, ja julkaisun yhteydessä poista ruksi kohdasta *Keep this code private*).
2. Kopioi tämän kansion sisältö repoon (`apps.json`, `icons/`, `README.md`). Valitse Commit ja sitten Push.
3. Avaa GitHubissa **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main / (root) → Save**.
4. Muutaman minuutin päästä lista on osoitteessa yllä. Tarkista se selaimella.

Kun lisäät sovelluksen tai muutat listaa, muokkaa `apps.json`-tiedostoa ja tee Push. Sovellukset päivittävät listan vuorokauden kuluessa.

## Kentät

| Kenttä | Selitys |
|---|---|
| `id` | Sovelluksen pakettinimi (Androidin applicationId). Sovellus piilottaa listasta itsensä tällä tunnisteella. |
| `name` | Nimi |
| `desc` | Lyhyt kuvaus, enintään noin 80 merkkiä |
| `icon` | Kuvakkeen osoite (PNG, neliö, esim. 192 × 192). Jos kuvake ei lataudu, näytetään nimen alkukirjain. |
| `age` | Ikäraja kaupassa: 3, 7, 12, 16 tai 18 |
| `hidden` | `true` piilottaa sovelluksen kaikista listoista, esim. kun se on vielä tarkastuksessa. Poista kenttä tai vaihda arvoksi `false`, kun sovellus on kaupassa. |
| `android`, `windows`, `ios`, `web` | Kauppalinkki kullekin alustalle. Tyhjä kenttä tarkoittaa, että sovellus ei näy sillä alustalla. |

Listan alussa oleva `more`-kenttä sisältää linkin kehittäjäsivulle kaupassa (painike *Kaikki sovelluksemme*). Tyhjällä alustalla painiketta ei näytetä.

**Kuvakkeet:** `icons`-kansion kuvakkeet on rajattu Play-kaupan kuvakaappauksesta. Ne kelpaavat aluksi, mutta parempilaatuiset saat Play Consolesta: *Kaupan sivun asetukset → Sovelluksen kuvake* (512 × 512). Tallenna ne samoilla nimillä.

## Ikärajat

Jokainen sovellus näyttää vain sovellukset, joiden ikäraja on **sama tai matalampi** kuin sen omassa kaupassa. Mainostettavan sisällön pitää sopia myös esittelevän sovelluksen käyttäjille. Esimerkiksi:

- Talon huoltokirja (3+) näyttää vain 3+-sovellukset.
- Jos Kehukone on 12+, se ei näy Talon huoltokirjassa. Kehukoneessa voi näkyä Talon huoltokirja (3+).

Merkitse siis `age`-kenttään jokaisen sovelluksen todellinen ikäraja Google Playsta tai Microsoft Storesta. Talon huoltokirjassa oma ikäraja on asetettu koodiin (`SELF_AGE = 3`), ja samoin tehdään muihin sovelluksiin.
