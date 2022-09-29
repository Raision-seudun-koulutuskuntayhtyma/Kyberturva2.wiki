# SQL Server
Verkkoon on asennettu tietokantapalvelin **DBServer1**, joka käyttää Microsoft SQL Server Standard 2019 tietokantamoottoria.

```
Asennushakemisto: C:\Program Files\Microsoft SQL Server\
Instanssi: MSSQLSERVER
Järjestelmätietokannat: C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data
Tavalliset tietokannat: C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data
Tapahtumaloki: C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Data
Varmuuskopiot: C:\Program Files\Microsoft SQL Server\MSSQL15.MSSQLSERVER\MSSQL\Backup

Analysis service
Datahakemisto: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Data
Lokihakemisto: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Log
Väliaikaishakemisto:C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Temp
Varmuuskopiot: C:\Program Files\Microsoft SQL Server\MSAS15.MSSQLSERVER\OLAP\Backup

Asennuksen initialisaatiotiedosto: C:\Program Files\Microsoft SQL Server\150\Setup Bootstrap\Log\20220922_112529\ConfigurationFile.ini
```
Täydellinen konfiguraatio löytyy [tästä](https://github.com/Raision-seudun-koulutuskuntayhtyma/Kyberturva2/blob/main/SQLServerConfiguration.txt)

## SQL Server -palvelutilit
Tietokantapalvelimien keskitettyä hallintaa varten luotiin seuraavat tunnukset:

| Name | Type | Description |
|---|---|---|
DBAgent | User | Hallinta-agentti	
DBAnalysis | User | SQL Server Analysis Service		
DBIntegration | User| SQL Integration Services (SIS)	
DBServer | User | SQL Server Database engine

Kaikkien palvelutunnusten salasana on `Q2werty`.

Palvelutunnukset voidaan luoda käyttämällä [tätä tiedostoa](https://github.com/Raision-seudun-koulutuskuntayhtyma/Kyberturva2/blob/main/docs/Palvelutilit.txt)

## Palomuuri
Tietokantapalvelimen paikalliseen palomuuriin on tehty sääntö `SQL Server`, joka sallii sisääntulevan liikenteen `TCP`-portiin `1433`.

Name | Group | Profile | Enabled | Action | Override | Program | Local Address | Remote Address | Protocol | Local Port | Remote Port | Authorized Users | Authorized Computers | Authorized Local Principals | Local User Owner | Application Package | 
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
SQL Server |  | Domain | Yes | Allow | No | Any | Any | Any | TCP | 1433 | Any | Any | Any | Any | Any | Any | 

Palomuurisäännön asetukset löytyvät [tästä](https://github.com/Raision-seudun-koulutuskuntayhtyma/Kyberturva2/blob/main/FirewallRuleSQLServer.txt)

## SQL Server protokollat
Palvelimella on käytössä seuraavat protokollat:

| Protocol Name | Status |
|---|---|
Shared Memory | Enabled
Named Pipes | Enabled
TCP/IP | Enabled

Management Studio ja muut asiakasohjelmistot käyttävät seuraavia protokollia:

| Name | Order | Enabled |
|---|---|---|
Shared Memory | 1 | Enabled
TCP/IP | 2 | Enabled
Named Pipes | 3 | Enabled
