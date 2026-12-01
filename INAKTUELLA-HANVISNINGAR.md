# Inaktuella hänvisningar

Hänvisningar från ett kapitel till ett annat som inte längre stämmer, efter att det kapitel som hänvisas till har kortats eller gjorts om. Kapitel kortas utan hänsyn till vad andra kapitel hänvisar till. Hänvisningarna rättas i stället när det hänvisande kapitlet ses över. Stryk en punkt när den är åtgärdad.

## Till kapitel 1, *JavaScript och webbläsaren* (`sec-om-javascript`)

- **kap-moduler.qmd, rad 78.** Strikt läge beskrivs som något "som vi kort berört i tidigare kapitel". Det togs bort ur kap. 1, och inget annat kapitel tar upp det. Stryk hänvisningen och förklara strikt läge på plats.

## Till kapitel 14, *Arrayer* (`sec-arrayer`)

Kapitlet slutgranskades i december 2026. `querySelectorAll` och händelser i en loop flyttade till kap. 17 redan tidigare, liksom övningen *Färgväljare med knappar*. Övningen *Live-sökning* är struken ur Del I.

- **kap-dom-traversering.qmd, rad 250 och 373.** "övningen *Färgväljare med knappar* i kapitel [-@sec-arrayer]". Övningen finns i kap. 17. Byt till `sec-manga-element`.
- **kap-skapa-element.qmd, rad 363.** "I kapitel [-@sec-arrayer] såg du att `querySelectorAll` ger en NodeList". Det står i kap. 17. Byt till `sec-manga-element`.
- **kap-objekt.qmd, rad 671.** "Jämför med övningen *Live-sökning* i kapitel [-@sec-arrayer]." Övningen finns inte längre i Del I (se ATT-GORA.md, *Formulär och validering*). Stryk jämförelsen.

## Till kapitel 4, *Att använda funktioner* (`sec-anropa-funktioner`)

Kapitlet kortades i oktober 2026 enligt *Prose density* i CLAUDE.md.

- **kap-objekt.qmd, rad 354.** "I kapitel 3 såg du att en metod är en funktion som ligger i ett objekt. Sedan dess har du anropat många: `"hej".toUpperCase()` …". Stämmer fortfarande, men `toUpperCase` nämns inte längre i kap. 4 (den kommer i kap. 5). Ingen åtgärd krävs om "sedan dess" får stå kvar.

## Till kapitel 7, *Att skriva egna funktioner* (`sec-funktioner`)

Kapitlet kortades i oktober 2026. Avsnittet *Funktioner är värden* (`const kostnad = biljettpris;`, två namn på samma funktion) är borttaget. Det behövs först för callbacks i kap. 9, som redan förklarar att ett namn utan parenteser är funktionen själv.

- **kap-objekt.qmd, rad 200.** "samma sak som du såg med funktioner i kapitel 5, där två namn kunde peka på samma funktion". Exemplet finns inte längre i kap. 7.

## Till kapitel 9, *Händelser* (`sec-handelser`)

Kapitlet gjordes om i oktober 2026. Det presenterar inte längre "de fem stegen" som en numrerad metod. Det lösta exemplet har kvar kommentarerna *hämta, lyssna, läs, bearbeta, visa*, så att studenten känner igen mönstret, men det ska inte framstå som ett recept (se CLAUDE.md, *A worked example*). Avsnittet *Ett mönster för interaktiva sidor* heter nu *Lagnamnet*.

- **kap-objekt.qmd**, en övning: "Skriv de fem stegen som kommentarer först."

Kapitlet gjordes om igen i november 2026 (OUTLINE.md, *Iteration: händelser i Del I*). Avsnitten *Mushändelser* och *Händelserna `input` och `change`* är borttagna, och kapitlet tar bara upp `click`. Hälsningen ("Hej, !") finns inte längre i något kapitel i Del I, och `.value` introduceras kort i kap. 10, *Sant och falskt*. Det lösta exemplet *Lagnamnet* heter nu *Lagvalet* och läser ingen text från ett fält.

- **kap-objekt.qmd, rad 626.** "jämför med *Poängtavlan blir interaktiv* i kapitel [-@sec-handelser]". Övningen är borttagen ur kap. 9. Stryk jämförelsen.

## Till kapitel 10, *Sant och falskt* (`sec-booleska`)

Kapitlet gjordes om i november 2026. Formulärhändelserna och kryssrutorna är borta, och anmälningsformuläret kontrolleras vid klick på *Anmäl*, utan funktionen `uppdatera`.

- **kap-objekt.qmd, rad 442.** "Det är samma upplägg som funktionen `uppdatera` i kapitel [-@sec-booleska]." Funktionen finns inte längre. Stryk jämförelsen.

## Till kapitel 11, *Villkorssatser* (`sec-villkor`)

Övningarna *Temperaturen* och *Quiz med visuell feedback* är borttagna i november 2026, så att kapitlet bara har två övningar under *Egna sidor*.

- **kap17-manga-element.qmd, övningen *Svara med Enter*.** Bygger vidare på studentens lösning till *Quiz med visuell feedback*, som inte finns längre. Ge övningen den HTML och kod den behöver, eller bygg den på en sida från ett befintligt kapitel 11-avsnitt.

## Till Del I som helhet

Kap. 18, *Timers*, lades till i december 2026, så Del I slutar inte längre med kap. 17.

- **kap17-manga-element.qmd, rad 3.** "Det sista kapitlet i Del I handlar om …". Byt till en annan inledning när kapitlet slutgranskas.

## Till *Tid och animationer* (nu `sec-timers` och `sec-animationer`)

Kapitlet delades i december 2026: timers i kap. 18 och resten i *Animationer* i Del II.

- **kap-media.qmd, rad 646–659, 763 och 778.** Använder `setTimeout`, `setInterval` och `clearInterval` utan hänvisning. Stämmer fortfarande, eftersom kap. 18 kommer före. Ingen åtgärd krävs, men en hänvisning till kap. 18 kan läggas till när kapitlet ses över.
