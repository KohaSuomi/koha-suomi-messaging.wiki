# Suomi.fi-käyttöönotto

1. Ilmoittakaa, että haluatte aloittaa viestien lähetys REST-rajapinnan kautta: viestit-kayttoonotot@dvv.fi
   *  Ohjeita: https://kehittajille.suomi.fi/palvelut/viestit/kayttoonotto
2. Varmistakaa, että teillä on paperipostisopimus Postin kanssa, se tarvitaan mahdollisten kirjeiden lähetykseen suomi.fi:n kautta.
   * https://kehittajille.suomi.fi/palvelut/viestit/kayttoonotto/tulostus-kuoritus-ja-jakelupalvelun-kayttoonotto
3. Tunnukset palvelimelle
   * REST-rajapintaa varten käyttäjätunnus, salasana ja palvelutunnus (serviceid), saadaan DVV:ltä
   * Paperipostia varten tunnus ja salasana, saadaan Postilta.
4. Asetukset REST-lähetykseen

```xml
<ksmessaging>
  <suomifi>
    <branches>
      <default>
         <ipostpdf>
          <customerid>123456</customerid> <!-- six digit customerid required by suomifi for print letters, although not actually used atm -->
          <customerpass>1234</customerpass>
          <ovtid>000000000000</ovtid> <!-- 12 digit OVT-id for organization -->
          <printprovider>posti</printprovider> <!-- suomi.fi supports Edita and OpusCapita, but because of legal stuff not in use atm, noSendOC will prevent the letters from being delivered on paper -->
          <senderid>koha_sftp</senderid>
          <fileprefix>koha</fileprefix> <!-- senderid is used if this is not set -->
         </ipostpdf>
         <stagingdir>/var/spool/koha/pate-staging/</stagingdir>
         <contact>foobaa@kohala.fi</contact> <!-- e-mail address to contact in case of errors -->
         <cachekey>token-name</cachekey>
         <rest>
          <baseUrl>https://api.messages.suomi.fi</baseUrl>
          <serviceid>foo_baa</serviceid> <!-- palvelutunnus -->
          <username>koha_foo</username> <!-- käyttäjätunnus -->
          <password>pass</password> <!-- salasana -->
         </rest>
       </default>
    </branches>
  </suomifi>
</ksmessaging>
``` 
5. Koha tarvitsee uuden suomifi-viestiasetuksen.
   * Kehittäjä ajaa skriptin, https://github.com/KohaSuomi/koha-suomi-messaging/blob/master/Pate/misc/set_suomifi_messaging.pl
6. Määrittele viestipohjiin suomifi-viesteille pohjat.
7. Viestiasetuksiin ilmestyy uusi valinta, suomifi

![Screenshot 2025-04-07 at 08-51-27 Patron details for Paul Atreides (123456789) › Patrons › Koha](https://github.com/user-attachments/assets/082473e1-e25c-48d0-a168-004c7dbde844)
  * Asiakasviesteissä olevan valinnan saa näkyviin tai pois näkyvistä SuomiFiMessaging-järjestelmäasetuksella, löytyy paikallisista asetuksista.

8. Palautuskehotuksiin suomifi-vaihtoehtoa ei tarvitse valita, kaikki tulosteet saadaan lähtemään automaattisesti Suomi.fi-palveluun. Näin tapahtuu myös noutoilmoituksille joista muodostuu tuloste, jos muuta tapaa ei ole.
9. Kehittäjä ajastaa cronit:
```
  30 09 * * *        $TRIGGER cronjobs/pate.pl --suomifi
  45 09 * * *        $TRIGGER cronjobs/pate.pl --suomifi
  */15 10-19 * * *   $TRIGGER cronjobs/pate.pl --suomifi
  00 20 * * *        $TRIGGER cronjobs/pate.pl --suomifi
  52 20 * * *        $TRIGGER cronjobs/pate.pl --letters-as-suomifi-rest #Tämä lähettää print-tyyppiset kirjeet Suomi.fi:n kautta
```