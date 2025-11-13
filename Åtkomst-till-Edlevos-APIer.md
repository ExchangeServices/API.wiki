Nedan beskrivs anrop mot Edlevos egna APIer, för Edlevos SS12000-gränssnitt gå [längst ned på denna sida](https://github.com/ExchangeServices/API/wiki/%C3%85tkomst-till-Edlevos-APIer#edlevos-ss12000-apier).

# OBS! Förändring avseende policys för SSL/TLS-certifikat

Klientcertifikat används idag för autentisering och ömsesidig kryptering (mTLS) i kommunikationen med Edlevos APIer över internet. TLS-certifikat är den vanligaste typen av certifikat som har använts för detta. Certifikatleverantörer av TLS-certifikat har utifrån Google Chrome’s Root Program och riktlinjer från CA/Browser Forum **redan slutat inkludera stöd** för klientautentisering (Client Authentication (1.3.6.1.5.5.7.3.2)) i TLS-certifikat, men fram till maj 2026 går det i regel att få sitt cert utfärdat inklusive Client Authentication, om man kontaktar sin CA och ber om detta vid förnyelse av certifikatet. Information om denna förändring finns bl a på nedanstående länkar.

[Client Authentication EKU Phased Out - KeyTalk](https://keytalk.com/news/client-authentication-eku-phased-out)

[Sunsetting the client authentication EKU from DigiCert public TLS certificates](https://knowledge.digicert.com/alerts/sunsetting-client-authentication-eku-from-digicert-public-tls-certificates)

[Chrome Root Program Policy](https://googlechrome.github.io/chromerootprogram/#421-applicant-pki-hierarchies)

### Kortsiktig lösning
Den som anropar Edlevos APIer måste säkerställa att nya certifikat fortfarande har stöd för Client Authentication.
* Kontakta er befintliga CA och begär detta vid förnyelse.
* Alternativt beställ från en CA som erbjuder detta, t.ex. Expisofts Organisationslegitimation. [Products – Expisoft AB](https://eid.expisoft.se/products/certificates/9/).

### Långsiktig lösning
Vi kommer att implementera JWT (Json Web Token) baserat på OAuth 2.0 som autentiseringsmetod mot våra APIer.
Denna metod används redan för våra SS12000 APIer och kommer att ersätta certifikatbaserad autentisering. Varför JWT? - JWT är enklare att hantera, stöder OAuth 2.0-standard och eliminerar komplexiteten med certifikatdistribution.

# Driftas Edlevo lokalt/onpremise eller i vår molndrift?
Vid lokal drift kan ni själva administrera accessen till Edlevos APIer. Vid molndrift kontaktar ni vår applikationssupport via ServiceNow för detta.

## Edlevo onpremise
De flesta kunder har en konfiguration att externa API-anrop via internet har styrkt autentisering via klientcertifikatkrav medan interna API-anrop från lokalt nätverk accepterar anrop som autentiserar med API-licensnyckeln. Detta konfigureras i Lifecare Control Center.

Onpremise kan man validera certifikat på Thumbprint eller Subject. Observera att om man anger både subject och thumbprint så ignoreras Subject och endast thumbprint valideras. OBS att subject inte ska ha något mellanslag före eller efter = och eventuellt flerradiga subject radbryts med kommatecken följt av ett mellanslag. Ett certifikat som har följande Subject:
```
CN = pogopedagog.se
O = Pogo Pedagog AB
C = SE
```

Anges som ```CN=pogopedagog.se, O=Pogo Pedagog AB, C=SE```

Gå till Lifecare Control Center - Configuration – Features - Integration API (EDU), klicka på pennan till höger.
Under rubriken _Public_ – _Trusted client certificates_ lägg till eller editera en rad för det cert som ska white listas för API-access från internet. Ange ett begripligt Friendly name (detta är bara en benämning och validerar inte mot ett eventuellt friendly name på certifikatet). Ange subject eller thumbprint för certifikatet. 
Klicka på Save.

![LCC](https://github.com/user-attachments/assets/674e54cd-1e4f-4137-be30-bcf4ba5bdbcc)

I onpremise-miljöer bestämmer ni själva om ni ska acceptera self signed klientcertifikat. Säkerställ att utfärdarens rotcertifikat är tillgängligt på webbservern och eventuell lastbalanserare.

Vill ni ha hjälp med denna konfiguration kan ni kontakta våra konsulter via ett supportärende i ServiceNow. Arbetet debiteras enligt ordinarie timarvode.

## Edlevo i molnet
Kontakta applikationssupport via ServiceNow för att uppdatera information om klientcertifikat. Skicka med:
* Certifikatets Thumbprint
* API-konsument/integration
* Utfärdare av certifikatet (endast certifikat från kommersiella CAs accepteras)
* Giltighetstid för certifikatet

Ett bra sätt att säkerställa att all information kommer med är att bifoga den _**publika delen**_ av certifikatet i klartext, så här:

```
-----BEGIN CERTIFICATE-----
MIIEdTCCA12gAwIBAgICIjQwDQYJKoZIhvcNAQELBQAwPzELMAkGA1UEBhMCU0Ux
EjAQBgNVBAoTCVN0ZXJpYSBBQjEcMBoGA1UEAxMTU3RlcmlhIEFCIEVJRCBDQSB2
.......       .......
49Ktb0QlOG212EmHC93kE83b/zrLo3yU2aA2Mqa0FH01Xg5gvkJTCuIEPp2az1mq
zLwrq5XR5g48B5wsbTwNh1IDpaKL/ExH2BKB68kuStEowiJrMMsetTw=
-----END CERTIFICATE-----
```

# Edlevos SS12000 APIer
Edlevos SS12000 APIer driftas alltid i vår molnmiljö, oavsett om elevregistret driftas lokalt/onpremise eller i vår molnmiljö.

För att få JWT-token:
* Gör POST-anrop till vår Identity Server med:
```
client_id=<ClientId>
client_secret=<Secret>
grant_type=client_credentials
```
* Produktionsmiljö:
https://education.service.tieto.com/WE.Education.IdentityServer.Web/connect/token
* Test-/utbildningsmiljö:
https://utb-education.service.tieto.com/WE.Education.IdentityServer.Web/connect/token

Använd token som Bearer authentication vid anrop till API-endpoints. Se [SS12000 - dokumentation.pdf](https://github.com/ExchangeServices/API/blob/master/SS12000/SS12000%20-%20dokumentation.pdf) för de olika endpoints samt Swaggergränssnitt som finns för våra SS12000 APIer.