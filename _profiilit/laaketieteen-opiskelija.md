# Profiili: lääketieteen opiskelija tai nuori lääkäri

Sopii, kun omistaja opiskelee lääketiedettä tai on vastavalmistunut, tekee opinnäytettä tai muuta
tutkimusta, ja tekee tai on aloittamassa kliinistä työtä (sijaisuudet, kesätyöt, erikoistuminen).
Sovellettavissa muillekin terveysalan opiskelijoille ja ammattilaisille. Tekoäly ehdottaa näitä
projekteja ja kysyy, mitä muutetaan.

## Ehdotetut projektit

| Projekti | Tyyppi | Mitä kuuluu |
|---|---|---|
| `OPINNAYTE` | opinnot | Opinnäyte tai tutkimus: käsikirjoitus, aineisto, lähteet, ohjaajan palaute, tiedekunnan vaatimukset, aikataulu palautukseen. |
| `OPINNOT` | opinnot | Kurssit, tentit, harjoittelut, suoritukset, valmistumiseen puuttuvat asiat. Jätä pois, jos opinnot ovat ohi. |
| `TYO` | työ | Työpaikat ja sijaisuudet, työvuorot, sopimukset, hakemukset, perehdytys, koulutukset, erikoistumisen suunnittelu. |
| `OPPIMINEN` | työ | Oma kliininen muistikirja: hoitolinjat, tarkistuslistat, lääkeasiat, opitut asiat aiheittain, aina lähteen kanssa. |
| `TALOUS` | oma | Palkat, verokortti, opintotuki ja laina, vakuutukset, ammattiliitto, potilasvakuutus, isot hankinnat. |
| `OMA` | henkilökohtainen | Arki, koti, perhe, matkat, hankinnat, harrastukset (vain se, minkä omistaja haluaa kirjata). |

Yhdistä `OPINNOT` ja `OPINNAYTE`, jos opinnäyte on ainoa jäljellä oleva suoritus. `OPPIMINEN` voi alkaa
yhtenä tiedostona `TYO`-projektin sisällä ja erota omaksi, kun se kasvaa.

## Mitä perustetaan heti

**OPINNAYTE**
- `muistiinpanot/vaatimukset.md`: tiedekunnan ohjeet (rakenne, pituus, tiivistelmä, viittaustyyli, tekoälyn
  käytön raportointi, plagiaatintarkistus, julkaisuarkisto ja tiedostomuoto), jokainen lähteen ja hakupäivän kanssa.
- `muistiinpanot/ohjaus.md`: ohjaaja, tapaamiset, saatu palaute ja mitä sen perusteella muutettiin.
- `versiot.md`: mikä versio on lähetetty kenelle ja milloin; tiedostojen polut.
- `muistiinpanot/tekoalyn-kaytto.md`: loki siitä, mihin tekoälyä on käytetty (haku, tarkistus, kielenhuolto,
  taitto, luonnostelu), jotta raportointi on palautushetkellä valmiina ja rehellinen.

**OPINNOT**
- `suoritukset.md`: mitä on tehty, mitä puuttuu, määräpäivät.

**TYO**
- `tyopaikat.md`: paikka, ajanjakso, yhteyshenkilö, sopimuksen pääkohdat, tila (haettu, sovittu, tehty).
- `muistiinpanot/hakemukset.md`: CV:n ja hakemusten versiot ja polut.

**OPPIMINEN**
- `README.md`: aihehakemisto. Jokaisessa muistiinpanossa lähde (hoitosuositus, oppikirja, artikkeli) ja päivämäärä.

**TALOUS**
- `muistiinpanot/rytmi.md`: toistuvat päivät (palkka, verokortin muutokset, opintolainan lyhennykset, vakuutukset, jäsenmaksut).

## Erityissäännöt (lisätään projektien CLAUDE.md:hin)

- **Ei potilastietoja, koskaan.** Megabrainiin, keskusteluun tai liittimiin ei viedä mitään, mistä potilaan
  voisi tunnistaa: ei nimiä, henkilötunnuksia, syntymäaikoja, osoitteita, kuvia, potilaskertomuksen tekstiä
  eikä harvinaisen tapauksen tunnistavaa yhdistelmää (paikka + aika + diagnoosi). Tapauksista opitaan
  yleistettynä: "iäkäs potilas, rintakipu, opittu asia X". Jos omistaja alkaa kertoa tunnistettavaa, pysäytä ja muistuta.
- **Tekoäly ei tee hoitopäätöksiä.** Kliinisissä kysymyksissä vastaus on opiskelun ja tiedonhaun tuki: lähde
  mainitaan aina (hoitosuositus, lääketietokanta, alkuperäisartikkeli), annokset ja vasta-aiheet tarkistetaan
  virallisesta lähteestä, ja epävarma merkitään `⚠️ vahvista`. Päätös ja vastuu ovat omistajalla ja hänen ohjaajallaan.
- **Opintosuoritukset ja oppilaitoksen tekoälylinja.** Ennen kuin tekoäly auttaa palautettavassa työssä, tarkista
  oppilaitoksen ohje tekoälyn käytöstä ja kirjaa se `vaatimukset.md`:hen. Omistajan oma teksti pysyy omistajan
  tekstinä: tekoäly ehdottaa, tarkistaa ja taittaa, mutta ei kirjoita lopullista arvioitavaa tekstiä hänen
  puolestaan, ja jokainen käyttökerta kirjataan `tekoalyn-kaytto.md`:hen.
- **Lähteet tarkistetaan alkuperäisestä.** Viitettä ei kirjoiteta muistista: jokainen artikkeli haetaan
  tietokannasta (PubMed tai vastaava) ja luvut tarkistetaan tiivistelmästä tai kokotekstistä. Keksitty viite on pahin virhe.
- **Laskelmat ohjelmallisesti.** Taulukot ja tunnusluvut lasketaan skriptillä aineistosta, ei käsin eikä päässä,
  ja skripti säilytetään projektissa, jotta tulos on toistettavissa.
- **Työnantajan aineisto.** Työpaikan sisäisiä ohjeita, potilasjärjestelmän näkymiä tai vuorolistoja, joissa on
  muiden nimiä, ei kopioida megabrainiin ilman lupaa. Kirjataan vain oma vuoro ja julkinen tieto.

## Hyviä ensimmäisiä tehtäviä (askel I)

- Koota opinnäytteen tilanne yhdelle sivulle: mitä on valmiina, mitä puuttuu, mitä ohjaajalta tarvitaan, aikataulu palautukseen.
- Tarkistaa käsikirjoituksen lähdeluettelo tietokannasta ja listata korjattavat.
- Tehdä valmistumiseen puuttuvista suorituksista lista määräpäivineen.
- Käydä läpi tulevan kuukauden kalenteri: vuorot, tentit, määräpäivät.
- Päivittää CV ja tehdä hakemuspohja seuraavaa työpaikkaa varten.
