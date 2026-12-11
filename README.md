## Proces website update

Ik heb de posters in een grid gezet. Eerst waren alle posters met percentages verdeeld over het scherm. Ik heb feedback van een docent gekregen dat een grid beter zou werken, dit is netter en werkt beter voor verschillende schermgroottes. Ik heb dus drie varianten gemaakt, voor 700px of kleiner, tussen 700 en 1000px en groter dan 1000px schermen. Hiervoor heb ik een grid gebruikt met met grid areas het per scherm aangepast.

Voor 700px en kleiner:
<img src="readme-images/drierijen.png">

Voor tussen 700px en 1000px:
<img src="readme-images/tweerijen.png">

voor 1000px en groter:
<img src="readme-images/volledig.png">

Eerst heb ik in illustrator een layout gemaakt zodat ik wist waar de posters moesten komen en hoeveel rijen en kolommen ik moest hebben daarvoor.
<img src="readme-images/illustratorlayout.png">

Ook heb ik de kleur aangepast voor wanneer een tekst geselecteerd is. In de light mode is dit lichtgroen en in de darkmode roze. Dit zorgt voor een verbeterd contrast.
<img src="readme-images/Selectie.png">

Een medeleerlingen gaf met de feedback dat het contrast van mijn focuskleur op mijn achtergrond niet goed was. Hierom heb ik dit naar een fellere kleur aangepast van donkerrood naar roze in darkmode en van lichtblauw naar donkerroze in light mode.
<img src="readme-images/Rozeding.png">

## les 11 December

Ik heb de zelfreflectie gedaan die we in de les hebben gekregen.
<img src="readme-images/zelfding.HEIC">

We hebben weer een retrospect gedaan. Voor het metafoor heb ik en marathon gemaakt, de finish is in zicht maar ik lig al op de grond.
<img src= readme-images/retroding.png>

## Proces website update 10 December

Ik heb vandaag de focus gelegd op toegankelijkheid. Hiervoor heb ik de volgende dingen toegevoegd of veranderd:

- Een skip-link om direct naar de posters te gaan, zonder light-dark mode en contact eerst op te noemen, hierdoor kan een toetsenbord of voiceovergebruiker makkelijk naar de posters zonder extra tijd te besteden
  <img src="readme-images/skiplink.png">

- een randje om elementen waneer deze een focus hebben, dit maakt het duidelijker voor de toetsenbord of voiceovergebruiker om te zien welk element de focus heeft. In de light mode is deze cyaan en in de dark mode donkerrood. Wanneer een poster geselecteerd is wordt deze een beetje vergeeld, dit is niet perse voor makkelijker gebruik, maar meer gewoon als extraatje. Het geeft het idee van 'je gaat hier overheen, dus het verouderd."
  <img src="readme-images/veroudering.png">

- Links hebben een aria-label zodat de voiceover geen lange teksten zegt die overbodig zijn. Hierdoor weet de voiceover gebruiker sneller waar die zich bevind.

- Ul's hebben de role 'presentation' gekregen, dit is zodat de voiceover niet zegt 'lijst met twee elementen' maar gewoon de altteksten van fotos opleest. Dit is voor de voiceovergebruiker overzichtelijker en makkelijker te begrijpen.

- Sommige titels en kopjes hebben engels als taal gekregen, zodat artiesten namen of quotes correct uitgesproken worden. Helaas kreeg ik het nog niet voor elkaar om dit ook voor woorden middenin een tekst te doen, dus dit wil ik later nog regelen.

## Checkout 9 december

- Voor vrijdag wil ik de volgende dingen doen:
  - De posters in een nette grid zetten
  - toegankelijkheid verbeteren
  - test doen om te kijken of mijn website aan de wet voldoet
  - website code en uiterlijk netter maken

## Proces website update 9 December

Ik heb alle artiestenpagina's gemaakt. Hiervoor heb ik als eerste een ontwerp gemaakt die ook werkt voor alle andere pagina's, zodat ik dzelfde CSS overal kan gebruiken. Voor elke artiest heb ik een tekst geschreven en bijpassende foto's toegevoegd. Ik heb gelet op dat er de juiste witruimte zit tussen alle teksten en fotos. De layout is gemaakt met een grid, waarbij ik de titel en tekst onder elkaar heb gezet en de foto ernaast.

