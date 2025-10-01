## Tehtävä 2:

Valitse joku tietokanta tai tee uusi. Lisää taulu:

CREATE TABLE Tilaus (
    TilausID INT PRIMARY KEY,
    AsiakasID INT NOT NULL, -- ei tehdä viiteavainta mihinkään toiseen tauluun
    TilausPvm DATETIME NOT NULL -- oletusarvona voi olla lisäyshetki
);

    Tee ensi skripti, joka lisää 10 sekunnin välein Tuote-tauluun vaikka 10 riviä, AsiakasID on satunnainen luku välillä [1-10000]. Sopivan viiveen saat komennolle WAITFOR DELAY ja toiston voit tehdä WHILE-lauseella.

    Ota tietokannasta varmistus

    Aja edellinen skripti uudelleen mutta lisää 50 riviä.

    Ota varmistus niin, että voi tarpeen mukaan palauttaa tilanteen haluttuun ajanhetkeen.

    Toista kohdat 3 ja 4 muutaman kerran.

    Palauta tietokanta valitsemaasi ajanhetkeen ja tarkista että se onnistui. Aineisto ainakin pitäisi olla sellainen, että palautuspisteen tarkistaminen onnistuu.
```sql
use TakkulaPOISTA

DROP TABLE Tilaus;

-- lisätty IDENTITY, että ei tarvitse pyörittää looppiin primary keyn lisäystä
CREATE TABLE Tilaus (
    TilausID INT PRIMARY KEY IDENTITY,
    AsiakasID INT NOT NULL, -- ei tehdä viiteavainta mihinkään toiseen tauluun
    TilausPvm DATETIME NOT NULL -- oletusarvona voi olla lisäyshetki
);

-- Luodaan muuttuja jota käytetään loopissa
DECLARE @i INT = 0;
-- WHILE loop kunnes tehty 50 syöttöä
WHILE @i < 50
BEGIN
	-- random numero väliltä 1-10000, RAND luo random desimaaliluvun välille 0 ja 1. Kerrotaan se 10000 ja pyöristetään alaspäin.
	-- +1 lopussa varmistaa, että arvo on aina vähintään 1
	INSERT INTO Tilaus VALUES(FLOOR(RAND() * 10000) +1 , getdate());

	SET @i = @i + 1;
	WAITFOR DELAY '00:00:10';
END


-- Tietokannan backup tallentaminen
BACKUP DATABASE TakkulaPOISTA
TO DISK = 'C:\TestiBackup\TakkulaPOISTA.bak'
WITH FORMAT, INIT, NAME = 'Full Backup of TakkulaPOISTA';

-- Tietokanna logien backup
BACKUP LOG TakkulaPOISTA
TO DISK = 'C:\TestiBackup\TakkulaPOISTA_Log.trn'
WITH INIT, NAME = 'Transaction Log Backup for TakkulaPOISTA';

-- tietokannan palautus
RESTORE DATABASE TakkulaPOISTA
FROM DISK = 'C:\TestiBackup\TakkulaPOISTA.bak'
WITH REPLACE, NORECOVERY;

-- palautetaan tarkka aika logista
RESTORE LOG TakkulaPOISTA
FROM DISK = 'C:\TestiBackup\TakkulaPOISTA_Log.trn'
WITH STOPAT = '2025-05-05T12:14:00', RECOVERY;
```
dbcc showcontig komennolla voidaan tarkistaa yksittäisen taulun fragmentoituminen.
dbcc checktable tarkistaa taulun tai view:n rakenteiden eheyden.
dbcc checkdb ajaa kokoelman komentoja, jotka tarkastavat tietokannan eheyden. (dbcc checkalloc, checktable, checkcatalog ja validointeja)

Tietokannan fragmentoitumisen korjaamiseen voidaan käyttää indexien uudelleen organisointia tai niiden uudelleen rakentamista. Uudelleen rakennuksen yhteydessä indeksit aina dropataan ja luodaan uudestaan. dbcc checkdb REPAIR_REBUILD pystyy myös uudelleen rakentamaan indeksejä.

SQL Server dokumentaatio suosittelee käsittelemään REPAIR funktioita aina BEGIN TRANSACTION sisällä, jotta tarvittaessa voidaan palauttaa transaktiota edeltävä tietokannan tilanne. Dokumentaatio myös suosittelee mielummin palauttamaan logeista toimivan version tietokannasta. Varsinkin REPAIR_ALLOW_DATA_LOSS suositellaan käyttämään vain tilanteessa, jossa ei ole mitään muita vaihtoehtoja eikä backupista voida palauttaa.

Tietokanta täytyy asettaa single_user moodiin ennen kuin REPAIR funktioita voi käyttää.