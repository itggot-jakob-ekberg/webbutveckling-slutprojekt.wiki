Welcome to the webbutveckling-slutprojekt wiki!

#2019-06-02

Lagt till en review section med annat font och har använt av olika sätt att ändra på den,
Ändrat majoriteten av alla divs till mer relevanta semantiska html taggar,
Gjort en minified version av min css main.min.css och länkat den i alla html sidor för bättre optimering

# 2019-05-11

## Vad har du gjort?
Ändrade så att activate inte har en width eller top 86px längre, utan satte dem på menubox från början istället då de gjorde så att transition på menyn inte fungerade. Den blev mindre i både width och ändrade position vilket var något som jag inte ville att man skulle se. Bara att menyn skulle åka upp och ner med en transition på.

Lade till display: flex; och  align-items: flex-end; på fronbox då collapsebox som låg inne i den men med height 0 expanderades från ovansidan inte undersidan så som jag ville det. Jag försökte först göra det med position rellative och bottom 0 då jag tänkte att position relative utgår ifrån lådan elementet ligger i, men det gjorde inget så det funkade inte. 

Ändrade så att collapsebox hade 100% width från början då det gjorde att man inte kunde animera height på vägen ut. Alltså efter man slutade hover. Detta gjorde att jag bara fick animation på när collapsebox åkte upp, men inte när den åkte ner. 

Ändrade på skissen av projects.html till desktop då jag tyckte det såg konstigt ut att ha trailern längst upp och valde därför istället att byta platts på dem. Detta tyckte jag blev mycket bättre då bilderna och texten tar mer fokus. 

Tog bort den temporära videon och bytte ut mot ett medelande om att trailern är påväg. Detta var pga jag inte hunnit göra själva videon för trailern ännu men att man fortfarande förstår vart den ska ligga i layouten.

Har photoshoppat alla bilder och lag in nya. Har använt mig av lagermaskar + duplicerat lager för att ha kvar orginal bilden. Detta var för att redigera bilderna icke destruktivt så att om jag ville ändra något senare så kan jag enkelt gå tillbaks från där jag började. Har gjort mobile och desktop versioner av alla bilder, förutom några. Då dessa bilder ska vara samma på mobile och desktop. Detta är för att de blir mindre i förhållande till resten på dekstop, och på mobile så är de större förhållande till resten, vilket var något som jag hade i min skiss.


## Vad gick bra?
Mycket.

## Vad gick dåligt?
Bild redigeringen gick bra men det tog väldigt långt tid. 


# 2019-05-11

## Vad har du gjort?
Lagt till deskonly, en klass som bara har display none på mobile och display initial på desktop så jag undviker redundant kod med att skriva det överallt där jag bara ska ha ett element på desktop.
Samt en mobileonly klass som gör samma sak fast är istället display: initial på mobile och display none på desktop.

då mobil sidorna alltid behövdes scrollas på så behövde jag aldrig tänka på om de var för små. Det blev dock ett problem då desktop. Contact sidan täckte inte hela height men detta löste jag världigt enkelt med att sätta min-height till 100vh, detta gjorde att om en sida inte är helt uppfylld fylls den fortfarande ut med bakgrunden så det inte bara är vitt där istället.

Fixat layout för desktop versionen av Contact.html. Nu när jag hade deskonly och mobileonly klasserna så gick det väldigt mycket snabbare då mobile sidan hade kvar frontbox bilden längst upp men desktop inte skulle ha det. Desktop sidan skulle också ha mer seperators vilket lätt gick att fixa pga mina nya klasser. Blev nästan helt klar med Team.html också men måste fortfarande lägga alla seperators i linje med bilden brevid och se till så att texten alltid stannar innanför och inte sträcker sig längre än den ska.

## Vad gick bra?
Layout gick bra att göra nu med nya klasserna och att jag redan hade fixat sidebar(som förut var headern) gjorde att det inte var lika mycket jobb.

## Vad gick dåligt?
Hittade inte så många bra metoder för att lösa problemet när sidan blev för liten, men som sagt fixade jag det men min-height 100 vh

# 2019-05-10