Zoals hier te zien bevat elke pagina dus twee fotos, twee titels en twee teksten.
<img src="readme-images/layoutdc.png">

Ook heb ik een button toegevoegd met 'contact' zodat de bezoeker gelijk vanaf de eerste pagina naar het contactformulier kan navigeren. Deze button reageert ook op een hover.
<img src="readme-images/contactbutton.png">

Ten derde ben ik aan de slag gegaan om mijn website ook te laten werken op een telefoon. Hiervoor heb ik met een media querie ervoor gezorgd dat de fotos op een telefoon onder de tekst komen, in plaats van ernaast.
<img src="readme-images/codemedia.png">

## Practicum toegankelijkheid

Oefening 1
<img src="readme-images/Toetsen.png">
Ik heb geleerd hoe ik een website toegankelijker maak voor mensen die het besturen met hun toetsenbord, zo hebben de focusstates een duidelijke outline en er is een 'direct naar inhoud' knop. Ik heb ook gelijk een hoverstate voor de linkjes toegeovegd.

oefening 2
Ik heb door de HTML aan te passen de website verbeterd voor mensen die voiceover gebruiken. Zo bijvoorbeeld de koppen beter leesbaar, het formulier beter te begrijpen en een list te maken van de linkjes.

Oefening 3
<img src="readme-images/Contrast.png">
Ik heb de kleuren van de links en titel aangepast om het contrast te verbeteren.

## Les 7 December

Toetsenbord opdracht

- op de eerste pagina is alles bereikbaar, maar op de artiestenpaginas niet meer.
- Alles behalve de posters zijn in een logische volgorde.
- er zijn geen verschillende states.
- er is geen skip to content link
  Screenreader opdracht

- De kopjes komen goed tevoorschijn, maar er zitten ook dingen zoals 'terug naar posterwand' tussen die niet in het overzicht horen.
- Alt teksten kunnen verbeterd.
- Knoppen zijn niet toegevoegd aan het overzicht van de interactie elementen.
- Benodigde info staat erin, maar opnieuw ook enige onnodige info.

Biweekly geek
in de les hebben we de biweekly geek gedaan, het werk dat ik met mijn groepje heb gedaan staat hieronder.
<img src="readme-images/BG1.HEIC">
<img src="readme-images/BG2.HEIC">

## Proces website update 6 December

Ik ben begonnen met het maken van de eerste artiestenpagina; die van Bloodhound Gang. Ik heb dit eerst in illustrator gemaakt omdat ik graag wilde weten hoe het eruit moest gaan zien, en zodat ik de teksten en fotos alvast klaar had staan. Ik heb een Pac-man achtergrondje toegevoegd, dit is geinspireerd door hun nummer 'Mope' waarin Pac-man geremixed wordt.
<img src="readme-images/BHGAI.png">

Na het maken van het ontwerp in illustrator heb ik het toegevoegd aan VSCode.
<img src="readme-images/BHGWeb.png">

## Les 4 decemeber

In de les hebben we een check gedaan op onze HTML. Ik had 1 error en heb deze aangepast.
Ook hebben we een voortgangsgesprek gehad, hieruit heb ik de volgende feedback gehaald:

- Maak de posters in een grid, in plaats van werken met procenten.
- speel meer met de posters - draai er een paar, maar sommige wat geler of grijzer, plak een plakbandje etc.
- beschrijf meer waarom je dingen zo doet in je read me, in plaats van alleen beschrijven wat je doet.
- het katje op het bed moet snachts wakker worden, niet overdag.

## Practicum Responsive grid + Grid areas

Oefening 1
<img src="readme-images/Gridenzo.png">
Ik heb deze website responsive gemaakt, wanneer het beeld groter wordt komen er meer rijen.

Oefening 2
<img src="readme-images/collage.png">
Ik heb hier hetzelfde gedaan als bij oefening 1, maar nu met nog meer mogelijkheden qua groottes.

