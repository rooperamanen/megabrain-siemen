# Jaetut kansiot

Tänne tulevat kansiot, jotka jaat jonkun toisen kanssa: puoliso, perhe, työpari, tiimi, kirjanpitäjä.
Muu megabrain on vain sinun. Kansio on tyhjä, kunnes ensimmäinen jako tehdään.

## Periaate

| | Oma megabrain | Jaettu kansio `jaetut/<NIMI>/` |
|---|---|---|
| Kuka näkee | vain sinä | kaikki osalliset |
| Kuka kirjoittaa | sinä ja sinun tekoälysi | jokainen osallinen ja hänen tekoälynsä |
| Synkkaus | oma tapasi (`SAILYTYS.md`) | oma jako: yksityinen git-repo tai Syncthing-jako |
| Mitä sinne kuuluu | kaikki oma | vain se, mistä on yhdessä sovittu |

Jokaisella osallisella on oma megabraininsa ja oma tekoälynsä. Jaettu kansio näkyy kummankin megabrainissa
samassa paikassa (`jaetut/<NIMI>/`), ja kumpikin tekoäly lukee sen keskustelun alussa.

## Ennen perustamista sovitaan yhdessä

1. **Mitä jaetaan.** Listaa aiheet (esim. kodin asiat, lomat, yhteinen talous, lapsen harrastukset, yhteinen
   projekti). Kaikki muu pysyy omassa megabrainissa.
2. **Mitä ei jaeta.** Sano ääneen myös rajat: oma työ, oma terveys, lahjat ja yllätykset, keskeneräiset ajatukset.
3. **Miten synkataan.** Pelkkä teksti: yksityinen git-repo, johon molemmilla on pääsy (historia näyttää, kuka
   muutti mitä). Kuvia ja isoja tiedostoja: Syncthing-jako koneiden välillä. Pilvikansion jaettu kansio käy
   myös, mutta ristiriitakopioita syntyy, jos kaksi muokkaa samaa tiedostoa.
4. **Kuka saa muuttaa mitä.** Oletus: kumpikin saa lisätä, toisen kirjoittamaa ei poisteta kysymättä.

## Perustaminen (tekoäly tekee, kun osalliset ovat sopineet yllä olevan)

1. Kopioi `_pohja/` → `jaetut/<NIMI>/` ja täytä placeholderit.
2. Kirjoita sen `CLAUDE.md`:n alkuun: **"Tämä kansio on jaettu: <ketkä>. Kaikki tänne kirjoitettu näkyy
   heille."**, mitä kansioon kuuluu ja mitä ei (kohdat 1 ja 2), ja miten se synkkaa.
3. Kytke synkkaus: `git init` + yksityinen etärepo, tai Syncthing-jako. Megabrainin oma `.gitignore` sulkee
   `jaetut/*/`-kansiot jo pois; jos megabrain synkkaa Syncthingillä tai pilvikansiolla, sulje jaettu kansio
   pois siitäkin (`.stignore`), ettei se kulje kahta reittiä.
4. Toinen osallinen ottaa saman kansion omaan megabrainiinsa polkuun `jaetut/<NIMI>/`.
5. Kirjaa jako `PROFIILI.md`:n kohtaan "Tekniikka" ja `PROJEKTIT.md`:hen omalle rivilleen (tyyppi `jaettu`).

## Käytössä

- Muutoksiin merkitään, kenen pyynnöstä ne tehtiin: toinen lukee ne ilman keskustelua.
- Tehtävissä on aina tekijän nimi.
- Git-jaossa: hae ennen työtä, tallenna ja lähetä työn jälkeen (`git pull`, `git commit`, `git push`).
- Jos jokin kuuluu sittenkin vain yhdelle, se siirretään pois, ei jätetä "piiloon" jaettuun kansioon.