## Vad har du gjort?
Började på desktop version av index.html. Fixade layout för hela sidan. Vissa element som tex loggan hade jag tänkt att bara ha på desktop och valde därför att använda display none på mobil medans jag har display initial på desktop. På det sättet kommer det inte påverka layouts på mobil versionen men sammtidigt göra att man kan lägga till element till desktop sidan. 

## Vad gick bra?
Det mesta gick bra tillslut

## Vad gick dåligt?
Var väldigt trött så många saker gick inte som jag ville det och sen när jag märkte vad felet var så kände jag mig bara dum. Det kunde vara saker som att jag hade satt en height istället för en width osv. Men jag löste allt tillslut.

Headern som nu blev en sidebar på desktop var lite svår att göra då det var mycket som gick fel. Sakerna lade sig inte riktigt så som jag trodde men löste det med att sätta en grid i menubox som nu ligger på hela header istället. Detta gjorde det lättare att placera allt korrekt.


# 2019-05-09

## Vad har du gjort?
Jag har gjort klart sissta sidan, Projects.html. Just nu har jag lagt till en temporär youtube länk där jag sen hade tänkt att ha en trailer. Jag har lagt till ett roterande bild album med två knappar för att byta bild åt höger eller vänster. Det är ett domscript som använder sig av olika index för att rotera vilka element som har display= none eller display =block (alltså default värdet). Detta gör att det bara visas en bild i taget och byter vilken bild som visas när man trycker på en av pilarna. Jag lade till div klasser med classen mySlides då de var dem som användes i dom scriptet, men i exemplet som jag hittade scriptet använde dem img klasser. Jag valde att inte ha img klasser då jag vet att när man sedan ska göra sidan till desktop så är det svårt att byta bilden till en anna störra bild. Det går såklart att använda samma bild men för optimerings skull är det bättre att ha en mindre bild till mobile. Jag tog också bort alla saker som hade att göra med en stylesheet som dom använde då jag inte hade tänkt att använda det och istället bestämma själv hur mina vänster och höger knappar ska se ut.

## Vad gick bra?
att lägga till domscriptet och anpassa det till min layout och min sida.

## Vad gick dåligt?

När jag lade in den temporära videon så var den för stor för sidan. Men det gick lätt att ändra då det finns width och height som man kan ändra i raden html som man får när man tar en embedded youtube länk. Då jag ville ändra width på videon tog jag det första värdet delat på 320 vilket var width som jag ville ha den som, och då fick man en förändrings faktor. Den använde jag för att multiplicera med höjden för att sedan kunna ha kvar samma spect ratio, så att man inte får svarta "bars" på Youtube videon om man inte är fullscreen.
Jag hade först tänkt att göra det roterande bild albummet i css med keyframes, men då jag visste att man kunde göra det lättare med javascript, eftersom jag inte riktigt visste hur keyframes fungerade, valde jag att lösa det på det sättet istället.

# 2019-05-07

## Vad har du gjort?
Jag lade till en text class för att ta bort reduntant kod. Jag behövde i CSS alltid byta font och färg på all text som jag gjorde, men nu använder jag istället en class som har color:white och font-family: 'Catamaran', sans-serif; vilket betyder att varje gånga jag gör en ny text någonstans behöver jag bara bestämma text storlek och text weight, om jag inte har använt dem tidigare. Jag gjorde klart skissen så Desktop är helt klar nu också. Gjort klart både Contact och Team sidorna.
Båda dessa sidorna var inte speciellt svåra att skapa då allt jag behövde göra var att skapa layouten jag ville ha med hjälp av grid och grid-areas. Däremot behöver jag fortfarande lägga till bilder i de olika div classerna som behöver bilder då de flesta är bara temporära.

## Vad gick bra?
Det mesta gick bra.

## Vad gick dåligt?
inget gick dåligt.

# 2019-05-04

## Vad har du gjort?
Jag lade till en txt på hur jag vill att animationerna ska se ut. Den ligger i misc med min xd prototyp. Gjorde så att när man hoverar över en av de tre rutorna på frammsidan så kommer det up ett svart genomskinligt lager med lite text och en "read more" knapp som är en <a> tagg som ska länka till en annan sida.

