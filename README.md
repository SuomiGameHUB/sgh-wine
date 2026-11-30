# sgh-wine

Wine-versiot, jotka SGH Arkku -pelikäynnistin lataa, kun se käynnistää Windows-pelejä Linuxissa.

Molemmat versiot ovat Kron4ekin valmiita Wine 11.22 -käännöksiä (https://github.com/Kron4ek/Wine-Builds, julkaisu 11.22). Niistä on otettu mukaan vain ne tiedostot, joita Wine tarvitsee ajon aikana (`bin/wine`, `bin/wineserver`, `lib/` ilman staattisia kirjastoja ja `share/wine/`). Wineen itseensä ei ole tehty muutoksia.

## Tiedostot (julkaisu `wine-11.22`)

- `sgh-wine-11.22-wow64-1.zip`: tehty tiedostosta `wine-11.22-amd64-wow64.tar.xz`. Ajaa 32- ja 64-bittisiä Windows-ohjelmia, eikä koneelle tarvitse asentaa 32-bittisiä kirjastoja.
- `sgh-wine-11.22-full-1.zip`: tehty tiedostosta `wine-11.22-amd64.tar.xz`, jossa on Winen 16-bittisten ohjelmien lataaja. Lisäksi kansiossa `lib32/` ovat lataajan tarvitsemat 32-bittiset kirjastot muuttamattomina Debian 12:n (bookworm) i386-paketeista. Tiedosto `lib32/SOURCES.txt` luettelee jokaisen paketin, sen version ja SHA-256-tarkisteen, ja jokaisen paketin tekijänoikeustiedosto on sen vieressä nimellä `copyright-<paketti>`. Käynnistin kirjoittaa purkaessaan tiedoston `lib32/ld-linux.so.2` polun lataajan tulkkikenttään.
- `wine-11.22-source.tar.xz`: Wine 11.22:n koko lähdekoodi sellaisena kuin WineHQ sen julkaisee.

## Lisenssit ja lähdekoodi

- Wine on GNU Lesser General Public License 2.1 -lisenssin (tai sen myöhemmän version) alainen. Sen lähdekoodi on samassa julkaisussa tiedostona `wine-11.22-source.tar.xz` ja osoitteessa https://dl.winehq.org/wine/source/11.x/.
- Debianin kirjastoilla on omat vapaat lisenssinsä, jotka kerrotaan kunkin paketin `copyright-<paketti>`-tiedostossa. Jokaisen tiedostossa `lib32/SOURCES.txt` mainitun pakettiversion lähdekoodi on saatavilla Debianin arkistosta osoitteesta https://snapshot.debian.org/package/<lähdepaketti>/<versio>/.

Julkaistua tiedostoa ei koskaan korvata. Uusi versio saa uuden tiedostonimen.
