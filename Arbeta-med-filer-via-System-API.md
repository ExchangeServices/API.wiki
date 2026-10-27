Via System API kan man lista, hämta, radera, lägga till och exekvera filer i Edlevos output-katalog. Teknisk specifikation för System API v1 finns [här](https://github.com/ExchangeServices/API/blob/master/System%20API/v1/System%20API%20v1%20-%20Technical%20Specification.pdf).

**Lista filer i katalogen**\
[API-endpoint]/WE.Education.Integration.Host.Proxy/LES/System/V1/System/ListFileNames?LicenseKey=xxhemligxx

**Lista filer i underkatalogen _Export_**\
[API-endpoint]/WE.Education.Integration.Host.Proxy/LES/System/V1/System/ListFileNames?SubDirs=_Export_&LicenseKey=xxhemligxx

**Lägg till filen _Test1.txt_ i katalogen**\
[API-endpoint]/WE.Education.Integration.Host.Proxy/LES/System/V1/System/AddFile?Filename=_Test1.txt_&LicenseKey=xxhemligxx

**Hämta filen _Test1.txt_ i katalogen**\
[API-endpoint]/WE.Education.Integration.Host.Proxy/LES/System/V1/System/GetFile?Filename=_Test1.txt_&LicenseKey=xxhemligxx

**Radera filen _Test1.txt_ i katalogen**\
[API-endpoint]/WE.Education.Integration.Host.Proxy/LES/System/V1/System/DeleteFile?Filename=_Test1.txt_&LicenseKey=xxhemligxx

\
Anrop för att lägga till eller radera filer görs med **HTTP POST**, övriga anrop görs med **HTTP GET**.
