Web API'en har kontakt med databasen gjennom _**DataAccess.cs**_ som kaller _**Helper.cs**_ som igjen kaller _ConnectionString_. Selve _ConnectionString_ har jeg lagt inn i _**Web.config**_ filen i starten slik som dette:   

`...`
``<configuration>``
``<connectionStrings>``
    ``<add name="PersonlisteDB" connectionString="Server=oscarsnet.database.windows.net;Database=personliste;User Id=oscar;Password=XXX;" providerName="System.Data.SqlClient"/>``
  ``</connectionStrings>``
``<appSettings>``
`...`

Klassen _**Person.cs**_ representerer en bestemt person og inneholder egenskapene fornavn, mellomnavn, etternavn, adresse, postnummer, poststed og email.

Klassen _**DataAccess.cs**_ kommuniserer med databasen gjennom de tre funksjonene _InsertPerson()_, _GetAllInfo()_ og _GetPersonList()_. Funksjonen _InsertPerson()_ tar personens egenskaper og lagrer den til databasen gjennom den lagrede SQL prosedyren _dbo.Navnetabell_InsertPerson()_. Funksjonen _GetAllInfo()_ henter all informasjon om alle personene i databasen via den lagrede SQL prosedyren _dbo.Alletabellene_GetAll()_. Funksjonen _GetPersonList()_ tar inn en søketekst og returnerer alle personer som innehar denne søketeksten i en av sine egenskaper/felter. Selve søket gjennomføres av de lagrede SQL prosedyrene _dbo.Adressetabell_GetByPostnummer()_ og _dbo.Alletabellene_GetBySearchingAnyFields()_.

Klassen _**PeopleController.cs**_ inneholder de obligatoriske Get() og Post() funksjonene. Foreløpig virker bare _Get()_. Jeg har installert dataprogrammet **Postman** og tester _Get()_ på den måten. Her er resultatet:
 
![](http://vedlegg.uib.no/?id=72b0c08007da88cbbc1f1b0496d76377)

Vi har endret en kodelinje i klassen _**HelpPageConfig.cs**_ under default katalogsti: Areas/HelpPage/App_Start slik at vi automatisk overfører `///<summary>` fra selve kode-kommentarene over til dokumentasjonen. Resultatet blir en API nettside som inneholder dokumentasjon slik som dette:

![](http://vedlegg.uib.no/?id=284ac125e0c1cc672ae3f4d51aec27fa)




