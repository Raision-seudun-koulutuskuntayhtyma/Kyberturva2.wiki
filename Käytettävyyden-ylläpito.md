# Käytettävyyden ylläpito

## Varmuuskopiot
Varmuuskopioinnin suunnittelussa huomioitava:

1. Media, johon varmistetaan: nauhat, levyt, pilvipalvelut
2. Miten usein varmuuskopiot tehdään, kuinka kauan varmistaminen kestää -> varmuuskopiointistrategiat

* Täysvarmistus (full backup): kaikki tiedot varmistetaan ja kaikkien tiedostojen arkistointiatribuutti asetetaan
* Differentiaalivarmistus (differential backup): kaikki edellisen täysvarmistuksen jälkeen muuttuneet tiedostot varmistetaan, muttei merkitä varmistetuiksi
* Inkrementaalivarmistus (incremental backup): edellisen varmistusken jälkeen muuttuneet tai lisätyt tiedostot varmistetaan ja merkitään varmistetuiksi.

Palauttaminen:

**Differentaalivarmistusstrategiassa** palautetaan ensin täysvarmistus ja sitten viimeinen differentiaalivarmistus. Ajan myötä differentaalivarmistusten ottamiseen tarvittava aika kasvaa ja kaikkia järjestelmiä ei voi käyttää silloin, kun varmistusta ollaan ottamassa.

**Inkrementaalivarmistuksessa** palautetaan ensin täysvarmistus ja kaikki inkrementaalivarmistukset samassa järjestyksessä kuin ne on otettu. Päivittäisen inkrementaalivarmistuksen vaatima aika pysyy "lyhyenä", mutta palautusaika yleensä pidempi kuin viimeisen differentiaalivarmistuksen tekniikassa.

### Miten hoidetaan varmistusten välillä lisätyt tai muutetut tiedot

Varmistusten välillä muuttuneet tiedot eivät sisälly varmuuskopioihin. Niiden säilymistä voidaan turvata:
1. Vikasietoisilla levyalijärjestelmillä -> **RAID** (Redundant Array of Inexpensive Disks), esim. peilaus (mirroring) tai kahdennus (duplexing)
[Raid-tasot Wikipediassa](https://en.wikipedia.org/wiki/Standard_RAID_levels)

2. Ryvästämällä palvelimia (clustering): samat tiedot tallennetaan useamman eri palvelimen muodostamaan ryväkseen eli klusteriin. Tiedot voidaan tallentaa samanaikaisesti tai siten, että päivitys tapahtuu yhteen palvelimeen, josta tiedot kopioidaan muihin palvelimiin (replikointi, replication).

3. Tapahtumankäsittelyä (transaction) tukevia tietokantoja käyttämällä: Tietokantaan tehdyt muutokset (CUD, Create, Update, Delete) kirjoitetaan tietokantatiedoston (database file) lisäksi erilliseen tapahtumalokitiedostoon (transaction log), joka sijoitetaan eri fyysiselle levylle tai palvelimelle kuin varsinainen tietokanta.

Palautus: Täysvarmistus + viimeinen differentaalikopio / kaikki inkrementaalikopiot + häntäloki (tail log)

**Palauttamista pitää säännöllisesti testata testiympäristössä**, varmistusmedian sisältö pitää myös verrata alkuperäiseen mediaan -> verify.

### Harjoitus tietokanan palauttamisesta 
Tässä harjoituksessa luodaan yksinkertainen tietokanta ja siihen taulu, johon syötetään joitakin testirivejä. Rivien syöttämisen jälkeen tehdään täysvarmistus (Full Backup), jonka ottamisen jälkeen tauluun syötetään rivi. Tietokanta tuhotaan. Seuraavaksi palautetaan viimeinen täysvarmistus ja mahdollisesti sen jälkeen otetut differentiaalivarmistukset (ei harjoituksessa). Palautuksen jälkeen tietokannasta puuttuvat varmuuskopion ottamisen jälkeen lisätyt rivit. Lokin palauttamisen jälkeen tietokanta on siinä tilassa kuin se oli vikaantumishetkellä. Tapahtumankäsittelyä tukevissa tietokannoissa juuri vikahetkellä syötetyt tai muutetut tiedot on aina tarvistettava erikseen, koska niiden vahvistaminen (commit) ei välttämättä ole tapahtunut ennen vikaantumista.

#### Tietokannan valmistelu ja varmistusten ottaminen
1. Tietokannan on palautustyypin (recovery model) on oltava FULL, jotta häntälokin (tail log) palauttaminen on mahdollista. Tämän voi tehdä graafisesta käyttöliittymästä tai TSQL-komennolla: `ALTER DATABASE Harjoitustietokanta SET RECOVERY FULL`.

2. Otetaan tietokannasta varmuuskopio joko graafisen käyttöliittymän avulla tai TSQL-komennolla:

```tsql
BACKUP DATABASE Harjoitustietokanta
TO DISK = 'C:\varmistukset\HarjoitustietokantaFull.bak' with FORMAT, INIT, COMPRESSION
```
Varmistuksille on oletuksena määritelty oma hakemisto SQL Serverin asennushakemiston alla, mutta tarvittaessa varmistuksen voi tehdä mille tahansa medialle. Todellisessa tuotantoympäristössä ei tietenkään tehdä varmistusta samalle levylle, jossa tietokanta tai loki sijaitsevat.

3. Syötetään tietokantaan lisää dataa

4. Tuhotaan tietokanta. Tuhoaminen saattaa vaatia olemassa olevien yhteyksien sulkemisen ja kannan irroittamisen palvelimesta (offline). Todellisuudessa esimerkiksi laiterikko poistaa tietokannan kaikissa tilanteissa, mutta demonstraatio saattaa vaatia tietokannan irrottamisen. Sen voi tehdä graafisesta käyttöliittymästä tai TSQL-komennolla:

```tsql
-- Siirrytään hallintatietokantaan Master
USE master;
GO

-- Irrotetaan tietokanta
ALTER DATABASE Harjoitustietokanta SET offline
```
Kun tietokantatiedostot `Harjoitustietokanta.mdf` ja `Harjoitustietokanta.dat`on tuhottu, tietokanta otetaan taas käyttöön komennolla:

```tsql
-- Siirrytään hallintatietokantaan Master
USE master;
GO
ALTER DATABASE Harjoitustietokanta SET ONLINE
```

5. Varmistetaan häntäloki eli edellisen täysvarmistuksen jälkeen syntynyt transaktioloki:
```tsql
-- Käynnistetään lokivarmistus, tarvitsee lisämäärääreen CONTINUE_AFTER_ERROR toimiakseen
BACKUP LOG Harjoitustietokanta
TO DISK = 'C:\varmistukset\HarjoitustietokantaTailLog.log'
WITH CONTINUE_AFTER_ERROR;
GO
```

6. Palautetaan edellinen täysvarmistus ja sen jälkeen häntäloki joko graafisessa käyttöliittymässä tai TSQL-skriptin avulla:

```tsql
-- Suoritetaan komennot hallintatietokannasta käsin
USE master

-- Palautetaan viimeinen täysvarmistus tietodostosta
RESTORE DATABASE Harjoitustietokanta
FROM DISK = 'C:\varmistukset\HarjoitustietokantaFull.bak'
WITH NORECOVERY;
GO

-- Palautetaan häntäloki 
RESTORE LOG Harjoitustietokanta
FROM DISK = 'C:\varmistukset\HarjoitustietokantaTailLog.log';
GO
```






