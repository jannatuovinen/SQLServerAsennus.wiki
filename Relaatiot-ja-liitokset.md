# Relaatiot
Termillä relaatio tarkoitetaan kaikkea tietokannan sisäistä rakennetta. Useimmin relaatiotermiä kuitenkin käytetään, silloin kun puhutaan miten kaksi taulua kytketään toisiinsa perus-viite-avainparin avulla. Pyrkimyksenä on estää virheellisen tiedon tallentaminen tietokantaan. Perus-viite-avainparin avulla voidaan myös rajoittaa tietojen päivittämistä ja poistamista tietokannasta.

Taulujen välisiä relaatioita ovat esim. seuraavat:

* Yksi-yhteen -> turha, taulut voidaan yhdistää yhdeksi tauluksi
* Yksi-moneen -> tavoite
* Monta-moneen -> puretaan välittävän käsitteen (taulun) avulla kahdeksi yksi-moneen-relaatioksi

![image](https://github.com/jannatuovinen/SQLServerAsennus/assets/156067718/dd26813e-f42d-4706-936e-854bcca3b278)

Ylläolevassa kuvassa on yksi-moneen-relaatio `Työntekijä`-taulun ja `Liittymä`-taulun välillä. Pallo tarkoittaa nollaa, pystyviiva yhtä ja haarukka montaa. Relaation tyyppi luetaan "yhdellä työntekijällä on nolla, yksi tai monta liittymää". Kuvassa on standardoitu esitystapa. Useimmat tietokannan hallintajärjestelmät esittävät tämän eri tavalla, esim. SQL Server näyttää relaation muodossa:

![image](https://github.com/jannatuovinen/SQLServerAsennus/assets/156067718/e9de9796-14a0-4f00-97af-0ec4708629f6)

Yhdistämisen jälkeen tilanne on tämä:

Avain kuvaa yhtä ja äärettömän merkki monta.

## Yksi-yhteen relaatio
Seuraavassa esimerkissä yhdellä työntekijällä on yksi työnimike. Relaatio on sallittu, mutta turha, sillä taulut voidaan yhdistää.

![image](https://github.com/jannatuovinen/SQLServerAsennus/assets/156067718/48cdf150-5313-4bdf-a8b9-1b0cdde888f9)

Yhdistämisen jälkeen tilanne on tämä:

![image](https://github.com/jannatuovinen/SQLServerAsennus/assets/156067718/686b278c-018d-4d5b-8869-8d1c60c393af)

## Monta-moneen-relaatio
Monta-moneen-relaatiot ovat mahdollisia ja jopa sallittuja monissa SQL-toteutuksissa. Hyvä tapa on kuitenkin hankkiutua niistä eroon purkamalla relaatio kahdeksi yksi-moneen-relaatioksi. Erimerkissä työntekijällä voi olla monta puhelinnumeroa, mutta yhtä puhelinta ei voi käyttää useampi henkilö.

![image](https://github.com/jannatuovinen/SQLServerAsennus/assets/156067718/3fa9f88b-67eb-4269-af8b-2b9c140ec7f7)


Kuvassa on määritelty monta-moneen liitos. Todellisuudessa samaa puhelinnumeroa ei voi kirjoittaa `liittymä`-tauluun toistamiseen, koska se on oltava taulun perusavaintietona ainutkertainen. Yhtenä ratkaisuna voisi tehdä siten, että perusavain muodostuisi puhelinnumerosta ja työntekijäID:sta. Yleisin ratkaisu on kuitenkin tehdä uusi taulu `Liittymän käyttäjä`, joka käyttää viiteavaimina sekä `Puhelinnumero`a, että `Työntekijä`ID:tä.

![image](https://github.com/jannatuovinen/SQLServerAsennus/assets/156067718/263abfef-ee6e-4cc7-9358-ec072f15a1ed)

Taulussa tiedot ovat viiteavaimina, jolloin alkuperäisten taulujen perusavainrakennetta ei tarvinnut muuttaa. Jos tauluissa on syötettyjä tietoja, perusavainmuutokset eivät yleensä enää onnistu.

## Viite-eheys
Relaatioiden avulla on tarkoitus ylläpitää tietojen oikeellisuutta eli viite-eheyttä (refential intergity) tietokannassa. Perus-viiteavain-pari estää sellaisen tiedon käyttämisen viiteavaimena, jota ei löydy perusavaimen taulusta. Tämä on tärkeää tietoja syötettäessä  (INSERT). Päivitystä (UODATE) ja poistoja varten voidaan tehdä lisäasetuksia, joiden avulla perusavaimen muutos tai poisto päivittyy automaattisesti viiteavaimeen.

![image](https://github.com/jannatuovinen/SQLServerAsennus/assets/156067718/786b345f-d5d3-4150-b316-52b36255290d)

* `Cascade` (vyörytys): perusavaimen muutokset vaikuttavat viiteavaimeen
* `No Action` viiteavain jää ennalleen
* `Restrict`: Jos tietoa on käytetty viiteavaimena, sitä ei voi muuttaa tai poistaa.
* `Set Null`: Poistetaan viiteavaimen arvo asettamalla se tyhjäksi
* `Set Default`: Asetetaan viiteavaimen arvoksi sille määritelty oletusarvo

Taulun tietojen pakollisuus vaikuttaa oleellisesti siihen, mitä vaihtoehtoja voi valita.

# Liitosehdot
Relaatiot vaikuttavat tietojen syöttöön, päivittämiseen ja poistamiseen. Vastaavasti tietojen hakemiseen (SELECT) halutaan vaikuttaa määrittelemällä liitosehtoja (JOIN). SQL Server luo liitosehtoja automaattisesti relaatioiden perusteella helpottaen ohjelmoijan työtä. Muissa tietokannan hallintajärjestelmissä näin ei tehdä, vaan ohjelmoija joutuu määrittelemään liitosehdot käsin.

* Sisäliitos (INNER JOIN) -> tulee oletuksena perus-viiteavain-parista
* Ristiliitos (CROSS JOIN) -> ehdot puuttuvat kokonaan, kaikki mahdolliset kombinaatiot
* Vasen ulkoliitos (LEFT OUTER JOIN)
* Oikea ulkoliitos (RIGHT OUTER JOIN)
* Täydellinen ulkoliitos (FULL OUTER JOIN)
* Luonnollinen liitos (NATURAL JOIN)

Liitokset voidaan korvata oikean tulosjoukon (Result set) saamiseksi korvata myös sopivilla WHERE-ehdoilla, mutta liitoksia käyttämällä saadaan parempi suorituskyky.

## Ristiliitos
Jos liitosehtoa tai WHERE-ehtoja ei määritellä saadaan ristiliitos, jossa on taulujen rivimäärien tulon verran tietoja.

```tsql
-- Liitosehto puuttuu -> CROSS JOIN
SELECT Sukunimi, Etunimi, Puhelinnumero
FROM Tyontekija, Liittyma
```

## SISÄLIITOS
Yleisin tyyppi , haluamme tiedot kaikista työntekijöistä, joille on merkitty puhelinnumero `liittymä`-tauluun

```tsql
-- Sisäliitos taulujen välillä
SELECT Sukunimi, Etunimi, Puhelinnumero
FROM Tyontekija INNER JOIN Liittyma ON
Tyontekija.TyöntekijäID = Liittyma.TyontekijaID
```
Taulujen määrää voi halutessaan kasvattaa määrittelemällä lisää liitosehtoja:

```tsql
-- Sisäliitos kolmen taulun välillä

SELECT Sukunimi, Etunimi, Puhelinnumero
FROM Tyontekija INNER JOIN Liittyma ON
Tyontekija.TyöntekijäID = Liittyma.TyontekijaID 
INNER JOIN Liittymatyyppi ON Liittyma.LiittymatyyppiID = Liittymatyyppi.LiittymatyyppiID
```

## Vasen ja oikea ulkoliitos
Sisäliitos näyttää vain ne rivit, joissa vastinkenttien arvot ovat samat, jos tarvitaan luettelo kaikista työntekijöistä ja heidän numeroistaan, myös puhelimettomista se tehtäisiin seuraavasti:

-- Vasen ulkoliitos
SELECT Sukunimi, Etunimi, Puhelinnumero
FROM Tyontekija LEFT JOIN Liittyma ON
Tyontekija.TyöntekijäID = Liittyma.TyontekijaID

SQL Server tukee muotoa `LEFT JOIN`, jolloin `OUTER`-sanan voi jättää pois. Koska koodissa `Työntekijä`-taulu on `Liittymä`-taulun vasemmalla puolella, käytetään `LEFT JOIN`-liitosta.

## SQL-Server ei tue luonnollista liitosta. Joissakin muissa SQL-murteissa, (esim. PostgreSQL) se on tuettu. Jos tauluissa on saman nimisiä sarakkeita, niistä tulee automaattisesti sisäliitosta vastaava ehto.

```sql
-- Luonnollinen liitos
SELECT Sukunimi, Etunimi, Puhelinnumero
FROM Tyontekija NATURAL JOIN Liittyma

Luonnollisen liitoksen käyttämistä pidetään yleisesti huonona ohjelmointitapana