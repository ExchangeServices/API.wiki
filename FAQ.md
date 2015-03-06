Fråga 1:
- Hur kan man hitta skolor och skolenheter i XML-informationen som fås via en "Complete export" från Organization API?

Svar 1:
- En skola och dess skolenheter motsvaras av en grupp av typen "Unit" i XML-informationen. För att veta vilka 
skolenheter som finns för en viss skola så kan man ta reda på vilka rektorer som har en relation till gruppen av type "Unit". Varje rektor har ett attribut som heter schoolunitcode, som motsvarar skolenhetskoden.
