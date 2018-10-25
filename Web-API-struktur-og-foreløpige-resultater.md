Web API'en har kontakt med databasen gjennom DataAccess.cs som kaller Helper.cs som igjen kaller ConnectionString. Selve ConnectionString legges inn i Web.config filen i starten slik som dette:   
_..._
_<configuration>_
_<connectionStrings>_
    _<add name="PersonlisteDB" connectionString="Server=oscarsnet.database.windows.net;Database=personliste;User Id=oscar;Password=XXX;" providerName="System.Data.SqlClient"/>_
  _</connectionStrings>_
_<appSettings>_
_..._

Klassen _**Person.cs**_ representerer en bestemt person og inneholder egenskapene fornavn, mellomnavn, etternavn, adresse, postnummer, poststed og email.

Klassen _**DataAccess.cs**_ kommuniserer med databasen gjennom de tre funksjonene InsertPerson(), GetAllInfo() og GetPersonList(). Funksjonen InsertPerson() tar personens egenskaper og lagrer den til databasen gjennom den lagrede SQL prosedyren dbo.Navnetabell_InsertPerson(). Funksjonen GetAllInfo() henter all informasjon om alle personene i databasen via den lagrede SQL prosedyren dbo.Alletabellene_GetAll(). Funksjonen GetPersonList() tar inn en søketekst og returnerer alle personer som innehar denne søketeksten i en av sine egenskaper/felter. Selve søket gjennomføres av de lagrede SQL prosedyrene dbo.Adressetabell_GetByPostnummer() og dbo.Alletabellene_GetBySearchingAnyFields().

Klassen _**PeopleController.cs**_ inneholder de obligatoriske Get() og Post() funksjonene. Foreløpig virker bare Get(). Jeg har installert Postman og tester Get() på den måten. Her er resultatet:
 
![](http://vedlegg.uib.no/?id=72b0c08007da88cbbc1f1b0496d76377)

Vi har endret en kodelinje i klassen HelpPageConfig.cs under default katalogstien: Areas/HelpPage/App_Start slik at vi automatisk overfører ///<summary> ... ///</summary> fra selve kode-kommentarene over til dokumentasjonen. Resultatet blir en API nettside som inneholder dokumentasjon slik som dette:

![](http://vedlegg.uib.no/?id=1b7953376889e136b709bc79b6f8ddee)




