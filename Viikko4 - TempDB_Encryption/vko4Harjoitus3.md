Tee uusi tietokanta, siihen taulu ja muutama rivi dataa. Voit kokeilla jollain tutkia tietokantatiedoston sisältöä jos mahdollista. Huomaan, että tietokanta ei saa olla käytössä ja/tai SQL Server pitää olla sammutettuna että voi käsitellä tiedostoa.

Tietokanta on syytä suojata ja tehtävänä onkin TDE:llä kryptata juuri tekemäsi tietokanta.

```sql
CREATE DATABASE KryptausTesti;

use KryptausTesti;

CREATE TABLE SatunnaistaDataa(
	id	INT	PRIMARY KEY IDENTITY,
	Data	NVARCHAR(100));

INSERT INTO SatunnaistaDataa
VALUES	('TESTI'),
		('Lue tämä'),
		('Vielä jotain');
        
use master;

CREATE MASTER KEY ENCRYPTION BY PASSWORD = 'Syötä tähän hyvä salasana';

CREATE CERTIFICATE TDE_Certificate WITH SUBJECT = 'TDE Sertifikaatti';

GO

use KryptausTesti;

GO
CREATE DATABASE ENCRYPTION KEY
    WITH ALGORITHM = AES_256
    ENCRYPTION BY SERVER CERTIFICATE TDE_Certificate;
GO

-- Tässä vaiheessa Warning: The certificate used for encrypting the database encryption key has not been backed up.
-- You should immediately back up the certificate and the private key associated with the certificate.
-- If the certificate ever becomes unavailable or if you must restore or attach the database on another server,
-- you must have backups of both the certificate and the private key or you will not be able to open the database.

ALTER DATABASE KryptausTesti
    SET ENCRYPTION ON;
```