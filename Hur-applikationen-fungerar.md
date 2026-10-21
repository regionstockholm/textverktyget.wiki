# Hur applikationen fungerar

## Från underlag till färdig text

1. Användaren lämnar ett underlag och väljer uppgift och eventuell målgrupp.
2. Servern kontrollerar texten, åtkomsten och att uppgiften är aktiv.
3. En giltig bearbetningsförfrågan textloggas före AI-bearbetningen.
4. Jobbet får plats i en kö. Det använder en ögonblicksbild av AI-inställningarna.
5. Verktyget skapar ett omskrivningsutkast om det är aktiverat för uppgiften.
6. AI-modellen skriver resultatet utifrån hela originaltexten och instruktionerna.
7. Om kvalitetsgranskning är aktiv granskas resultatet. Vid behov försöker
   verktyget rätta det och granskar den rättade texten på nytt.
8. Resultat och granskningsstatus visas för användaren.

Alla uppgifter använder samma grundflöde. Uppgiftens instruktioner styr språk,
format och omfång. Det finns inte separata kodflöden för lättläst, punktlistor
eller sammanfattningar.

## Instruktionerna som styr resultatet

En prompt är en instruktion till AI-modellen. Verktyget kombinerar bland annat:

- gemensamma klarspråksregler,
- roll och avsändarens intention,
- uppgiftens instruktioner,
- målgruppens behov och valda tillägg,
- ordlista och instruktioner för hur den ska användas.

Grundinnehållet finns i `config/default-config.json`. Efter installationen
hanteras sparade ändringar i databasen via adminpanelen. Befintliga anpassade
promptar ersätts inte automatiskt när nya standardpromptar följer med en uppdatering.

## Dokument och webbsidor

- Bifogade filer ersätter textfältet som underlag. Alla bifogade filer ingår.
  Om någon fil är tom eller inte kan läsas stoppas hela bearbetningen.
- UTF-8-textfiler bevaras utan omskrivning vid import. DOCX, XLSX, PPTX och PDF
  ger extraherad maskinläsbar text. Bilder, skannade sidor och vissa dokumentdelar
  kan saknas. Därför måste användaren bekräfta en varning före användning.
- DOC, XLS, PPT och RTF stöds inte av den befintliga läsaren. Konvertera först.
- Webbinläsningen hämtar statisk HTML och väljer sidans huvudinnehåll. Den kör
  inte sidans JavaScript. Navigation, sidfot och sidospalter filtreras bort.
  Region Stockholms webbplats har särskilda urvalsregler.
- Hela den importerade texten används, men den är inte nödvändigtvis hela
  webbsidan eller allt synligt innehåll i ett dokument. Kontrollera underlaget.

Filgränsen är normalt 50 MiB per fil och kan ändras till 1–100 MiB i adminpanelen.
Webbläsaren läser in gränsen från servern vid omladdning.

## Långa underlag och omskrivningsutkast

En modell har ett begränsat utrymme för instruktioner, underlag och svar. Det
kallas kontextfönster och mäts i tokens, ungefär delar av ord.

När omskrivningsutkast är aktivt analyseras hela underlaget före dispositionen.
Om det behövs delas analysen upp och sammanställs till ett gemensamt utkast.
`textProcessing.maxChunks` begränsar antalet analysdelar, normalt till 100.
Överskrids gränsen stoppas jobbet i stället för att delar hoppas över.
Ett misslyckat eller tomt utkast stoppar också bearbetningen.

Sluttexten skrivs i ett gemensamt anrop med hela originaltexten, utkastet och
uppgiftsinstruktionerna. Även granskning och rättning får hela relevanta
underlaget. Om ett anrop blir för stort avbryts det; texten kapas inte för att
passa. Välj en modell med större kontext eller ett kortare underlag.

## Så ska granskningsstatus läsas

| API-värde | Betydelse |
| --- | --- |
| `passed` | Granskningen har godkänt resultatet enligt inställningarna. |
| `rejected` | Resultatet är fortfarande underkänt efter tillåtna försök. |
| `failed` | Granskningen kunde inte slutföras på ett tillförlitligt sätt. |
| `disabled` | Granskningen var avstängd. |

Endast `passed` visas som godkänt. Övriga statusar ska inte tolkas som godkända,
även om en text eller poäng finns i svaret. Tekniska fel, blockerade svar och
ofullständiga modellsvar kan inte ge godkänd status.

Kontrollerna kan upptäcka tekniska fel och säkerställa vilket underlag som
skickas. De bevisar inte att modellen har uppmärksammat varje sakuppgift.

## Teknisk översikt

- `src/server.ts` och `src/server/startup.ts` startar appen och bakgrundstjänsterna.
- `src/server/app.ts` sätter bland annat proxy- och sessionsbeteende.
- `src/server/routes.ts` monterar sidor, autentisering och API-rutter.
- `src/routes/api/summarize-route.ts` validerar, loggar och köar bearbetningen.
- `src/config/ai/summarize-handler.ts` samordnar AI-flödet.
- `src/services/summarize/progress-tracker.ts` håller förloppsstatus i processminnet.
- `prisma/schema.prisma` och migrationerna beskriver databasens tabeller.

Klienten kan följa jobbet med vanlig statusfråga eller en SSE-anslutning, där
servern skickar status löpande. Processminnet delas inte mellan appinstanser.
Se [API-referens](API-referens) och [driftguiden](Drift-och-driftsättning).
