Nedan beskrivs anrop mot Edlevos egna APIer, för Edlevos SS12000-gränssnitt gå [längst ned på denna sida](https://github.com/ExchangeServices/API/wiki/%C3%85tkomst-till-Edlevos-APIer#edlevos-ss12000-apier).

## OBS! Förändring avseende policys för SSL/TLS-certifikat

Klientcertifikat används idag för autentisering och ömsesidig kryptering (mTLS) i kommunikationen med Edlevos APIer över internet. TLS-certifikat är den vanligaste typen av certifikat som har använts för detta. Certifikatleverantörer av TLS-certifikat har utifrån Google Chrome’s Root Program och riktlinjer från CA/Browser Forum redan slutat inkludera stöd för klientautentisering (Client Authentication (1.3.6.1.5.5.7.3.2)) i TLS-certifikat, men fram till maj 2026 går det i regel att få sitt cert utfärdat inklusive Client Authentication, om man kontaktar sin CA och ber om detta vid förnyelse av certifikatet. Information om denna förändring finns bl a på nedanstående länkar.

[Client Authentication EKU Phased Out - KeyTalk](https://keytalk.com/news/client-authentication-eku-phased-out)

[Sunsetting the client authentication EKU from DigiCert public TLS certificates](https://knowledge.digicert.com/alerts/sunsetting-client-authentication-eku-from-digicert-public-tls-certificates)

[Chrome Root Program Policy](https://googlechrome.github.io/chromerootprogram/#421-applicant-pki-hierarchies)

På kort sikt löses problemet genom att den som anropar Edlevos APIer säkerställer att även nya certifikat har stöd för Client Authentication, hos sin befintliga CA eller beställer från en annan CA. Exempel på utfärdare som utfärdar certifikat som fungerar är Expisofts Organisationslegitimation, [Products – Expisoft AB](https://eid.expisoft.se/products/certificates/9/).

På längre sikt implementerar vi JWT (tidsbegränsad Json Web Token baserat på OAuth 2.0) som autentiseringsmetod mot våra APIer. Denna metod används redan för våra SS12000 APIer

## Driftas Edlevo lokalt/onpremise eller i vår molndrift?
Vid lokal drift kan ni själva administrera accessen till Edlevos APIer.

### Edlevo onpremise
De flesta kunder har en konfiguration att externa API-anrop via internet har styrkt autentisering via klientcertifikatkrav medan interna API-anrop från lokalt nätverk accepterar anrop som autentiserar med API-licensnyckeln. Detta konfigureras i Lifecare Control Center.

Vill ni ha hjälp med denna konfiguration kan ni kontakta våra konsulter via ett supportärende i ServiceNow. Arbetet debiteras enligt ordinarie timarvode.

### Edlevo i molnet
Kontakta vår applikationssupport via ServiceNow om ni behöver uppdatera information om klientcertifikat som används i kommunikationen med Edlevos APIer. Skicka med information om certifikatets thumbprint, vilken API-konsument eller integration det gäller, vilken utfärdare certifikatet har och gärna giltighetstiden för certifikatet. Ett bra sätt att säkerställa att all information kommer med är att bifoga den _**publika delen**_ av certifikatet i klartext i ärendet, så här:

```pem
-----BEGIN CERTIFICATE-----
MIIEdTCCA12gAwIBAgICIjQwDQYJKoZIhvcNAQELBQAwPzELMAkGA1UEBhMCU0Ux
EjAQBgNVBAoTCVN0ZXJpYSBBQjEcMBoGA1UEAxMTU3RlcmlhIEFCIEVJRCBDQSB2
.......       .......
49Ktb0QlOG212EmHC93kE83b/zrLo3yU2aA2Mqa0FH01Xg5gvkJTCuIEPp2az1mq
zLwrq5XR5g48B5wsbTwNh1IDpaKL/ExH2BKB68kuStEowiJrMMsetTw=
-----END CERTIFICATE-----
```

## Edlevos SS12000 APIer
Edlevos SS12000 APIer driftas alltid i vår molnmiljö, oavsett om elevregistret driftas lokalt/onpremise eller i vår molnmiljö.

Att få tillgång till ett JWT Token sker med anrop till vår identity server med det ClientId och Secret som ni fått,
via följande url:

Edlevo produktionsmiljö: https://education.service.tieto.com/WE.Education.IdentityServer.Web/connect/token

Edlevo test-/utbildningsmiljö: https://utb-education.service.tieto.com/WE.Education.IdentityServer.Web/connect/token

Man gör ett POST-anrop med följande tre form-värden med ContentType application/x-www-formurlencoded:
```
client_id:<ClientId>
client_secret:<Secret>
grant_type:client_credentials
```
För att hämta data görs ett anrop till aktuell endpoint med ovan hämtad JWT bifogad som en Bearer authentication. Se [SS12000 - dokumentation.pdf](https://github.com/ExchangeServices/API/blob/master/SS12000/SS12000%20-%20dokumentation.pdf) för de olika endpoints samt Swaggergränssnitt som finns för våra SS12000 APIer.