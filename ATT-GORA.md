# Att göra

Öppna punkter för boken. Inaktuella hänvisningar mellan kapitel står i [INAKTUELLA-HANVISNINGAR.md](INAKTUELLA-HANVISNINGAR.md). Stryk en punkt när den är åtgärdad.

## Före nästa kursstart, webbteknik 2

- **Kontrollera i en riktig webbläsare.** Lösningarna är testkörda med Node.js och jsdom, men följande går inte att testa där:
  - övning 1.6: Chromes spärr mot inklistring i konsolen (`allow pasting`);
  - övning 1.5, 4.4 och 11.3: felmeddelandenas exakta formulering i Firefox och Safari;
  - övning 6.7: vad *Visa sidkälla* visar för en sida som öppnats direkt från filsystemet;
  - övning 6.10 fråga 3: att `#facit { display: block; }` vinner över `hidden`;
  - övning 15.1: utskriften för Skift och mellanslag, och att `e.shiftKey` är `true` redan i Skift-tangentens egen `keydown`;
  - övning 16.2: att `style.left` utan enhet ignoreras, och hur pricken beter sig med lyssnaren på sig själv;
  - kap. 17: lösningarna är bara spårade för hand. Kör dem, och kontrollera särskilt att ett klick på `<strong>` i en knapp ger det inre elementet som `e.target` (övning 17.3, snutt C), och att ett klick på en avstängd knapp inte når en delegerad lyssnare på rutan runt den (*Bygg vidare på quizet*);
  - kap. 18: lösningarna är bara spårade för hand. Kör dem, och kontrollera särskilt att den andra bollen i *Stanna upp* efter *Rörelse med `setInterval`* beter sig som lösningen säger, och felmeddelandet i övning 18.3 (snutt C).

## Del I

Kap. 1, 2, 4 och 9–18 är slutgranskade mot CLAUDE.md. Kap. 3 och 5–8 är genomgångna och stämmer med dem. Kap. 6 har medvetet tolv övningar.

- **Kap. 5, stegtabellen** för kedjade metoder står i brödtexten. Enligt formatet för minikapitel kunde den flyttas till övningen *Spåra strängarna*. Författaren avgör.
- **Läs Del I i följd** för att se om övergångar och ton håller ihop, särskilt kring minikapitlen.
- **Kärn- och extraövningar.** Varje kapitels övningar ska delas i kärna och extra. En möjlig regel: läsövningarna (förutsäg, spåra, felet, förklara, Parsons) plus en övning som ändrar eller bygger är kärna, resten extra. En kärnövning får aldrig kräva en extraövning. I kap. 18 kan *Bygg vidare på bollen* bli extra.
- **Inlämning 2** bygger på arrayer av objekt, delegering och timers (OUTLINE.md). Övningarna i kap. 17 och 18 undviker medvetet reaktionsspel och quiz med tidsgräns, så att de inte löser inlämningen. Håll det så.
- **Märk avsnitt som bara tillämpar.** Avsnitt som inte tar upp något nytt utan visar hur det redan förklarade används tillsammans kunde märkas, till exempel med en etikett *Tillämpning* vid rubriken. Då ser studenten vilka avsnitt som lär ut något och vilka som övar. Exempel är *Lagvalet* (kap. 9), *Anmälan* (kap. 14), *Quizknapparna* (kap. 17), och *Rörelse med `setInterval`* och *Nedräkningen* (kap. 18). Det kan göras med en klass på rubriken (`## Nedräkningen {.tillampning}`) och CSS, eller med ett Lua-filter som i `filters/number-exercises.lua`, så att etiketten syns både i HTML och PDF. Bestäm formen och för in regeln i CLAUDE.md (*Practical examples*, *A worked example*) innan avsnitten märks.
- **En ordlista svenska–engelska** (PEDAGOGIK §6) saknas. Felmeddelanden och MDN är på engelska (*call, argument, return value, method* …).
- **Ett projektkapitel sist i Del I** med förslag på små projekt att öva på, för den som vill ha mer. Varje projekt anger vilka kapitel det förutsätter.
- **Del I-sammanfattningen** är bara en kort text. Den kunde bli ett repetitionskapitel med blandade övningar från hela Del I (PEDAGOGIK §8).

### Idéer för nästa upplaga

Förslag, inga beslut.

