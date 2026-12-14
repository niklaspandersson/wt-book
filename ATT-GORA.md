# Att göra

Öppna punkter för boken. Inaktuella hänvisningar mellan kapitel står i [INAKTUELLA-HANVISNINGAR.md](INAKTUELLA-HANVISNINGAR.md). Stryk en punkt när den är åtgärdad.

## Före kursstart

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

Kap. 1, 2, 4 och 9–18 är slutgranskade mot CLAUDE.md.

- **Slutgranska kap. 3, 5, 6, 7 och 8** på samma sätt som de övriga. Kontrollera särskilt:
  - kapitelinledningen: lead, motiverande exempel och definition (kap. 5–8; minikapitlen har bara lead och definition);
  - att övningssidan bara innehåller det exemplen behöver (kap. 6 och 7);
  - att all kod kan växa i ett `<script>` utan att tömmas, och skriver ut med `console.log` i stället för ett ensamt uttryck som `lag;`;
  - att mängden kod i övningarna stämmer med grannkapitlen (nya rader i lösningarna: kap. 9 ≈ 20, kap. 10 ≈ 40, kap. 11 ≈ 50, kap. 13 ≈ 40, kap. 14 ≈ 50, kap. 17 ≈ 60, kap. 18 ≈ 55);
  - att det inte är fler övningar än att studenten kan göra alla;
  - kap. 5: stegtabellen för kedjade metoder står i brödtexten. Enligt formatet för minikapitel kunde den flyttas till övningen *Spåra strängarna*. Författaren avgör.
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

## Del II–III

- **`kap-animationer.qmd`** kommer troligen inte med i första upplagan. Kapitlet är inte granskat mot mallen. Tas det bort hänvisar fortfarande `del1-sammanfattning.qmd` (rad 13) och kapitellistan i `_quarto.yml` till det.
- **`kap-handelser-djupet.qmd`** överlappar kap. 17: bubbling och delegering förklaras redan i Del I. Kapitlet behöver bara propageringens faser, `preventDefault` och `removeEventListener`.
- **`kap-objekt.qmd`** följer inte mallen fullt ut:
  - rubriken *Ett löst exempel: kiosken* ska bli bara *Kiosken*, och hänvisningen till den i övningarna ändras;
  - i *Vad säger felet?* är snutt B (`pong`) ett stavfel, och A (`lag[2]` utanför arrayen) upprepar kap. 14. Byt mot fel som hör till objekt;
  - avsnittet *Egna sidor* ska ge stegen på plats i kortform (som kap. 14 och 17) i stället för att hänvisa till kap. 9.
- **`kap-arv.qmd`, rad 692, 697, 719 och 724:** `if`-satser utan klamrar, mot bokens egen rekommendation.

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
  - att en metod skriven som pilfunktion saknar eget `this` (kapitlet *Objekt* säger det i en mening).
- ***Felhantering och robusthet***, eller fetch- och API-kapitlen:
  - kortslutning, att `&&` och `||` returnerar operander, och `värde || standard` med fallgropen `0 || 10`;
  - `??` och `?.`, som löser samma problem utan fallgropen;
  - `delete` och operatorn `in`, om de behövs.
- **`Date` och klockan** (se OUTLINE.md, *Öppna frågor*): rutan om `Date`-objektet, klockan med `getHours()` och `padStart`, och övningarna *Fördröjd hälsning*, *Digital klocka* (med stoppur) och *Nedräkning med input*. Allt finns i `kap-tid-animationer.qmd` i commit `6b9bfb8`.
- **Finns inte i Del I:** `switch`, `do...while` och nästlade loopar. Om ett senare kapitel behöver dem förklaras de där.
