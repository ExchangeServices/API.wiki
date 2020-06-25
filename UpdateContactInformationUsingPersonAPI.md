Att uppdatera en kontaktuppgift via Person API v2 görs på detta sätt.

Skapa en xml-fil med följande innehåll

```

<?xml version="1.0" encoding="utf-8"?>
<person-root 
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
    xmlns:xsd="http://www.w3.org/2001/XMLSchema" 
    xmlns="http://open.tieto.com/edu/person/v2">
  <properties>
    <datetime>2020-02-20T12:00:00</datetime>
    <datasource>Tieto Education</datasource>
    <type>PersonInfo</type>
  </properties>
  <person>
    <userid useridtype="GUID">{F0E0F0C3-703F-4A0F-8EB0-434CB23AC6B6}</userid>
    <emailworkschool>x.y@c.com</emailworkschool>
  </person>
  <person>
    <userid useridtype="PID">YYYYMMDDNNNN</userid>
    <emailworkschool>z.y@c.com</emailworkschool>
  </person>
</person-root>

```
Lägg till så många personer som önskas uppdatering på. 

Företrädesvis så använder man varianten med <code>\<userid useridtype="GUID"></code> för att undvika att skicka personnummer i nyttolasten.

De kontaktuppgifter som kan uppdateras är:
```

    <emailhome>z.y@c.com</emailhome>
    <emailworkschool>z.y@c.com</emailworkschool>
    <emailworkschool2>z.y@c.com</emailworkschool2>
    <tel teltype="Voice">010-101010</tel>
    <tel teltype="Mobile">070-101010</tel>
    <tel teltype="Work">010-202020</tel>

```

De kontaktuppgifter som skickas med, kommer att uppdatera Tieto Education.

Anropa Person API:ets funktion <code>UpdateContactInformation</code> med ovanstående fil som Body i anropet.