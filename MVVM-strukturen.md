Jeg har brukt MVVM og WPF for å lage et mer dynamisk brukergrensesnitt enn forrige gang. Jeg har lagt inn NuGet
pakken Caliburn.Micro for å lettere kunne kommunisere mellom de tre ulike "lagene" av MVVM: 1)Models, 2)ViewModels og 3)Views. 

I utgangspunktet ser det nye grafiske grensesnittet slik ut:
![]( http://vedlegg.uib.no/?id=52f37940cfd4a7903d5eec6183084f91)

Når man begynner å fylle ut skjemaet, vil knappen "Tøm tekstfelt" bli aktiv når det kommer tekst i en av tekstfeltene, vilkårlig hvilken. Når man har fylt inn tekst i alle tre adressefeltene, vil knappen "Lagre, og legg til flere postadresser" bli aktiv. På samme måte vil knappen "Lagre, og legg til flere emailadresser" bli aktiv når det er blitt fylt inn tekst i feltet for Emailadresse. 

Her er vist et eksempel:
![](http://vedlegg.uib.no/?id=cea85311ed8809a7946fc24c5ece5e6f)