- **Kap. 7, konsolen som verktyg.** Skriptets funktioner nås från konsolen. En övning kunde låta studenten anropa sina funktioner där med olika argument, som ett sätt att testa dem.
- **Kap. 10, truthy och falsy som eget avsnitt** i stället för *Bra att veta*-rutan. Studenterna möter `if (namn)` och `if (!namn)` i andras kod, så de ska kunna läsa det, även om boken skriver ut frågan (`namn === ""`) så länge värdet är en sträng från `.value`. Avsnittet tar upp vilka värden som är falsy, fällan att `0` är falsy (`if (!poäng)` underkänner 0 poäng) och att `" "` och `"0"` är truthy (så `trim()` behövs ändå), med en *Stanna upp*-fråga och en läsövning. I Del II, där `null` och `undefined` dyker upp (`getAttribute`, `localStorage`), kan kortformen användas och `??` introduceras.
- **Flyttal.** Del I tar inte upp att `0.1 + 0.2` ger `0.30000000000000004`. Kommer det upp i en övning behöver lösningen förklara det.

## Del II: vecka 1 och 2

Kapitlen för Webbteknik 3 och deras veckor står i OUTLINE.md (*Kapitlen i Del II*). Konventionerna för Del II står i CLAUDE.md. Kursen startar 18 januari 2027. Git läses i Pro Git VT27, så inget Git-kapitel skrivs nu. Gå igenom laboration 1a, 2a och 2b på kurssidan innan respektive kapitel skrivs, så att boken förbereder för dem utan att lösa dem: välj andra sammanhang än laborationernas (inte matematikfunktioner som i 1a, inte butiken i 2b).

1. **Moduler** (`kap-moduler.qmd`, vecka 1).
   - Ny öppning enligt mallen i stället för scenariot *En fil som växer*.
   - Nytt avsnitt om `<script src>` före `type="module"`: Del I har aldrig använt en separat skriptfil.
   - Vad en modul ändrar: eget scope, körs en gång, väntar tills sidan är inläst (behöver inte stå sist i `<body>`). Fallgropen att funktionerna inte längre nås från konsolen, som studenterna vant sig vid i Del I.
   - Live Server och varför `file://` inte fungerar. Laboration 1a låter studenten förutsäga felet, så kapitlet förklarar orsaken utan att återge just den uppgiften.
   - Namngivna exporter och `import` med `./` och `.js`, default-export, båda på samma rad, `as` och `* as`.
   - Felmeddelandena: glömd `.js` (404), glömt `type="module"`, import av ett namn som inte exporteras, CORS-felet för `file://`.
   - Bytet till engelska namn: ett kort stycke om varför (konventionen, MDN, andras kod).
   - Korta eller flytta till *Bra att veta*: re-export, cirkulära beroenden, katalogstrukturen, principen om ett enda ansvar. Strikt läge förklaras i en mening på plats (se INAKTUELLA-HANVISNINGAR.md).
2. **Skapa och ta bort element** (`kap-skapa-element.qmd`, vecka 2).
   - Ett kort avsnitt om DOM-trädet (förälder, barn, syskon) flyttar hit från `kap-dom-traversering.qmd`, eftersom `append`, `before` och `after` behöver orden.
   - Regeln för data (CLAUDE.md, *Data in the DOM*): data sätts aldrig in i en HTML-sträng. En struktur kan byggas med `createElement` eller med `innerHTML` och en HTML-sträng som står i koden, och datan läggs sedan in med `textContent` i elementen i den. `innerHTML = ""` tömmer ett element. Bygger på säkerhetsvarningen i kap. 6. Båda sätten att bygga tas upp, och kapitlet visar när det ena är enklare än det andra.
   - Huvudlinjen: `createElement` (elementet finns men syns inte förrän det läggs till), `append`, `prepend`, `before`, `after`, att ett element bara kan finnas på ett ställe (att lägga till det igen flyttar det), `remove`, en funktion som bygger och returnerar ett element, att rita ut en array av objekt med `for...of` och tömma först. Laboration 2c och uppgift 1 bygger på de två sista.
   - Stryk eller flytta till *Bra att veta*: `innerHTML +=` (tar bort lyssnarna; blir en felet-övning i stället), `cloneNode`, `replaceWith`, `appendChild`/`removeChild`, `Array.from` med sortering. Rutan om `submit` och `preventDefault` flyttar till formulärkapitlet. Övningen *Produktfilter* kräver `filter` (vecka 6) och stryks.
   - `insertAdjacentHTML` får stå kvar om det behövs för att lägga en egen HTML-struktur på en viss plats, med samma regel för data.
   - Laboration 2a säger att `innerHTML` bara används för HTML som du själv skrivit i koden. Det stämmer med regeln, men laborationen visar bara `createElement`. Kontrollera att boken och laborationen inte verkar säga emot varandra.
   - Felet-övningar: ett element som skapas utanför loopen (bara ett element flyttas runt), ett glömt `append`, `innerHTML +=` som tar bort lyssnare.
