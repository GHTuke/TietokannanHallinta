## Tehtävä 3:

Vielä pysytään Takkulassa. Tee Export-toiminto SUoritus-taululle ja koeta siirtää data Excel-tiedostoon tai vaihtoehtoisesti CSV-tiedostoon. Talleta SSIS-paketti levylle tai tietokantaan ja ajasta toiminto suorittumaan joka ilta klo 20.00. Jatka harjoitusta tekemällä sama BCP-sovelluksen avulla. Kokeile vielä ajastaa BCP-komento SQL Server Agent:lla tai Windows Task Schedulerilla.

Kumpi oli lopulta helpompi tapa ja mieti milloin BCP voisi olla parempi tai huonompi vaihtoehto.

## Vastaus:

```cmd
bcp Takkula.dbo.Suoritus out "*path*\TakkulaSuoritus.csv" -c -t "," -S *servername* -T
```

Ensimmäistä kertaa tehdessä sanoisin, että SQL Serverin export-toiminto oli helpompi toteuttaa ja sen asettaminen valmiina pakettina ajastukseen toimi myös helposti. Hieman cmd promptia käyttäneenä sanoisin, että bcp komennon vahvuus on kuitenkin sen nopeus, kun on yhden tehnyt voi niitä puskea nopeasti lisääkin ja yhteen scriptiin voi luoda nopeasti lisää komentoja.

Myös komentojen muokkaus tarvittaessa onnistuu helposti muokkaalla olemassa olevaa komentoa ilman, että tarvitsee luoda kokonaan uusia SSIS-paketteja.