## Tehtävä 2:

Kahden eri transaktion (esim. kahden eri käyttäjän tai ikkunan) kilpailutilanne samasta datarivistä tietokannassa.

* Tee seuraavanlainen tehtävä SQL Server:in Management Studiossa.
* Tee Pankki niminen tietokanta.
* Luo sinne tietokanta taulu, jonka nimi on tilit:
```sql
create table tilit
(tiliNro int primary key,
      summa money
    );
```
Lisää sen jälkeen tilit tauluun muutama tili tieto tilinumerolle 1001001 ja 1001002: 

```sql
insert into tilit (tiliNro, summa) VALUES (1001001,700); insert into tilit (tiliNro, summa) VALUES (1001002,500.5);
```
* Varmistu, että rivien lisäämenen tauluun onnistui: `select * from tilit;` – Tuloksena pitäisi tulla vastaus: tiliNro summa 1001001 700,00 1001002 500,50

* Seuraavaksi tehtävä jatkuu siten, että käynnistä uusi Query Window tai mieluummin toinen SSMS-sovellus ja kirjaudu sisään, Tehdään kaksi rinnakkaista istuntoa. Olkoot Ikkuna 1 se, missä teit edelliset komennot ja Ikkuna 2 uusi SSMS instanssi.

* Ikkunassa 1 on jo todettu, että taulun tilit kaksi datariviä näkyvät niin kuin pitääkin.

* Nyt siirrytään Ikkunaan 2.
* Ja siellä aloitetaan transaktio Transact SQL:n eli T-SQL:n komennolla begin transaction. Tällainen transaktio lopetetaan joko komennolla commit tai rollback, jos halutaan peruuttaa transaktio. 
* Aja Ikkuna 2:ssa seuraavat lauseet. Kyseessä on tilisiirto tai maksu pankin järjestelmissä. Nyt käytämme sitä mahdollisimman selkeänä esimerkkinä aloitetusta transaktiosta, ja mitä vaikutuksia sillä on.

```sql
begin transaction
update tilit set summa = summa - 20 where tiliNro=1001001;
update tilit set summa = summa + 20 where tiliNro=1001002;

select * from tilit;

-- Siirry takaisin Ikkuna 1:een

select * from tilit;

-- Kerro omin sanoin tämän tehtävän vastauksessasi Moodleen, mitä tässä kohtaa tapahtuu. Miksi Ikkuna 1:een ei tule tulosta, mutta Ikkuna 2:een tulee?
-- Siirry nyt seuraavaksi takaisin Ikkuna 2:een ja aja siellä commit lause, lopettaaksesi kesken eräisen transaktion siellä

commit;
```
* Kerro lopuksi vastauksessasi Moodleen, miksi nyt Ikkuna 1 saa tuloksen pitkän odottelun jälkeen.

* Mitä merkitystä tällä on tietokanta palvelimen ylläpidon kannalta? Mitkä ovat seuraukset, jos jossa sovelluksessa on tämän kaltaisesti virheellisesti toimivat transaktio? Miksi tällaisen tilisiirron tai maksu tekemiseen on käytettävä transaktioita, kuten Ikkuna 2:ssa on tehty. Mitkä olisivat seuraukset, jollei käytettäisi?


## Vastaukset:

Yksinkertaisuudessaan ikkuna 1:ssä on vielä tässä vaiheessa tietokannan "normaali" tilanne päällä, jossa ikkuna 2:ssa aloitettu transaktio ei ole vielä mennyt läpi. Ikkuna 1 ei voi mitenkään tietää muutoksista, joita ikkuna 2:ssa on suoritettu ennen kuin ne ajetaan `commit;` komennolla läpi. Ikkuna 1:stä voisi tietenkin laittaa luettavaksi "ajamatonta" (esim. `WITH NOLOCK`) tietoa myös, mutta onko se esimerkiksi tälläisen datan kanssa järkevää on toinen kysymys.

Lopulta kun `commit;` lause on ajettu on ikkuna 1:n mahdollista nähdä päivitetty data. Ennen tätä mitään muutosta ei siis ollut tapahtunutkaan.

Se miksi tälläista transaktiota pitää käyttää tälläiseessä tilanteessa johtuu siitä, että jos molemmat päivitykset ajettaisiin transaktion ulkopuolella pystyisi toinen tietokantaa käyttävä instanssi ajamaan niiden välissä vaikka päivityksen, joka refereroisi tili2:n rahamäärää. Transaktiolla estetään tietokannan ajon järjestyksen aiheuttamat ongelmat, transaktio ajetaan kokonaan tai ei ollenkaan kerralla, joten väliin ei voi ilmestyä toisten käyttäjäinstanssien komentoja.