Oefening 3
<img src="readme-images/slang.png">
Ik heb een caard over een slang een andere layout gegeven waneer het scherm groter wordt. Dit is gedaan met grid-template-columns en grid-areas.

## Checkout woensdag 2 December

1. Een uitleg in plaatjes die weergeven hoe de website gebruikt wordt.
2. Manieren om gebruikers te 'manipuleren' om iets te doen. Zo bijvoorbeeld getimede aanbiedingen, teksten waarin staat dat er nog slecht 1 product over is of doorgestreepte oude prijzen.

## Les 2 december

We hebben de NS website bestuurd met alleen screenreader en toetsenbord, hierna hebben we hier een shortcut lijstje voor gemaakt.
<img src="readme-images/reisplannen.png">
<img src="readme-images/Shortcuts.HEIC">

opdracht: Dark pattern herontwerp
We hebben gekozen voor de website Amazon, een dark pattern hier was dat aanbiedingen tijdelijk waren waarvoor er dan klokken stonden die aftelden. Dat is hieronder getekent.
<img src="readme-images/Darkslecht.HEIC">
We hebben dit verbeterd door slechts de nieuwe prijs te gebruiken in plaats van alle klokjes en doorgestreepte prijzen.
<img src="readme-images/Darkgoed.HEIC">

## Proces website update 1 December

Ik heb verder nagedacht over de beste uitvoering van mijn idee en ik kwam tot de conclusie dat de pop-ups moeilijk uit te voeren waren, en daarnaast waarschijnlijk ook niet heel mooi. Hierom heb ik ervoor gekozen om, in plaats van pop-ups, voor elke poster een aparte pagina te maken. Alles wordt nu dus een grote onepages, met anchors waarmee je door op een poster te klikken naar het juiste deel van de pagina komt. Dit heb ik als eerste in grote lijnen ontworpen in illustrator.
<img src="readme-images/Illustratorplan.png">
Om het duidelijk te maken dat de posters klikbaar zijn heb ik in de hoverstate ook een glow toegevoegd, en ervoor gezorgd dat de poster iets groter wordt.
<img src="readme-images/Hoverstate.png">
Toen dit allemaal klaar was ben ik begonnen met het maken van het nieuwe plan in VsCode. Elke pagina bestaat nu, en loopt vloeiend in elkaar over, met knop om terug te gaan naar het originele scherm. Overigens is het nog niet verder aangekleed, dit zal mijn volgende stap zijn.
<img src="readme-images/Nieuwscherm.png">
Als laatste hebx ik de code van het formulieren practicum zo aangepast dat het formulier nu past bij de stijl van mijn website, en deze ook gelijk toegevoegd aan mijn website.
<img src="readme-images/Contact.png">
Alles wat ik vandaag heb toegevoegd werkt in zowel light mode als in dark mode.

## Practicum Formulieren

Stap 1:
Het begin van het maken van een formulier, hier was die nog erg lelijk en praktisch onbruikbaar.
<img src="readme-images/form1.png">
Stap 2:
We hebben hier de form wat mooier gemaakt, mooie achtergrondkleur, betere hierarchie etc.
<img src="readme-images/form2.png">
Stap 3:
Het formulier werkt nu ook goed, het kan valid en invalid zijn, de borderkleuren veranderen bij verschillende staten en er komen foutmeldingen als het incorrect is ingevuld.
<img src="readme-images/form3.png">

Ik heb het formulier nog niet uitgewerkt voor hoe het er op mijn website uit gaat zien, maar ik ga dit later wel alsnog verwerken, zodat de stijl overeenkomt met de stijl van mijn website.

## Checkout maandag 30 November

1. HTML-Elementen die een website makkelijker indelen voor schermlezers en toetsenbord gebruikers.
2. Heading elementeln zijn de elementen die de hierarchie van tektsen in een website bepalen zoals h1, h2 etc. Ze horen op een oplopende volgorde genest te worden.
3. Ik ben zelf niet bang voor cookies, ik accepteer alles en het kan mij eerlijk niet heel veel interesseren waar het heen gaat. Deze blik is niet veranderd.

## Les 30 November

