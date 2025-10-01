Tee lyhyt esimerkki, jolla osoitat missä TRYCAST on parempi kuin CAST ja mistä syystä. Miten yhdistäisit nämä ISNULL tai COALESCE-komentoihin. Mitä eroa on ISNULL ja COALESCE:llä (ainakin kaksi eroa)

```sql
-- pahasti kärjistetty esimerkki kirjoitusvirheen vaikutuksesta
-- CAST löisi errorin tässä tilanteessaja jättäisi syötön tekemättä
-- jos kyseessä olisi vaikka taulu, johon syötetään tietoa jäisi kaikki tieto syöttämättä
-- TRY_CAST laittaisi päivämäärän kohdalle null arvon, joten ainut tieto joka katoaisi olisi päivämäärä

-- Toimii molemmilla
select TRY_CAST('12-30-2002' AS DATETIME) AS Tulos;
-- Tulee NULL arvoksi
select TRY_CAST('12-32-2002' AS DATETIME) AS Tulos;
-- Error out-of-range-value
select CAST('12-32-2002' AS DATETIME) AS Tulos;

-- ISNULL tai COALESCE avulla voitaisiin aina TRY_CAST syötön yhteydessä antaa joko sopiva arvo eli juuri tämä hetki
-- tai muu placeholder, esimerkkinä ISNULL avulla vaihdetaan NULL arvon tullessa arvoksi tämä hetki
select ISNULL(TRY_CAST('12-32-2002' AS DATETIME), getdate()) AS Tulos;

-- https://learn.microsoft.com/en-us/sql/t-sql/language-elements/coalesce-transact-sql?view=sql-server-ver16

-- ISNULL JA COALESCE eroja
-- ISNULL arvioi vain kahta parametriä, onko NULL ja mihin muutetaan, COALESCE useampaa
-- tietotyyppi valinta on erilainen niiden välillä, ISNULL valitsee tietotyypin ensimmäisen parametrin mukaan
-- COALESCE valitsee sen tietotyypin arvojärjestyksen mukaan esim. varchar ennen INT:iä
```

JSON-muotoista dataa voi tallentaa merkkijonona SQL Server-tietokantaan. Tehtävänäsi on kirjoittaa lyhyt kysely esimerkkitauluun siten, että se palauttaa seuraavan datan:

```sql
-- Esimerkki data CREATE TABLE AsiakasData (
    id INT PRIMARY KEY,
    tiedot NVARCHAR(MAX)
);

INSERT INTO AsiakasData VALUES 
(1, N'{ "nimi": "Matti Teppo", "kaupunki": "Helsinki", "tilaushistoria": [{ "tuote": "Kirja", "maara": 5 }] }'),
(3, N'{ "nimi": "Jaakko Parantainen", "kaupunki": "Vantaa", "tilaushistoria": [{ "tuote": "Kirja", "maara": 22 }] }'),
(2, N'{ "nimi": "Liisa Virtanen", "kaupunki": "Turku", "tilaushistoria": [{ "tuote": "ATK-laite", "maara": 1 }] }');

SELECT	id,
		JSON_VALUE(tiedot, '$.nimi') AS Nimi,
		JSON_VALUE(tiedot, '$.kaupunki') AS Kaupunki
FROM AsiakasData;
```