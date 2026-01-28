Suomi.fi-viestien lähetykseen liittyy kolme paikallistajärjestelmäasetusta.

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/2b147b70-64ab-43a0-9cd8-3571a8b2a187" />

1. SuomiFiMessaging
   * Arvo 0: Suomifi-viestienvalinta ei näy asiakkaiden viestiasetuksissa.
   * Arvo 1: Suomifi-viestivalinta näkyy asiakkaiden viestiasetuksissa.
2. SuomiFiAltSender
   * Voidaan määritellä vaihtoehtoisia lähettäjätietoja, normaalisti käyttää asiakkaan kotikirjastontietoja. Esimerkki Vaskin testiltä:
![esimerkki](https://private-user-images.githubusercontent.com/99008412/519176256-b3db396c-463e-458c-9cb6-f6c6fdd12148.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3Njk1OTkxMDksIm5iZiI6MTc2OTU5ODgwOSwicGF0aCI6Ii85OTAwODQxMi81MTkxNzYyNTYtYjNkYjM5NmMtNDYzZS00NThjLTljYjYtZjZjNmZkZDEyMTQ4LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNjAxMjglMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjYwMTI4VDExMTMyOVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWMwMmI3NDhjOTlkNWRiNjlmN2QxYmMwMWE4MmE5ZDFmMmUyYzU1NmFlYmEyN2EyZDg4OWI3Y2Y4YjVkMzNhNDUmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.ICV_uMwfPIi4eMq5t0eL9P1n91vvkUfPkNSMgR1IPvE)
   * Mahdollista on täyttää neljä riviä tekstiä, eli koko osoitetiedot jos on tarpeen.
```yaml
fi-FI:
  BRANCH:
    - Erikoiskirjasto
en:
  - Library
sv-SE:
  - Biblioteken
default:
  - Kirjasto
  - Katu 1
  - 0000 Kaupunki
  - Puh. 0501111111
```

3. SuomiFiCostPool
   * Laskulle voidaan erotella rivit kirjastopistekohtaisesti. Mahdollista käyttää koko kirjastopistettä tai osaa siitä. Esim. TU ottaa kaikki pisteet jotka alkavat kirjaimilla TU. 
   * **Pitää olla isoja kirjaimia tai numeroita, ja merkkejä tulee olla 1-15 kappaletta.**
```yaml
KOHAPK: KOHA1234
TU: TU23456
```
