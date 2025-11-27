**Extra Attributes** i Person API är ett generellt register för att kunna koppla personlig information till elever och personal i Tieto Education. 

Varje person kan ha en lista av **Extra Attributes** associerad till sig, där varje **Extra Attribute** är identifierat via ett **id** och ett unikt namn på sin **service**, dvs en person kan **inte** ha flera **Extra Attributes** med samma **service**.

Livscykeln för ett **Extra Attribute** med ett speciellt värde i **service** (låt oss använda värdet "AD" som exempel nedan) kan vara som i följande beskrivning:

Förutsättningen är att personen inte har något **Extra Attribute** med "AD" som värde i **service**

Den applikation som ansvarig för att hantera dessa **Extra Atttributes** med värdet "AD" i **service**, börjar med att skapa ett **Extra Attribute** för aktuell person, genom att anropa 
```
   LES/Person/v4/Person/CreateExtraAttributes?LicenseKey=xxx
```
med data för en person, inklusive ett element \<extraattribute>, typ

```
<?xml version="1.0" encoding="utf-8"?>
<person xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns="http://open.tieto.com/edu/person/v4">
  <userid useridtype="PID">19600807TF10</userid>
  <extraattribute>
	<service>AD</service>
	<eduPersonUniqueId>ad234</eduPersonUniqueId>
  </extraattribute>
</person>
```

Som svar på detta anrop, kommer hela personens personinformation, inklusive det **attributeid** som gäller för det nyskapade **ExtraAttributet**:
```
    <extraattribute>
      <attributeid>{7e86d443-34fd-442f-8309-b1e92a5fa7da}</attributeid>
      <service>AD</service>
      <eduPersonPersistentId />
      <eduPersonPrincipalName />
      <eduPersonUniqueId>ad234</eduPersonUniqueId>
      <eduPersonTargetedId />
    </extraattribute>
```

Detta **id** använder man sig av i fortsättningen om man vill läsa av, uppdatera eller ta bort **ExtraAttributet**.

För att läsa eller ta bort, används:
```
   LES/Person/v4/Person/GetExtraAttributes?attributeId={7e86d443-34fd-442f-8309-b1e92a5fa7da}&LicenseKey=xxxx

   LES/Person/v4/Person/DeleteExtraAttributes?attributeId={7e86d443-34fd-442f-8309-b1e92a5fa7da}&LicenseKey=xxxx
```

För uppdatering används:
```
   LES/Person/v4/Person/UpdateExtraAttributes?LicenseKey=xxxx
```
med den eller de **ExtraAttributes** man vill uppdatera, och i dessa data **måste** **attributeid** vara med, men värdet på **service** kan man utelämna, då det inte går att ändra:
```
<?xml version="1.0" encoding="utf-8"?>
<person-root xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns="http://open.tieto.com/edu/person/v4">
  <properties>
	<datetime>2020-06-18</datetime>
	<datasource>AD</datasource>
	<type>ExtraAttribute</type>
  </properties>
  <extraattribute>
	<attributeid>{7e86d443-34fd-442f-8309-b1e92a5fa7da}</attributeid>
	<eduPersonUniqueId>ad234</eduPersonUniqueId>
  </extraattribute>
</person-root>
```
Har du inte sparat attributeID när du skapade upp extraattribute kan du hämta dem via GetPersonInfo och skicka med attributet extraAttributes=true
```
   LES/Person/v4/Person/GetPersonInfo?PersonId=20110112TF01&extraAttributes=true&LicenseKey=xxxx
```

EPPN lagras i extraattribute **eduPersonPrincipalName**. För att skapa ett extraattribute med EPPN _afkw7p9x@huvudman.se_, service _EntraID_ för en person identifierad med GUID nedan, anropa **CreateExtraAttributes** enligt tidigare exempel och indata enligt nedanstående. OBS att CreateExtraAttributes tar endast emot data för en person åt gången.
```
<?xml version="1.0" encoding="utf-8"?>
<person xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns="http://open.tieto.com/edu/person/v4">
  <userid useridtype="GUID">{F0E0F0C3-703F-4A0F-8EB0-434CB23AC6B6}</userid>
  <extraattribute>
	<service>EntraID</service>
	<eduPersonPrincipalName>afkw7p9x@huvudman.se</eduPersonPrincipalName>
  </extraattribute>
</person>
```