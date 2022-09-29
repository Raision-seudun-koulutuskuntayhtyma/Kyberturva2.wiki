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

| Name |Type | Description |
|---|---|---|
DBAgent | User | Hallinta-agentti	
DBAnalysis | User | SQL Server Analysis Service		
DBIntegration | User| SQL Integration Services (SIS)	
DBServer | User | SQL Server Database engine

## Palomuuri
Tietokantapalvelimen paikalliseen palomuuriin on tehty sääntö `SQL Server`, joka sallii sisääntulevan liikenteen `TCP`-portiin `1433`.
