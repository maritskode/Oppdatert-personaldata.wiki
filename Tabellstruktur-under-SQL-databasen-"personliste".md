# Velkommen til wiki for "Oppdatert-personaldata"!

Jeg vil gi en oversikt over tabellstrukturen under SQL databasen som heter **personliste**. Databasen inneholder 4 tabeller som vi bruker aktivt i dette prosjektet. Her ligger all personalia informasjon lagret!

De fire tabellene er opprettet med følgende kolonner og datatyper:
![](http://vedlegg.uib.no/?id=870171dfbfd7bae7f69229c21baad6ea)

**dbo.Navnetabell** er hovedtabellen og inneholder den obligatoriske og nødvendige personalia-informasjonen. En person skal alltid ha Fornavn og Etternavn, mens det er vilkårlig om personen har Mellomnavn. Derfor tillater man null i Mellomnavn-kolonnen, men ikke i de to andre kolonnene. PersonalBrukerID kolonnen kan inneholde et tall => [1 2 3], der tallet forteller hvilken type person disse personalia hører til. Hvis tallet er 1, er personen administrator. Hvis tallet er 2, er personen personell/fagperson/ansatt. Hvis tallet er 3, er personen en bruker av fasilitetene. 

En person i dbo.Navnetabell kan ha tilhørende postadresser og emailadresser. Denne informasjonen er lagret i **dbo.Adressetabell** og i **dbo.Emailtabell**. Disse to tabellene inneholder en kolonne som heter NavneID og som refererer til raden i dbo.Navnetabell der personen har navnet sitt. Koblingen mellom dbo.Navnetabell og dbo.Adressetabell/dbo.Emailtabell gjøres altså via NavneID som er et tall = radnummeret i dbo.Navnetabell.  

Her er eksempel på hvordan disse tabellene kan fylles ut og hvordan dem er knyttet sammen:
![]( http://vedlegg.uib.no/?id=53d8124a05497ae817749116c96dd484)