Opdracht over cookies op websites:
<img src="readme-images/Cookiesaccept.HEIC">
Opdracht over formulier toevoegen aan website
<img src="readme-images/Formulier.png">

## Proces website update 30 November

Ik vond de achtergrond van mijn website saai dus ik heb in illustrator een lampjesslinger gemaakt, 1 in het geel voor de lightmode en 1 met kleurtjes voor de darkmode.
<img src="readme-images/Lichtjeslicht.png">
<img src="readme-images/Lichtjesdonker.png">

Hierna kreeg ik feedback van een medeleerling over dat de slinger eigenlijk voor de posters moet vallen (want je plakt posters niet op een lichtslinger). Toen ik dit overigens wilde toevoegen viel de slinger te veel over de posters heen, ik heb dus de positie van de posters eenigszins aangepast.
<img src="readme-images/Posterwissel.png">

## Proces website update 29 November

Ik ben verder gegaan met het werken aan mijn website in VS code - vandaag vooral gefocused op het maken van een light en dark theme. Ik heb hiervoor ChatGPT, Google en vooral de light en dark theme practicum gebruikt. Ik heb een drie buttons gebruikt om te kunnen switchen tussen auto, dark en light en vervolgens de achtergrond kleur en posters hierop aangepast. Alle posters zijn zowel in light theme als in dark theme gemaakt.

Dark theme:
<img src="readme-images/Donker.png">
Light theme:
<img src="readme-images/Licht.png">

Ook ben ik verder gegaan met het uiteindelijke design voor de pop-up bedenken. Ik heb hiervoor een heel snel idee in illustrator gemaakt.
<img src="readme-images/Licht.png">

## Proces website update 27 November

Voor mijn website ben ik begonnen met de basics waarin ik de posters heb gepositioneerd boven een bed, ook heb ik het bed zelf al neergezet en een zwarte achtergrond toegevoegd. Ik ben nu aan het werken in Dark-theme maar ik hou ook rekening met light theme.

De posters heb ik zelf gemaakt, het zijn geen lastige designs, maar ik vond het zelf fijner, omdat ik hierdoor rekening kan houden met light en dark theme. Ook kan ik zelf ervoor zorgen dat de posters bij elkaar passen. Ik heb alle posters gemaakt in Illustrator.

Ik heb tijdens het maken van de website als eerste de poster gepositioneerd zonder de posters zelf al toe te voegen, dat vond ik een makkelijker overzicht, later heb ik de posters gemaakt en toen in mijn website geplaatst.
Dit was Voor het toevoegen van de posters:
<img src="readme-images/Webbasis.png">

Tot nu toe ziet mijn website er zo uit:
<img src="readme-images/Webposters.png">

Voor de volgende stap wil ik een pop-up toevoegen, maar dit lijkt nog erg lastig. Ik ga eerst de pop-up proberen te designen in Figma.

## 27 November - Les

### Retrospect

Zelf Evaluatie - We hebben in de les geevalueerd op ons proces tot nu toe, dat is hieronder beschreven
<img src="readme-images/Zelfreflectie.HEIC">

We hebben een aantal tekeningen beoordeeld gebaseerd op hoe goed ze passen bij de opdracht. Wij hebben de onderstaande beoordeling gemaakt, we hebben hierin gekeken in welke tekeningen goed gebruik gemaakt wordt van metaforen, hoeveel tekst ze hebben (niet te veel, niet te weinig) en ook een beetje op tekenskills.
<img src="readme-images/Team.HEIC">

Hierna heb ik een aantal scribbels veranderd in vogels, voorwerpen getekend met basisvormen en een grafiek gemaakt van hoe mijn proces tot nu toe is verlopen.
<img src="readme-images/vogels.HEIC">
<img src="readme-images/Grafiek.HEIC">

Als laatste heb ik mijn eigen tekening van een metafoor gemaakt. Ik heb een hele zwakke pokemon, die al op zijn laatste leven zit getekend, hij zit in een battle tegen een zeer sterke legendary pokemon die nog helemaal gezond is. Oftewel - Ik heb het gevoel alsof ik vecht tegen iets wat veel sterker is dan ik.
<img src="readme-images/Pokemon.HEIC">

