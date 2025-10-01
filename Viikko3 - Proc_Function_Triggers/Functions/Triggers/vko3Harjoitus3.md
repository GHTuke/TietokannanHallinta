# Trigger

* Lisää Takkulan tietokantaan uusi taulu nimeltä SuoritusHistoria, päättele tarvittavat sarakkeet tietotyyppeineen tehtävän perusteella.

```sql
CREATE TABLE SuoritusHistoria(
	SH_avain INT PRIMARY KEY IDENTITY,
	päivittäjä NVARCHAR(50),
	arvosanaVanha INT,
	arvosanaUusi INT,
	viimeksiPäivitetty DATE
)
```

* Lisää Suoritus-tauluun triggeri, joka kirjoittaa suoritushistoria-tauluun tiedon, kuka on muuttanut arvosanaa, milloin, mistä ja mihin arvosanaan. Arvosanat ovat kriittinen tieto ja näin voidaan seurata kuka käy ja milloin päivittämässä arvosanoja.

```sql
GO
CREATE TRIGGER tr_suorituslog
ON suoritus
	AFTER UPDATE
AS
BEGIN
	INSERT INTO suoritushistoria(päivittäjä, arvosanavanha, arvosanauusi, viimeksipäivitetty)
	SELECT SYSTEM_USER, d.arvosana, i.arvosana, getdate()
	FROM	deleted d
	JOIN inserted i ON d.oppilasnro = i.oppilasnro
	AND d.ainenro = i.ainenro
	AND d.kurssikerta = i.kurssikerta
    -- ainoastaan jos arvosana nousee tai laskee niin kirjataan lokiin
	WHERE d.arvosana <> i.arvosana;
END;

-- testi
-- satunnaiset arvot valittu suoritustaulusta mitä lähteä päivittämään
update suoritus
set arvosana = 4 where oppilasnro = 'o148' and ainenro = 'a730' and kurssikerta = 1;

select * from suoritushistoria;
```

* Testaamista varten joudut varmaan kirjautumaan tietokantaan eri tunnuksilla.
miten voit estää SuoritusHistoria-taulun päivittämisen, esimerkiksi poiston? Käyttöoikeuksilla osittain, mutta kokeile osaatko tehdä poiston estävän triggerin.

```sql
-- pienen väärinymmärryksen takia ensimmäisellä viikolla tein delete triggerin jonka sitten poistin

CREATE TRIGGER tr_denyDeleteSuoritus
ON suoritushistoria
-- tarvittaessa lisää tähän myös UPDATE
INSTEAD OF DELETE
AS
BEGIN
ROLLBACK;
END;

-- testi
DELETE FROM suoritushistoria WHERE SH_avain = 1;
-- ei mene läpi, "transaction ended in the trigger"
```
