# Stored proc

Käytetään Takkulan tietokantaa tässä harjoituksessa.

* Tee proseduuri, joka saa parametrina ainenumeron, kurssikerran sekä oppilasnumeron. Jos kaikki parametrit löytyvät tietokannasta (siis nämähän ovat avaimia!), lisää opiskelija kurssille suoritustauluun niin, että arvosana ja myöntäjä ovat NULL-arvossa ja päivämäärä on ilmoittautumishetki (pelkkä päiväys, ei kellonaikaa).

```sql
GO
CREATE PROC	ilmoittautuminen
	@ainenumero char(4),
	@kurssikerta smallint,
	@oppilasnumero char(4)
AS
BEGIN
	IF EXISTS (select 1 from aine WHERE ainenro = @ainenumero)
	IF EXISTS (select 1 from kurssi WHERE kurssikerta = @kurssikerta and ainenro = @ainenumero)
	IF EXISTS (select 1 from oppilas WHERE oppilasnro = @oppilasnumero)
	BEGIN
		INSERT INTO Suoritus(oppilasnro, ainenro, kurssikerta,pvm,arvosana, myontaja)
		VALUES(@oppilasnumero, @ainenumero, @kurssikerta, CAST(getdate() as DATE), null, null);
	END
END
```
* Testaa toiminta.

```sql
-- tarkistetaan suoritus taulun sisältö ja järjestetään vielä pvm mukaan niin näkyy heti muutos
select * from suoritus order by pvm desc;
-- valittu satunnaisesti pari arvoa tauluista joilla testata
exec ilmoittautuminen a450, 1, o210;
-- syötön jälkeen luetaan uudestaan suoritus taulun sisältö
select * from suoritus order by pvm desc;
-- kasvanut yhdellä ja päälimmäisenä näkyy äsken syötetty data
-- jos syöttää väärää dataa tulee kyllä "Commands completed succesfully"
-- mutta suoritus tauluun ei ilmesty mitään
```
* Korjaa suoritustaulua niin, että lisäät uuden sarakkeen IlmoittaumisPvm (ALTER TABLE) ja päivitä tähän riveille kurssin alkupäivämäärä.

```sql
ALTER TABLE Suoritus
	ADD IlmoittautumisPvm	date;
-- ei pystynyt default arvoksi asettamaan cast kautta kurssi alkupvm
-- enkä halunnut vielä luoda triggeriä joka sen aina asettaisi
--  joten päivitetään olemassa oleviin tietueisiin niiden alkupvm
UPDATE S
SET S.IlmoittautumisPvm = K.alkupvm
FROM Suoritus S
JOIN Kurssi K ON S.kurssikerta = K.kurssikerta
AND S.ainenro = K.ainenro;

-- tarkistetaan vielä, että data on päivittynyt
Select * from suoritus;
```
* Muuta proseduuria niin, että pvm asetetaan NULL-arvoon ja Ilmoittautumispäiväksi tulee nykyhetki mutta niin, että ilmoittautumisen voi tehdä vain kaksi viikkoa ennen kurssin alkupäivää ja kaksi viikkoa alkamisen jälkeen. Joudut varmaan tekemään lisää aihneistoa testaamista varten.

```sql
-- uudempia kursseja testattavaksi
INSERT INTO kurssi (ainenro, kurssikerta, alkupvm,loppupvm, opettajanro, osallistujalkm)
VALUES	('a290', 3, cast(getdate() as DATE), null, null, 1),
		('a450', 3, cast(getdate() as DATE), null, null, 5),
        ('a290', 4, '2025-05-10', null, null, 1);
-----------
GO
ALTER PROC	ilmoittautuminen
	@ainenumero char(4),
	@kurssikerta smallint,
	@oppilasnumero char(4)
AS
BEGIN
-- en tiedä onko tämä tyhmä tapa muotoilla tämä, mutta toimii
	IF EXISTS (select 1 from aine WHERE ainenro = @ainenumero)
	IF EXISTS (select 1 from kurssi WHERE kurssikerta = @kurssikerta and ainenro = @ainenumero)
	IF EXISTS (select 1 from oppilas WHERE oppilasnro = @oppilasnumero)
	IF EXISTS (select 1 from kurssi where kurssikerta = @kurssikerta
	and ainenro = @ainenumero
	and alkupvm BETWEEN DATEADD(DAY, -14, CAST(getdate() as DATE))
		and DATEADD(DAY, 14, CAST(getdate() as DATE)))
	BEGIN
		INSERT INTO Suoritus(oppilasnro, ainenro, kurssikerta,pvm,arvosana, myontaja, ilmoittautumispvm)
		VALUES(@oppilasnumero, @ainenumero, @kurssikerta, null, null, null, CAST(getdate() as DATE));
	END
END

-- testataan syöttämällä aikaisempia testidatoja vastaavia suorituksia.
-- tämä toimii
exec ilmoittautuminen a290, 3, o210;
select * from suoritus where ainenro = 'a290' and kurssikerta = 3;

-- tämä ei, koska alkupvm on yli 2 viikon päästä
exec ilmoittautuminen a290, 4, o210;
select * from suoritus where ainenro = 'a290' and kurssikerta = 4;
```

