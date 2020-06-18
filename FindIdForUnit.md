För att enklast få reda på ett **id** för en enhet:

Gör ett **GetUnits**-anrop mot den skolform som skolan tillhör, t.ex.
   - LES/Organization/v8/Organization/GetPreSchoolUnits?LicenseKey=xxx

I svaret kommer alla enheter listas, i var sitt \<group\>-element.

Leta upp den enhet som du är ute efter.

Det **id** du är ute efter, ligger i elementet \<group\>\<sourcedid\>\<id\>.

Exempel för att hitta **id** för **Förskola Pysslingen**:

```
  <group>
    <sourcedid>
      <source/>
      <id>{1B578500-BB80-4ACA-8B7B-48AD33D8D483}</id>
    </sourcedid>
    <grouptype>
      <typevalue level="1">Unit</typevalue>
    </grouptype>
    <description>
      <short>Förskolan Pysslingen</short>
    </description>
```

Detta **id**-värde kan sedan utnyttjas för att köra filtrerade anrop för att bara få ut data för en specifik enhet:

LES/Organization/v8/Organization/GetPreSchoolOrganization?LicenseKey=xxx&UnitId=**{1B578500-BB80-4ACA-8B7B-48AD33D8D483}**