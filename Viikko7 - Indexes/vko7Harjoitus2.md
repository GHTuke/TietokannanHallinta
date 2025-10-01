## Tehtävä 2:

Harjoitus: Päivitykset, fillfactor ja indeksin ylläpito

Tässä harjoituksessa huomaat, miten indeksin fillfactor vaikuttaa päivitysten jälkeen syntyvään fragmentaatioon ja kuinka SQL Server tarjoaa kaksi vaihtoehtoa indeksin ylläpitoon: reorganize ja rebuild.

* Luo testitaulu AdventureWorksin yhteyteen

```sql
USE AdventureWorks;
GO

CREATE TABLE dbo.CustomerTest (
    CustomerID INT PRIMARY KEY,
    Name NVARCHAR(100),
    ModifiedDate DATETIME
);
GO

-- Lisää testidataa
DECLARE @i INT = 1;
WHILE @i <= 10000
BEGIN
    INSERT INTO dbo.CustomerTest VALUES (
        @i,
        CONCAT('Customer ', @i),
        GETDATE()
    );
    SET @i += 1;
END;
```

* 2. Luo ei-klusteroitu indeksi fillfactorilla
```sql
CREATE NONCLUSTERED INDEX IX_CustomerTest_Name
ON dbo.CustomerTest (Name)
WITH (FILLFACTOR = 90);
```

🔍 Fillfactor 90 % tarkoittaa, että sivuille jätetään 10 % tilaa tulevia muutoksia varten.

* Päivitä dataa niin, että sivut hajoavat (page splits)

```sql
UPDATE dbo.CustomerTest
SET Name = Name + ' updated'
WHERE CustomerID % 10 = 0;
```

🔄 Tässä päivitetään joka kymmenes rivi – monissa tapauksissa tiedon pidentyminen aiheuttaa sivujen jakautumista.
* Tarkista indeksin pirstoutuminen (fragmentaatio)

```sql
SELECT 
    ips.index_id,
    i.name AS index_name,
    ips.avg_fragmentation_in_percent,
    ips.page_count
FROM sys.dm_db_index_physical_stats (
    DB_ID('AdventureWorks'),
    OBJECT_ID('dbo.CustomerTest'),
    NULL,
    NULL,
    'LIMITED'
) AS ips
JOIN sys.indexes AS i
    ON ips.object_id = i.object_id AND ips.index_id = i.index_id
WHERE ips.page_count > 100;
```

📉 Jos avg_fragmentation_in_percent on yli 10–15 %, indeksi kannattaa reorganisoida. Jos se on yli 30 %, kannattaa uudelleenrakentaa.
* Korjaa pirstoutunut indeksi
        
    🛠 A. Reorganize (kevyt huolto)

```sql
ALTER INDEX IX_CustomerTest_Name
ON dbo.CustomerTest
REORGANIZE;
```

🏗 B. Rebuild (rakentaa koko indeksin uudelleen)

```sql
ALTER INDEX IX_CustomerTest_Name
ON dbo.CustomerTest
REBUILD WITH (FILLFACTOR = 90);
```

📝 Rebuild on raskas, mutta tehokkaampi, ja se myös päivittää tilastot.

## Kysymykset:

* Mikä vaikutus fillfactorilla oli päivitysten jälkeen?

Tiputtaaa fragmentaatio prosentin 0%, koska luo indeksin uudestaan niin, että jättää jokaiselle sivulle 10% tyhjää tulevia päivityksiä varten. Koska Indexi on luotu uudestaan on kaikki sivut ns. optimaalisesti täytetty sääntöjen puitteissa sillä hetkellä. Jatkossa jokaisella sivulla on 10% tilaa kun tehdään lisäyksiä tai päivityksiä ennen kuin sivu täyttyy ja tulee page split.

SQL Server:in dokumentaatiossa mainitaan, että fillfactoria ei pitäisi asettaa arvojen 100 tai 0 ulkopuolelle, ellei kyseisen tauluun johon indeksi kohdistuu, suuren käyttömäärän takia tapahdu suurta määrää page splittejä. (https://learn.microsoft.com/en-us/sql/relational-databases/indexes/reorganize-and-rebuild-indexes?view=sql-server-ver16)

* Milloin kannattaa käyttää REORGANIZE ja milloin REBUILD?

REORGANIZE suositeltavaa jos fragmentaatio on välillä 15-30% ja REBUILD, jos fragmentaatio on yli 30%. Muutamassa lähteessä mainitaan eri lukuja REORGANIZEN käytölle, mutta REBUILD tuntuu pysyvän suosituksena yli 30% kohdalla eli alaraja saattaa muutella.

* Mikä on fragmentaation ja sivujakautumisen (page split) suhde?

Page splitin yhteydessä levyn sisäinen tietorakenne ei päivity indeksin mukaiseksi. Eli kun sivu jakautuu kahdeksi voi uusi sivu löytyä eri paikasta levyltä kuin muut taulun indeksoidut sivut. Tämä johtaa levy fragmentaatioon kun sivut ovat eri paikoissa levyn sisällä, eivätkä peräkkäisenä luettavana jonona. (https://rafaelrampineli.medium.com/understanding-page-splits-in-sql-server-85b1d4605a94)

* Miten voisit estää sivujakautumia tuotantoympäristössä?

Tuotantoympäristössä sivujakautumia voi joko ennalta ehkäistä tai korjata jälkikäteen.

Ennalta ehkäistä voi määrittelemällä esim. fillfactor 80, tauluihin joihin kohdistuu paljon page splittejä johtuen niiden käyttöasteesta. Myös sekvenssimäiset pääavaimet, jotka täytetään automaattisesti INSERTin yhteydessä, vähentävät page splittejä, sillä taulut täytetään aina järjestyksessä. Pääavaimen automaattinen Clustered index ei siis voi mennä väärään järjestykseen INSERTien yhteydessä.

Jälkikäteen page splittejä voidaan vähentää suorittamalla huoltomaisesti REORGANIZE ja REBUIILD toimintoja indekseihin niiden ylittäessä tietyt rajat fragmentaation suhteen. Voidaan ajastaa tarvittaessa vaikka joka yölle fragmentaatioiden tarkistus ja automaattinen REORGANIZE ja REBUILD riippuen fragmentaation määärästä.