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


