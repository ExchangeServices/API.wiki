**Fråga 1**:
- Hur kan man hitta skolor och skolenheter i XML-informationen som fås via en "Complete export" från Organization API?

Svar 1:
- En skola och dess skolenheter motsvaras av en grupp av typen "Unit" i XML-informationen. För att veta vilka 
skolenheter som finns för en viss skola så kan man ta reda på vilka rektorer som har en relation till gruppen av type "Unit". Varje rektor har ett attribut som heter schoolunitcode, som motsvarar skolenhetskoden.

**Fråga 2**: 
- Deltar alla elever, som har en relation till en klass, i all klassundervisning i klassen?

Svar 2: 
- Det är inte säkert. Alla elever som har en relation till en klass är placerade i klassen och de flesta är normalt sett med i all klassundervisning. För att veta säkert vilken undervisning en elev deltar i, kika i ämnesplan eller studieplan.

**Fråga 3**:
- I organisationen som kan hämtas via Organization API används ett antal olika roller. Vad är motsvarigheten till dessa roller i Lifecare?

Svar 3:
- **Instructor** motsvaras av personal med ämne/kurs-aktivitet i klass eller undervisningsgrupp.  
- **Mentor** motsvaras av mentor i mentorsgrupp eller mentor i elevs placering i klass
- **Administrator** motsvaras av personal med aktivitet, utan ämne/kurs, i klass eller undervisningsgrupp. 
- **Guardian** motsvaras av vårdnadshavare för en elev. Vårdnadshavare visas bland elevens kontakter.
- **Contact** motsvaras av kontakt för en elev. Kontakter visas bland elevens kontakter. 
- **Other Responsible** motsvaras av annan ansvarig för en elev. Annan ansvarig visas bland elevens kontakter.
- **Child** motsvaras av barn i pedagogisk omsorg, förskola eller fritids
- **Student** motsvaras av elev i förskoleklass, grundskolan, gymnasieskolan eller vuxenskolan
- **GradeAuthority** motsvaras av lärare som har markerats som betygsättande
- **Principal** motsvaras av rektor på skolenhet

**Fråga 4**:
- Vilken personal skickas inte via Organization API och hur får jag tag på denna personal? 

Svar 4:
- Ej undervisande personal, så som Studie- och yrkesvägledare (SYV), skolsköterska, vaktmästare, etc kan inte hämtas via Organization API. Denna personal kan hämtas via Personnel API.