## Vad gick bra?
Jag gjorde en Javascript funktion som var som en hover men den istället agerade på ett annat element. Ex, man hoverar över en låda och då ändras en annan lådas height till 100% så man kan se den. Detta gjorde jag men onmouseenter på försa objektet, och sedan en onmouseleave på lådan som kommer upp framför den första. 

## Vad gick dåligt?
Allt gick bra tills jag märkte att min javascript funktion inte fungerade som den skulle när man hade element inuti den stora svarta genomskinliga lådan som kommer framför den man hoverar över. När man hade pekaren över dessa objekt så räknades det som en onmouseleave och därmed stängdes hela svarta lådan ner och blev height: 0 igen. Jag löste detta med pointer-event:none i css. Men då uppstod ett till problem, då fungerade inte mina länkar längre pga en länk är ett pointer event. Det var då jag sökte upp problemet och hittade att man kunde använda CSS hover för att ändra på ett annat element. Alltså var min javascript funktion helt onödig och sämre än CSS hover metoden då länken fungerade som den skulle på CSS hover metoden men inte på min Javascript.

# 2019-05-03

## Vad har du gjort?
Gjorde klart skiss för mobile. Nu är det bara desktop skisserna kvar.

## Vad gick bra?
Att skissa då jag lyckades hitta en design som jag tyckte om. Det var lite svårt att göra en design som inte var så enfärgig och grå men sammtidigt hålla sig konsekvent med min förra design på första sidan.

## Vad gick dåligt?
inget.

# 2019-05-02

## Vad har du gjort?
Började göra min första sida i html, css och javascript även om jag inte 100% är klar med min skiss. Detta gjorde jag då jag kände att jag inte behövde hjälp med min skiss utan kunde då göra den hemma. Men då jag oftast får problem med css/html var det viktigarre att få möjligheten av att få hjälp ifrån lärare. Jag skapade däremot bara den sidan som jag visste att jag var 100% klar med skiss på, alltså första mobil sidan. Jag har gjort, header, meny knapp som ändras till kryss när man tryckt på den, 3 lådor som inte är helt klara men ska länka till andra sidor, en meny som saknar länkar men har text och layout som jag vill ha den, bytt font till catamaran då den är fin.

## Vad gick bra?
Det flöt på bra genom lektionen för det mesta.

## Vad gick dåligt?
När jag skapade lådan som åker ner när man trycker på meny knappen uppkomm ett problem. Då det var display:flex på min header, som lådan div class menubox ligger i. Detta gjorde att när klassen activate som läggs till .menubox och gjorde height från 0 till 325 lade sig lådan efter min meny knapp, till höger, när jag ville att den skulle sträcka sig hela vägen över skärmen och ligga under hela headern. 
Detta löste jag med genom att sätta position absolute på den istället.


# 2019-04-25

## Vad har du gjort?
Fortsatt på min skiss. Har inte gått så bra dock då jag inte kommit så långt. Har fortfarande tre sidor kvar som jag måste designa. 

## Vad gick bra?
inget

## Vad gick dåligt?
Allt då jag inte hann så långt


# 2019-04-11

## Vad har du gjort?
Jag har bestämt mig på en idee och är nu helt övertygat på vad jag ska göra för något. Jag har bestämt mig för att göra en hemsida till vårt spel. 

## Vad gick bra?
det mesta, jag kom på en bra design idee men jag har inte gjort klart allt ännu. Jag måste fortsätta jobba på mina olika meny designs som jag inte har gjort klart ännu

## Vad gick dåligt?
inte så mycket direkt men jag hann inte så långt på min skiss.

# 2019-04-04

## Vad har du gjort?
Jag har brainstormat idéer och knappast börjat på min skiss. Jag hade tänkt att göra en sida för ett spel som jag skapar, eller någon slags portfolio med saker som jag har gjort (ex bilder, programmerings saker mm.). Jag vill helst göra spel hemsidan men jag är rädd att jag inte kommer ha tillräckligt med innehåll för att sidan ska kännas färdig nog. 

## Vad gick bra?
Jag hittade bra inspiration, men inser att göra liknande sidor kommer bli svårt. 

## Vad gick dåligt?
Kunde inte vara 100% bestämd på en idee
