speler heeft gebouwen, grondstoffen, properties en inwoners.

    player = {
        meta: {},
        inventory: [],
        gebouwen: [],
        inwoners: [],
        demografie: {},
        social: {
            berichten: [],
            vrienden: [],
            vriendschapsverzoeken: [],
            suggesties: [],
        }

Gebouwen maken grondstoffen en beïnvloeden properties. Eén van de belangrijkste properties zijn banen.
De inwoners doen de banen. De speler kan zelf aangeven welke banen prioriteit hebben. Standaard staan de banen, die te maken hebben met de voedselproductie als hoogste prioriteit aangegeven, zaken, die met veiligheid te maken hebben hebben de tweede prioriteit. Inwoners kunnen ook vast aangewezen worden aan een gebouw. Hun baan verandert dan automatisch niet meer. Het voordeel hiervan is dat zij zich steeds meer gaan bekwamen en sneller en beter kunnen werken. Nadeel is dat zij niet meer automatisch werken aan zaken die een hogere prioriteit hebben. In productie gebouwen ontstaat automatisch een tweede baan "leerling" wanneer een inwoner level 5 in deze baan weet te bemachtigen. Op die manier wordt de kennis overgedragen en kunnen inwoners steeds hogere levels bereiken. De leerling zal 80% van de ervaring hebben van de meester. Bij het overlijden van de meester, zal de leerling in zijn plaats komen en een nieuwe leerling aannemen.

    inwoner = {
        leeftijd: 23
        baan: [ 
        { boer: { exp: 12, level: 2 }},
        { houthakker: { exp: 3, level: 1 }},
        { soldaat: { exp: 5, level: 1 }}
        ],
        hp: 20,
        str: 12,
        int: 10
    }


##Basis gebouwen
###voedsel
Woningen:
+ max inwoners
+ inkomen (vanaf bepaald level)

Boerderijen:
+ max inwoners
+ baan "Boer"
+ opslag goederen

Landerijen:
+ baan "Boer"
+ grondstoffen voedsel

### grondstoffen

Houthakkerswoning:
+ max inwoners
+ baan "Houthakker"
+ opslag
+ grondstoffen hout

Houtzagerij:
+ baan "Houtzager"
+ grondstoffen planken
+ opslag

Steengroeve
+ baan "Steenhouwer"
+ grondstoffen steen
+ opslag

Mijn
+ baan "Mijnwerker"
+ grondstoffen ijzer, goud, zilver
+ opslag

### Productie goederen

Werkplaats
+ max inwoners
+ grondstoffen hamers
+ opslag
+ goederen
In de werkplaats kunnen verschillende voorwerpen gemaakt worden.

Wapensmederij
+ max inwoners
+ grondstoffen hamers
+ opslag
+ wapens
In de wapensmederij kunnen verschillende wapens gemaakt worden.

##Banen

De inwoners kunnen verschillende banen doen. In het banen overzicht ziet de speler de verschillende banen, die er nu beschikbaar zijn en in hoeverre deze banen ook ingevuld worden. De meeste banen zullen ingevuld worden met de voedselproductie, maar naarmate de bevolking groeit kunnen gespecialiseerde banen gedaan worden en zelfs inwoners specifiek opgeleid worden in een bepaalde baan. 

Iedere turn krijgt een inwoner een beetje exp wanneer deze is toegewezen aan een baan. Wanneer bijvoorbeeld een smit een gebruiksvoorwerp maakt, krijgt hij ook exp. Bij voldoende exp stijgt de inwoner in level, waardoor hij de baan beter kan doen. Soldaten in training krijgen per turn ook een beetje exp, tot een maximum van level 5. Daarna kan alleen nog maar exp behaald worden op het slagveld.

Een voorbeeld:

3 boerderijen, 24 inwoners, 18 banen boer
8 hutten, 64 inwoners
5 landerijen, 75 banen boer
1 houthakkerswoning, 6 inwoners, 3 banen houthakker
1 steengroeve, 6 inwoners, 3 banen steenhouwer
1 werkplaats, 6 inwoners, 3 banen smit
1 wapenwerkplaats, 6 inwoners, 3 banen smit

Totaal: maximaal 112 inwoners
93 banen boer
3 banen houthakker
6 banen smit
totaal aantal banen: 111

Dit betekent dat alle gebouwen 100% kunnen werken en dat er 1 soldaat of geestelijke vrijgemaakt kan worden voor training of andere zaken. 

Scenario hongersnood. Stel je inwoneraantal daalt met 20% door een hongersnood:89 inwoners over, die een baan kunnen doen:
Wanneer de productie banen vast zijn, betekent dit:
3 banen houthakker
6 banen smit
80 banen boer -> 93 nodig -> productie voedsel = 86%
   