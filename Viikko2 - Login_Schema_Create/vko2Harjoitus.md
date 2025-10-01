##Tehtävä 01:

Luo uusi tietokanta, nimellä ei ole merkitystä ja voit käyttää oletusarvoja luonnissa.

Tehtävänä on tehdä CREATE TABLE-lauseet niin, että osa INSERT-lauseista toimii ja osa ei toimi (ei saa toimia!). Joudut aineiston perusteella päättelemään taulut, niiden sarakkeet, avaimet, viiteavaimet ja rajoitteet. INSERT-lauseita ei saa muuttaa, vaikka niissä voi olla virheitä.

Seuraavana aineisto, huomaa kommentit
– PITÄÄ TOIMIA ja
– EI SAA TOIMIA

```sql
-- PITÄÄ TOIMIA:
INSERT INTO Luokitus VALUES(1000, 'Jarrut');
INSERT INTO Luokitus VALUES(1001, 'Valot');
INSERT INTO Luokitus VALUES(2008, 'Moottori');

INSERT INTO Valmistaja(Valmistaja_id, Nimi, WWWOsoite) VALUES (432, 'BreakParts Ltd', 'www.brakes.uk.co');
INSERT INTO Valmistaja VALUES (311, 'Jaskan osa oy', 'www.jaskanosa.fi');
INSERT INTO Valmistaja(Valmistaja_id, Nimi, WWWOsoite) VALUES (132, 'Saab', 'www.legacyparts.com');
INSERT INTO Valmistaja VALUES (1201, 'VW', 'google.fi');

INSERT INTO Varaosa VALUES(1,  'H2 polttimo', 7.99, null, 'A23', '2022-08-10', 82, 1001, 1201);
INSERT INTO Varaosa VALUES(2,  'Jarrulevy', 44.99, 'Saab 9000', 'B13', null, 3, 1000, 311);
INSERT INTO Varaosa VALUES(30, 'Jarrupala', 100, 'Skoda Octavia', 'B13', '2024-01-10', 8, 1000, 432);
INSERT INTO Varaosa VALUES(10, 'Suodatin', 17.49, 'Saab 96', 'Z2', '2023-03-21', 0, 2008, 132);
INSERT INTO Varaosa VALUES(5,  'Venttiili', 15, null, 'M15', '2024-02-02', 10, 2008, 311);

select * from Varaosa;
select * from Luokitus;
select * from Valmistaja;


-- EI SAA TOIMIA:

INSERT INTO Luokitus VALUES(1010, 'Ilmastointilaitteen korjaussarjat');
INSERT INTO Luokitus VALUES(1021, '4H polttimo');
INSERT INTO Luokitus VALUES(2038, ' Pakosarja');

INSERT INTO Valmistaja(Valmistaja_id, Nimi) VALUES (1301, 'Bosch');
INSERT INTO Valmistaja VALUES (401, 'Kallen Kalliit Kustoimointituotteet', 'CustomParts.fi');

INSERT INTO Varaosa VALUES(11, 'H7 polttimo', 7.99, null, 'C123', getdate(), 1, 1001, 1201);
INSERT INTO Varaosa VALUES(2,  'Jarrulevy Super ', 44.99, 'Saab 9000', 'B13', null, 3, 1000, 311);
INSERT INTO Varaosa VALUES(33,  null, 100, 'Volvo V90', 'V13', '2024-01-10', 1, 1001, 432);
INSERT INTO Varaosa VALUES(12, 'Tunkki', 77.49, null, 'Z2', '2023-03-21', 0, 2009, 132);
INSERT INTO Varaosa VALUES(15, 'Tankki', 0, null, 'X15', '2024-02-02', 4, 2008, 312);

delete from luokitus where Luokitus = 'Jarrut';
update valmistaja set Valmistaja_id = 343 where Valmistaja_id = 311;
```

### Vastaus:

```sql
CREATE database vko2Harjoitus;

use vko2Harjoitus;

create table Luokitus (
	LuokitusId	INT PRIMARY KEY,
	Luokitus	NVARCHAR(20)	CHECK(Luokitus NOT LIKE '% %')
);

CREATE TABLE Valmistaja (
	Valmistaja_id	INT	PRIMARY KEY,
	Nimi	nvarchar(20),
	WWWOsoite	nvarchar(20)	NOT NULL
);

CREATE TABLE Varaosa (
	varaosaID INT PRIMARY KEY,
	nimi nvarchar(20)	NOT NULL,
	hinta decimal(10,2) CHECK(hinta > 0),
	merkkimalli nvarchar(20),
	varaosanimi nvarchar(10),
	paivamaara date CHECK(paivamaara < CAST(getdate() as DATE)),
	maara INT,
	luokitusId INT FOREIGN KEY REFERENCES Luokitus(LuokitusId),
	Valmistaja_ID INT FOREIGN KEY REFERENCES Valmistaja(Valmistaja_ID)
);
```

## Tehtävä 02:

Tee TSQL skripti, joka luo uuden Login-tunnukset tietokantapalvelimelle seuraavasti (SQL Server tunnus!):

    loginin nimi: JaskaJ
    salasana P@ssw0rd!
    salasana ei vanhene
    oletustietokanta edellisen harjoituksen tietokanta
    Server Role: sysadmin

Ja vielä toinen

    nimi: AkuA
    salasana: A313
    ei muita asetuksia

Seuraavana tee tietokantaan (tehtävän 1 tietokanta) kaksi käyttäjää näille login-tunnuksille:

    AkuA login käyttää tietokantaa käyttäjänä Aku sekä Akun oletusschema on HR, tarvittaessa luo ensin HR schema jos komento ei mene muuten läpi
    JaskaJ olkoot JaskaJ nimisenä käyttäjänä tietokannassa

Kirjaudu molemmilla tunnuksilla tietokantaan ja testaa toiminta.

### Vastaus:
```sql
CREATE LOGIN JaskaJ
WITH PASSWORD = 'P@ssw0rd!',
DEFAULT_DATABASE = vko2Harjoitus,
CHECK_EXPIRATION = OFF,
CHECK_POLICY = OFF;

ALTER SERVER ROLE sysadmin ADD MEMBER JaskaJ;

CREATE LOGIN AkuA
WITH PASSWORD = 'A313';

use vko2Harjoitus;

CREATE Schema HR;

CREATE USER Aku FOR Login AkuA
	WITH DEFAULT_SCHEMA = HR;

CREATE USER JaskaJ FOR Login JaskaJ;    
```

## Tehtävä 03:

Schema ja oikeudet

Jos et edellisessä tehtävässä tehnyt jo HR-nimistä schemaa tietokantaan, tee se nyt. Lisää HR-schemaan uusi taulu Henkilö. Henkilöllä on sarakkeina

    HenkilöID (numerointi sekvenssillä)
    etunimi ja sukunimi
    työsuhteen aloitus ja lopetuspäivät
    toimipaikan nimi (teksti riittää)

Lisää tähän tauluun muutama rivi aineistoa. Kirjaudu JaskJ ja AkuA-logineilla palvelimelle ja tutki miten juuri tekemäsi taulun käyttö onnistuu. Tarvittaessa anna JaskaJ:lle ja Aku:lle lisää oikeuksia (select ja insert, ei delete!).

Vaihda JaskaJ-käyttäjän oletusschemaksi HR ja kokeile uudelleen kirjautumisen jälkeen miten tauluviittauksen onnistuu.

### Vastaus:
```sql
use vko2Harjoitus;

CREATE TABLE HR.Henkilö (
	HenkilöID INT PRIMARY KEY IDENTITY,
	etunimi nvarchar(20),
	sukunimi nvarchar(20),
	aloituspvm date NOT NULL,
	lopetuspvm date,
	toimipaikka nvarchar(20)
);

INSERT INTO HR.Henkilö VALUES('jaska', 'jokunen', '2024-01-01', null, 'espoo');
INSERT INTO HR.Henkilö VALUES('aku', 'ankka', '1920-04-01', '2025-04-05', 'ankkalinna');
INSERT INTO HR.Henkilö VALUES('harald', 'hirmuinen', '2022-01-14', null, 'oslo');

GRANT SELECT, INSERT ON SCHEMA::HR TO Aku;
```