3. **DOM-trädet** (`kap-dom-traversering.qmd`, vecka 2).
   - `parentElement`, `children`, första och sista barnet, syskon och `null` vid ändarna; varianterna utan *Element* i en mening; `querySelector` på ett element.
   - `closest` (börjar med elementet självt, letar bara uppåt, ger `null`), `dataset` (alltid strängar, camelCase, att skriva skapar attributet, attributselektorer i CSS).
   - Delegering med `e.target.closest(…)` som bygger på kap. 17, och delegering för element som skapats med kod.
   - Stryk eller korta: rutan om HTMLCollection och NodeList, *Navigera en hel syskonlista*, *Välja rätt verktyg*, ett av de två praktiska exemplen.
4. **Efteråt:** peka läsanvisningarna för vecka 1–2 i kurssidans `schedule.json` på bokens kapitel i stället för MDN och javascript.info (Pro Git står kvar), och kontrollera att laborationerna och boken använder samma ord (förälder, barn, syskon) och samma regel för `innerHTML`.

## Del II: senare veckor och Del III

- **`kap-animationer.qmd`** kommer troligen inte med i första upplagan. Kapitlet är inte granskat mot mallen. Tas det bort, ta bort det ur kapitellistan i `_quarto.yml`.
- **`kap-handelser-djupet.qmd` upplöses.** Bubbling och delegering finns i kap. 17. `preventDefault` flyttar till formulärkapitlet och `removeEventListener` blir en *Bra att veta*-ruta. Ta bort kapitlet ur `_quarto.yml` när det är gjort.
- **`kap-objekt.qmd` delas upp.** Dataavsnitten (nästlade objekt, hakparentesnotation, *Cannot read properties of undefined*, referenser) blir *Objekt som data* (vecka 3), tillsammans med `?.`, `??` och `map`. *Egna metoder* med `this` flyttar till *Klasser* (vecka 5). Vid omskrivningen gäller också de gamla anmärkningarna: rubriken *Ett löst exempel: kiosken* ska bli bara *Kiosken*; i *Vad säger felet?* är snutt B (`pong`) ett stavfel och A (`lag[2]`) upprepar kap. 14; *Egna sidor* ska ge stegen på plats i kortform.
- **Delarnas namn** (*Interaktiva webbsidor*, *Datadrivna webbsidor*, *Fördjupning*) är arbetsnamn. Bestäm dem innan boken publiceras för kursen.
- **`kap-arv.qmd`, rad 692, 697, 719 och 724:** `if`-satser utan klamrar, mot bokens egen rekommendation. Rätta när kapitlet går upp i *Klasser*.

## Kurssidan för Webbteknik 3

Kurssidan (repot `coursesite`, monterat i `/workspaces/coursesite`) och boken uppdateras parallellt. Veckoplanen bestäms av kurssidans `public/schedule.json` (se OUTLINE.md). Öppna punkter för laborationerna och kurssidan står i kurssidans `ATT-GORA.md`.

## Material som väntar på ett kapitel

Det här togs bort ur Del I och ska tas upp om och när kapitlet skrivs. Ingen del av boken använder det i dag.

- ***Formulär och validering*** (Del II, Webbteknik 3), flyttat ur Del I i november 2026:
  - händelserna `input` och `change`, `<select>` och kryssrutor med `checked`. Avsnitten finns i `kap09-handelser.qmd` i commit `138d256`;
  - övningarna *Spegla texten* (`kap09-handelser.qmd`) och *Live-sökning* (`kap17-manga-element.qmd`), med lösningar, i samma commit;
  - att `.value` läses i `keydown` innan det nya tecknet har kommit in i fältet, om formulärkapitlet tar upp tangenter i textfält;
  - övningen *Teckenräknare* från gamla kap. 7 (före delningen i minikapitel).

- ***Funktioner på djupet*** (Del III):
  - funktionsuttryck (`const f = function (…) { … }`) och skillnaden i hoisting mot deklarationer;
  - standardvärden för parametrar (förklaras redan i en mening i `kap-oop.qmd`);
  - att en metod skriven som pilfunktion saknar eget `this` (kapitlet *Objekt* säger det i en mening; flyttar med metoderna till *Klasser*).
- ***Felhantering och robusthet***, eller fetch- och API-kapitlen:
  - kortslutning, att `&&` och `||` returnerar operander, och `värde || standard` med fallgropen `0 || 10`;
  - `??` och `?.` tas upp i *Objekt som data* (Webbteknik 3, vecka 3). Kortslutningen ovan kan jämföras med `??` där;
  - `delete` och operatorn `in`, om de behövs.
- **`Date` och klockan** (se OUTLINE.md, *Öppna frågor*): rutan om `Date`-objektet, klockan med `getHours()` och `padStart`, och övningarna *Fördröjd hälsning*, *Digital klocka* (med stoppur) och *Nedräkning med input*. Allt finns i `kap-tid-animationer.qmd` i commit `6b9bfb8`.
- **Finns inte i Del I:** `switch`, `do...while` och nästlade loopar. Om ett senare kapitel behöver dem förklaras de där.
