# Inaktuella hänvisningar

Hänvisningar från ett kapitel till ett annat som inte längre stämmer, efter att det kapitel som hänvisas till har kortats eller gjorts om. Kapitel kortas utan hänsyn till vad andra kapitel hänvisar till. Hänvisningarna rättas i stället när det hänvisande kapitlet ses över. Stryk en punkt när den är åtgärdad.

Alla kvarvarande hänvisningar står i kapitel i Del II–III. De flesta gäller Del I.

## `kap-objekt.qmd`

- **Rad 20, 286 och 472.** Kapitlet sägs inleda Del III, nästlade strukturer kommer "i Del II", och moduler kommer "i nästa kapitel". Delarna är omorganiserade efter kurserna: Moduler inleder Del II och kapitlet ligger i Del III i väntan på att gå upp i *Objekt som data*.

- **Rad 200.** "samma sak som du såg med funktioner i kapitel 5, där två namn kunde peka på samma funktion". Exemplet finns inte längre i kap. 7 (`sec-funktioner`).
- **Rad 354.** "I kapitel 3 såg du att en metod är en funktion som ligger i ett objekt. Sedan dess har du anropat många: `"hej".toUpperCase()` …". `toUpperCase` kommer i kap. 5, inte kap. 4 (`sec-anropa-funktioner`). Ingen åtgärd krävs om "sedan dess" får stå kvar.
- **Rad 442.** "Det är samma upplägg som funktionen `uppdatera` i kapitel [-@sec-booleska]." Funktionen finns inte längre i kap. 10. Stryk jämförelsen.
- **Rad 626.** "jämför med *Poängtavlan blir interaktiv* i kapitel [-@sec-handelser]". Övningen finns inte längre i kap. 9. Stryk jämförelsen.
- **Rad 671.** "Jämför med övningen *Live-sökning* i kapitel [-@sec-arrayer]." Övningen finns inte längre i Del I (se ATT-GORA.md, *Formulär och validering*). Stryk jämförelsen.
- **En övning:** "Skriv de fem stegen som kommentarer först." Kap. 9 presenterar inte längre "de fem stegen" som en metod, bara kommentarerna *hämta, lyssna, läs, bearbeta, visa* i det lösta exemplet *Lagvalet* (se CLAUDE.md, *A worked example*).

## `kap-dom-traversering.qmd`

- **Rad 250 och 373.** "övningen *Färgväljare med knappar* i kapitel [-@sec-arrayer]". Övningen finns i kap. 17. Byt till `sec-manga-element`.

## `kap-skapa-element.qmd`

- **Rad 363.** "I kapitel [-@sec-arrayer] såg du att `querySelectorAll` ger en NodeList". Det står i kap. 17. Byt till `sec-manga-element`.

## `kap-moduler.qmd`

- **Rad 78.** Strikt läge beskrivs som något "som vi kort berört i tidigare kapitel". Inget kapitel tar upp det. Stryk hänvisningen och förklara strikt läge på plats.

## `kap-media.qmd`

- **Rad 646–659, 763 och 778.** Använder `setTimeout`, `setInterval` och `clearInterval` utan hänvisning. Stämmer, eftersom kap. 18 kommer före. En hänvisning till `sec-timers` kan läggas till när kapitlet ses över.
