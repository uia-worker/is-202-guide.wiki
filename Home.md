# IS-202 eksperimenter
Formål: bli kjent med aktuell programvare og installasjon av den.

## Eksperiment 01 (EKSP01)

* Beskrivelse: formålet med eksperimentet er å kompilere et program skrevet i Java programmeringsspråk (1) fra kommandolinje (i fortsettelsen kalt for CLI), (2) fra en "Integrated Development Environment" (i fortsettelsen kalt IDE), (3) fra CLI men ved å kommunisere med en prosess, som representerer en kontainer-abstrasksjonen kalt "Docker host" (se PV8 i Figur 1), hvor en Java Development Kit (i fortsettelsen kalt JDK) er installert i kontainer (4) fra en IDE, men med den samme tilnærmingen som i (3), dvs. å kompilere programmet "inne i" kontainer
* Repetisjon: huske fra IS-105 grunnleggende bruk av kommandolinje, bruk av "java" og "javac" kommandoer fra kommandolinje og de abstrakte modellen om operativsystemet, som har tilgang til primært (prosesser som utføres i tett samarbeid med CPU) og sekundært (filer som lagres til og hentes fra en "disk") minne
* Læringsmål: forstå hva et "programvareutviklingsmiljø" og "miljøvariabler" er; forstå nødvendighet med kontainer-abstraksjon; skape et grunnlag for konfigurasjon av et "programvareutviklingsmiljø" for IS-202 prosjetet
* Artefaktkrav (laget av andre): 
  * PV11: Generell platform (for eksempel, macOS Big Sur, MS Windows 10 eller Linux Ubuntu)
  * PV3: Java Development Kit (inneholder blant annet en kompilator og innlaster/loader)
  * PV10: CLI (avhengig av platform, - MS Windows 10: Powershell, cmd eller gjennom WSL; macOS bash eller zsh)
* Installasjon:
  * antar at PV10 og PV11 er installert (husk det dere har lest om operativsystem og systemprogrammer fra IS-105)
  * PV3 kan installeres på forskjellige måter og det finnes mange versjoner av denne programvarepakken (Java Development Kit, ...); for de som ønsker et alternativ til Oracle sin SE (Standard Edition) eller EE (Enterprise Edition) og samtidig ønsker å beholde friheter, som åpen kildekode programvare gir, er OpenJDK og JakartaEE aktuelle valg (anbefalt i studiesammenheng)

# Referanser

https://opensource.com/article/20/8/open-source-java

https://en.wikipedia.org/wiki/Java_Development_Kit

https://en.wikipedia.org/wiki/OpenJDK

http://openjdk.java.net/

http://jdk.java.net/ (Oracle's OpenJDK JDK binaries for Windows, macOS, and Linux)

https://jakarta.ee/

https://www.oracle.com/java/technologies/javase-downloads.html

https://www.oracle.com/java/technologies/java-ee-glance.html

