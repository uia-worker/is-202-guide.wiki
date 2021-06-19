# IS-202 eksperimenter
Formål: bli kjent med aktuell programvare og installasjon av den.

## Eksperiment 01 (EKSP01)

* Beskrivelse: formålet med eksperimentet er å kompilere et program skrevet i Java programmeringsspråk (1) fra kommandolinje (i fortsettelsen kalt for CLI), (2) fra en "Integrated Development Environment" (i fortsettelsen kalt IDE), (3) fra CLI men ved å kommunisere med en prosess, som representerer en kontainer-abstrasksjonen kalt "Docker host" (se PV8 i Figur 1), hvor en Java Development Kit (i fortsettelsen kalt JDK) er installert i kontainer (4) fra en IDE, men med den samme tilnærmingen som i (3), dvs. å kompilere programmet "inne i" kontainer
* Repetisjon: huske fra IS-105 grunnleggende bruk av kommandolinje, bruk av "java" og "javac" kommandoer fra kommandolinje og de abstrakte modellen om operativsystemet, som har tilgang til primært (prosesser som utføres i tett samarbeid med CPU) og sekundært (filer som lagres til og hentes fra en "disk") minne
* Læringsmål: forstå hva et "programvareutviklingsmiljø" og "miljøvariabler" er; forstå nødvendighet med kontainer-abstraksjon; skape et grunnlag for konfigurasjon av et "programvareutviklingsmiljø" for IS-202 prosjetet
* Artefaktkrav (laget av andre): 
  * PV11: Generell platform (for eksempel, macOS Big Sur, MS Windows 10 eller Linux Ubuntu)
  * PV10: CLI (avhengig av platform, - MS Windows 10: Powershell, cmd eller gjennom WSL; macOS bash eller zsh)
  * PV3: Java Development Kit (inneholder blant annet en kompilator og innlaster/loader)
* Installasjon:
  * antar at PV10 og PV11 er installert (husk det dere har lest om operativsystem og systemprogrammer fra IS-105, samt øvelser med kommandofortolker og kompilering av programmer fra de praktiske seminarene i IS-105)
  * PV3 kan installeres på forskjellige måter og det finnes mange versjoner av denne programvarepakken (Java Development Kit, ...); for de som ønsker et alternativ til Oracle sin SE (Standard Edition) eller EE (Enterprise Edition) og samtidig ønsker å beholde friheter, som åpen kildekode programvare gir, er OpenJDK og JakartaEE aktuelle valg (anbefalt i studiesammenheng)
  * Erfaringsmessig så blir hver installasjon unik (avhenger av platformen og systemprogrammene som finnes i hvert regnemaskinartefakt), så å lage en detaljert guide er ikke hensiktsmessig; (1) gå til "Oracle's OpenJDK JDK binaries for Windows, macOS, and Linux" (jdk.java.net, n.d.) og velg en versjon fra "Ready to use" (2) last ned til filsystem, som din regnemaskin har tilgang til, vanligivis "Nedlastinger" eller "Downloads" (dette er vanligivis en innstilling i nettleserapplikasjonen PV7), (3) den nedlastede filen er vanligvis en komprimert versjon av alle filer som utgjør en JDK programvarepakke med formater som ".zip", ".tar", ".gz" o.l. (4) pakke ut filen med verktøy som vanligvis er installert på din regnemaskin (...), (4) lage en mappe "Java" på i mappen for brukerkontoen, som du bruker på din regnemaskin (C:\Users\<brukernavn>), (5) flytte mappen med de utpakkede filene til mappen "Java", (6) skrive inn korrekt miljøvariabel, enten vha. kommandoer fra kommandolinje, eller gjennom form-basert grensesnitt for dette (søke "miljøvariabler" under Windows 10, for eksempel). 
  * Rapportering av feil: Hvis man opplevere feilmeldinger på et av stegene, søk først på WWW og prøv å finne noen som har opplevde noe lignende og se etter en mulig løsning. Etterpå ta kontakt med læringsassistenten ved å sende en full dokumentasjon av feilmeldingen, detaljert prosessbeskrivelse for hva du gjorde samt detaljer om din platform og systemprogrammene (som CLI), som ble brukt i det feilmeldingen oppsto. 

# Referanser

https://opensource.com/article/20/8/open-source-java

https://en.wikipedia.org/wiki/Java_Development_Kit

https://en.wikipedia.org/wiki/OpenJDK

http://openjdk.java.net/

jdk.java.net. (n.d). Java Development Kit builds, from Oracle. Retrieved June 19, 2021, from http://jdk.java.net/ 
In-text citation, parenthetical: (jdk.java.net, n.d.)

https://jakarta.ee/

https://www.oracle.com/java/technologies/javase-downloads.html

https://www.oracle.com/java/technologies/java-ee-glance.html

