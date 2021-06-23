# Begreper
## Maven Resolver internal implementation file
* har navn _remote.repositories
* inneholder en .pom fil
* inneholder en .jar fil

## POM fil 
* `<project> ... </project>`inneholder elementer:
  * informasjon om hierarki i pakkesystemet `<parent> ... </parent>`
  * artifactId
  * name
  * inceptionsYear
  * description
  * url
  * packaging
  * licences
  * dependencies
  * properties (f. eks. `<maven.compile.source>1.3</maven.compile.source>` som kan brukes som en variabel `${maven.compile.source}` i POM-filens kontekst
  * build
    * resources (som igjen inneholder resource med elementer som directory og include)
    * plugins (som igjen inneholder plugin og det inneholder groupId, artifactId og configuration; configuration inneholder source, target, optimize, showDeprecations osv.)
  * reporting (som inneholder plugins, f.eks. med artefakten maven-javadoc-plugin, som hjelper å generere dokumentasjon)