## Checkout 25 November:

1. Gedaan met Nyo
2. Met een grid kan je objecten gestructureerd neerzetten, op de juiste rij of kolom, hierdoor wordt het net. Met ruimte ertussen daarentegen kan je een bewegender beeld creeeren.
3. proximity - posters juist positioneren bij elkaar.

## Practicum: everything images

Oefening 1:
<img src="readme-images/Fotopracticum.png">
Ik heb geleerd om fotos netter neer te zetten en ze te animeren.
Oefening 2:
<img src="readme-images/Fotopracticum2.png">
Ik heb geleerd om gifjes voor een tekst te zetten.

Meer uitgewerktere schetsen
<img src="readme-images/meerschetsen.png">

## Practicum grid + media queries

oefening 1:
<img src="readme-images/Dolore.png">
oefening 2:
<img src="readme-images/nemo.png">
oefening 3:
<img src="readme-images/vissen.png">

## Checkout 20 november

1. De visual research gebruiken we om abstracte vormen of eigenschappen voor een website te vinden vanuit een sfeerwoord of een onderwerp, waardoor we op een creatieve manier de website vorm kunnen geven.
2. Mijn garden gaat over mijn favoriete muziek en de concerten waar ik heen ga, met een focus op het rock/pop-punk aspect, maar ook met ruimte voor andere genres. Ik wil dit gaan doen met beelden en teksten.
3. Ik zou vooral het idee van de posters uit willen werken zolang dit haalbaar is, ik vind het goed passen en het lijkt me leuk om aan te werken.

## Practicum: kleuren en gradients:

Opdracht 1: de zes gradients
<img src="readme-images/opdracht1.png">
Opdracht 2: vlaggen namaken
<img src="readme-images/vlaggen.png">

Mobile-first schetsen
<img src="readme-images/Schetsen.png">

Mini styleguide
<img src="readme-images/MiniStyleGuide.png">

Ik heb deze opdrachten gemaakt met code
Tekst aanpassen in code
<img src="readme-images/letter.png">
Website uitproberen
<img src="readme-images/kitties.png">
In codepen uitproberen met verschillende plaatjes namaken
<img src="readme-images/good.png">
<img src="readme-images/yougogirl.png">
<img src="readme-images/neon.png">

## Practicum licht&donker

Hardlopers in donker, licht, groot en klein
<img src="readme-images/code.png">
Donker en licht thema
<img src="readme-images/light.png">
<img src="readme-images/dark.png">
website light en dark maken
<img src="readme-images/kat.png">

Visual research
<img src="readme-images/concert.png">
Woorden die bij de foto passen: Scherp, zwart-wit, druk

Verzameling fotos met de juiste vibe
<img src="readme-images/foto.png">
dingen die ik kan meenemen in mijn tuintje; Felle kleuren (lampen), Scherpe vormen, felle gradients, veel lagen en veel details, dikke lijnen en grote letters.

Abstracte vertaling
<img src="readme-images/Posters.png">
Ik zie in deze posters voornamelijk felle kleuren en scherpe vormen terug, maar ook dikke zwarte lijnen en details en felle gradients zijn hier terug te vinden.

Uitgangspunten voor schetsen
<img src="readme-images/Keuzeposters.png">

- De scherpe zwarte lijnen doen me denken aan elektrische gitaren, de felle kleuren en gradients aan de felle lampen bij concerten, maar ook aan al bestaande posters van rock/punk bands.
- Ik zie eigenschappen als dikke letters, rechte lijnen, veel gradients en felle kleuren.

## Checkout 8 November

1. Een source hosting platform is een hosting provider om jouw website op het internet te publiceren. Ik gebruik hiervoor GitHub.
2. Ik heb gekozen voor de domeinnaam liannehoekstra.nl. Ik heb deze gekoppeld via de DNS instellingen.
3. Ik koppel mijn repository aan VS Code, hierdoor slaan aanpassingen gelijk op op GitHub, en als dit ververst staat het dus ook gelijk op mijn website, omdat mijn domein is gekoppeld aan mijn repository.
