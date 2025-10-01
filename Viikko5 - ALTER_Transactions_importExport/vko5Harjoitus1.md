## Tehtävä 1:

Takkulan tietokannassa pääavaimet ovat merkkijonoja. Käytännössä tämä alkaa aiheuttaa pientä kiusaa koodaajille ja he päättävät muuttaa kaikki avaimet INT-tyyppisiksi ja lisäksi IDENTITY -määreellä automaatisesti generoituviksi.

* Tehtävänä on miettiä ja toteuttaa muutos yhden skriptitiedoston avulla peräkkäisillä komennoilla.
* Tarvittaessa voit tehdä uuden tietokannan TakkulaV2, johon ensin siirrät/kopioit/luot Takkulan tietokannan sisältöineen ja sitten teet tarvittavat muutokset.
* Miten muutos kannattaa tehdä?
* Pystyykö sen tekemään?
* Mikä on hankalin asia toteuttaa muutoksessa?

Rehellisesti sanottuna en tiedä onko kehittämäni tapa kauhean järkevä, ainakin työläs jo näin pienessä tietokannassa. Todellisuudessa tämäkään ei MUUTA olemassaolevien avainten tietotyyppiä, mutta ainakin jatkossa avaimet ovat int identity tyyppisiä ja data säilyy.

Alkuun mietin `UPDATE aine SET ainenro_tmp = RIGHT(ainenro, LEN(ainenro) - 1);` tyyppistä ratkaisua, josta sitten lähteä vaihtamaan tietotyyppiä, ongelmaksi nousi että IDENTITY tyyppiä ei voi muokata olemassa olevaan kolumniin.

Muutos on tehtävissä, hankalin osuus siinä on varmistaa eri constraintien poistaminen ja uudelleen luonti, niin että data ei katoa tai muutu.

Muutos kannattaisi tehdä yhteistyössä ohjelmistokehityksen kanssa, niin että kun on varmistettu, että tietokanta päivitys toimii skriptin avulla. Tehdään tarvittavat muutokset tietokantaa käyttäviin ohjelmistoihin käyttäen päivitettyä tietokantaa kehitysympäristössä ja päivitykset ajetaan lyhyessä aikavälissä peräjälkeen. Näin minimoidaan downtime itse ohjelmistoille, eikä synny tilanteita joissa kutsutaan tietokantaa vanhoilla avaimilla.

```sql
use TakkulaPOISTA;
begin tran;
-- luodaan uusia ID kenttiä
ALTER TABLE aine ADD aineID INT IDENTITY;
ALTER TABLE opettaja ADD opettajaID INT IDENTITY;
ALTER TABLE oppilas ADD oppilasID INT IDENTITY;

-- luodaan tauluihin jotka käyttää foreign key:nä olemassa olevia ID:tä uudet kolumnit joita käytetään myöhemmin
ALTER TABLE kurssi ADD aineID INT ;

ALTER TABLE suoritus ADD aineID INT;
ALTER TABLE suoritus ADD oppilasID INT;
GO
-- joinataan vanhan id:n perusteella uusien ID arvot olemassa oleviin tauluihin
UPDATE suoritus SET aineID = a.aineID FROM suoritus s JOIN aine a ON s.ainenro = a.ainenro;
GO
UPDATE suoritus SET oppilasID = o.oppilasID FROM suoritus s JOIN oppilas o ON s.oppilasnro = o.oppilasnro;
GO
UPDATE kurssi SET aineID = a.aineID FROM kurssi k JOIN aine a ON k.ainenro = a.ainenro;
GO
-- update jälkeen päivitys vielä, että taulut not null joten voidaan käyttää avaimina
ALTER TABLE kurssi ALTER COLUMN aineID INT NOT NULL;
ALTER TABLE suoritus ALTER COLUMN aineID INT NOT NULL;
ALTER TABLE suoritus ALTER COLUMN oppilasID INT NOT NULL;
GO
-- aloitetaan tiputtamalla foreign key constraintit tauluista
-- työläästi kaikki tarkistettu exec sp_help avulla
ALTER TABLE kurssi DROP CONSTRAINT FK__KURSSI__ainenro__3C69FB99;
ALTER TABLE suoritus DROP CONSTRAINT FK__SUORITUS__4316F928;
GO
-- tiputetaan primary key constraintit
ALTER TABLE aine DROP CONSTRAINT PK__AINE__3360683B5D4B8B92;
ALTER TABLE opettaja DROP CONSTRAINT PK__OPETTAJA__CE568795262A4DF0;
ALTER TABLE oppilas DROP CONSTRAINT PK__OPPILAS__7912696F4C8DBAA1;
GO
ALTER TABLE suoritus DROP CONSTRAINT PK__SUORITUS__08070CD586BD3A99;
ALTER TABLE kurssi DROP CONSTRAINT PK__KURSSI__11565BA68226CC23;
GO
-- lisätään uudet primary key constraintit
ALTER TABLE aine ADD CONSTRAINT PK_aine_uusi PRIMARY KEY (aineID);
ALTER TABLE opettaja ADD CONSTRAINT PK_opettaja_uusi PRIMARY KEY(opettajaID);
ALTER TABLE oppilas ADD CONSTRAINT PK_oppilas_uusi PRIMARY KEY(oppilasID);

-- luodaan foreign key constraint jota voi sitten käyttää primary keyn luontiin kurssi taulussa
ALTER TABLE kurssi ADD CONSTRAINT FK_KURSSI_aineID FOREIGN KEY (aineID) REFERENCES aine (aineID);
ALTER TABLE kurssi ADD CONSTRAINT PK_KURSSI_uusi PRIMARY KEY (aineID, kurssikerta);
-- luodaan vielä suoritus tauluun uudet foreign ja primary key:t
ALTER TABLE suoritus ADD CONSTRAINT FK_SUORITUS_aineID_kurssikerta FOREIGN KEY (aineID, kurssikerta) REFERENCES kurssi(aineID, kurssikerta);
ALTER TABLE suoritus ADD CONSTRAINT PK_suoritus_uusi PRIMARY KEY (oppilasID, aineID, kurssikerta);

rollback;
-- commit;

-- tarkistuksia varten
exec sp_help kurssi;
exec sp_help suoritus;
exec sp_help aine;
exec sp_help opettaja;
exec sp_help oppilas;
```