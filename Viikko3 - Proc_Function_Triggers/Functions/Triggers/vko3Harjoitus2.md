# Function

* Tee skalaarifunktio, joka saa Oppilasnumeron parametrina ja palauttaa arvonaan opiskelijan suoritusten keskiarvon yhden desimaalin tarkkuudella.
```sql
GO
CREATE FUNCTION SuoritusKeskiarvo(@oppilasnro char(4))
RETURNS decimal(2,1)
AS BEGIN
	DECLARE @keskiarvo decimal(2,1);

	-- pitää hakea keskiarvo castin kautta, että ei palauta vain int arvona ja muokkaa myöhemmin decimal muotoon
	-- tällä saadaan myös muita desimaaleja kuin 0 näkyviin.........
    -- desimaali arvot revitty hatusta, että ei nyt yhden desimaaliarvon mukaan lasketa tässä vaiheessa
	select @keskiarvo = avg(CAST(arvosana AS DECIMAL(10,4)))
		FROM suoritus
		WHERE oppilasnro = @oppilasnro

	RETURN @keskiarvo;
END

-- testi
SELECT dbo.SuoritusKeskiarvo('o473');
SELECT dbo.SuoritusKeskiarvo('o210');
```

* Kirjoita SQL-lause, jossa tulostat kaikkien opiskelijoiden nimet ja keskiarvosanan.

```sql
select etunimi + ' ' + sukunimi AS Oppilas, dbo.SuoritusKeskiarvo(oppilasnro) AS Keskiarvo from OPPILAS;
```

* Tee funktio, joka palauttaa oppilasnumeron perusteella tekstinä tiedon etenemistahdosta. ENsimmäisen suoritetun kurssin jälkeen jos keskimäärin vuodessa on tullut pisteitä alle 20, funktio palauttaa tekstin ‘Valmistuminen vaarassa ohjeajassa’, pisteitä 20-30 ==> palauttaa ‘Normaali’ ja 31 tai enemmän niin paluuarvo on ‘Etenee nopeasti’.

```sql
GO
CREATE FUNCTION Etenemistahti(@oppilasnro CHAR(4))
RETURNS NVARCHAR(50)
AS
BEGIN
    DECLARE @pisteet INT;
    DECLARE @paluuarvo NVARCHAR(50);
	DECLARE @ensimmainenkurssi DATE;

	SELECT @ensimmainenkurssi = min(pvm)
	FROM suoritus
	WHERE oppilasnro = @oppilasnro;

    SELECT @pisteet = sum(a.suorituspisteet)
    FROM aine a
	JOIN suoritus s ON a.ainenro = s.ainenro
    WHERE s.oppilasnro = @oppilasnro AND s.pvm BETWEEN @ensimmainenkurssi AND DATEADD(year, 1, @ensimmainenkurssi);

    IF @pisteet < 20
        SET @paluuarvo = 'Valmistuminen vaarassa ohjeajassa';
    ELSE IF @pisteet >= 20 AND @pisteet <= 30
        SET @paluuarvo = 'Normaali';
    ELSE IF @pisteet > 30
        SET @paluuarvo = 'Etenee nopeasti';
	ELSE
		SET @paluuarvo = 'Ei arvoja';

    RETURN @paluuarvo;
END;
```

* tee lause, jolla testaa toimintaa ja lisää tarvittaessa aineisto takkulan tietokantantaan tarvittaviin tauluihin jotta voit testata kaikki paluuarvot.

```sql
-- ensin testidataa, luon vain rajojen jokaiselle puolelle arvoja joita voi sitten testata
INSERT INTO AINE 
(ainenro, nimi, vastuuopettaja, suorituspisteet) VALUES 
('a999', 'Tietokanta Testaus', 'h430', 100),
('a888', 'Testuksen jatkokurssi', 'h430', 25),
('a777', 'Testauksen perusteet', 'h430', 15);

INSERT INTO KURSSI 
(ainenro, kurssikerta, alkupvm,loppupvm, opettajanro, osallistujalkm) VALUES 
('a999', 1, '1900-01-01', '2020-02-25', 'h430', 2),
('a888', 1, '1900-01-01', '2020-05-30', 'h430', 6),
('a777', 1, '1900-01-01', '2020-09-15', 'h430', 3);

INSERT INTO SUORITUS
(oppilasnro, ainenro, kurssikerta, pvm, arvosana, myontaja) VALUES 
('o148', 'a999', 1, '1900-01-01', 3, 'h290'),
('o210', 'a888', 1, '1900-01-01', 3, 'h303'),
('o298', 'a777', 1, '1900-01-01', 1, 'h290');

-- itse testit
select dbo.Etenemistahti('o148');
select dbo.Etenemistahti('o210');
select dbo.Etenemistahti('o298');
```

* Tee Table-tyyppinen funktio, joka palauttaa opettajanumeron perusteella taulun, jossa on opettajan nimi muodossa Sukunimi, E. yhdessä kentässä (sukunimi pilkku ja etunimen ensimmäinen kirjain), kurssin nimi ja kurssin suorittaneiden oppilaiden lukumäärä

```sql
GO
CREATE FUNCTION OpettajaKurssi(@opettajanro char(4))
RETURNS @t TABLE
	(Avain INT PRIMARY KEY IDENTITY,
	Opettaja NVARCHAR(50),
	Kurssi NVARCHAR(50),
	Suorituksia INT)
AS
BEGIN
-- en ollut varma haettiinko tässä nyt vastuuopettajan mukaan vai kurssin opettajan
-- joten menin vastuuopettajalla
	INSERT	INTO @t (Opettaja, Kurssi, Suorituksia)
	SELECT o.sukunimi + ', ' + left(o.etunimi, 1) AS Opettaja,
	a.nimi AS Kurssi,
	count(s.arvosana) AS Suorituksia
	FROM opettaja o
	JOIN aine a ON a.vastuuopettaja = o.opettajanro
	LEFT JOIN suoritus s ON s.ainenro = a.ainenro
	WHERE o.opettajanro = @opettajanro
	GROUP BY o.sukunimi, o.etunimi, a.nimi;

	RETURN;
END;
```

* Testaa SQL-lauseella

```sql
-- testit
select * from OpettajaKurssi('h784');
select * from OpettajaKurssi('h430');
```

* Voitko vastaavan toiminnon tehdä jotenkin näkymän avulla?

```sql
-- vastaavan voisi tehdä view toiminnolla melkein identtisellä syntaksilla
-- view:n tapauksessa haettava opettaja syötettäisiin vaan where parametrin muodossa
-- niin kuin normaalien taulujen kanssa
```