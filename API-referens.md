# API-referens

API:t används av webbgränssnittet och kan även anropas från annan kod.
Rutterna nedan avser den medföljande appen. Det finns inget separat
versionshanterat integrations-API; kontrollera anrop vid uppgradering.

## Åtkomst och svar

- Med `USER_LOGIN_ENABLED=false` kräver `/api` och `/upload` inte användarkonto,
  men de har anropsgränser.
- Med `USER_LOGIN_ENABLED=true` kräver de en giltig användarsession.
  En adminnyckel ersätter inte användarsessionen för dessa rutter.
- Adminrutterna kräver `Authorization: Bearer <ADMIN_API_KEY>` eller en giltig
  separat admincookie. Inloggnings- och utloggningsrutterna hanteras särskilt.
- Webbläsaranrop som ändrar data kontrolleras även för samma ursprung där
  sessionsskyddet används. Använd inte API:t som ett oskyddat API över domängränser.
- Textbearbetning loggas även när den görs direkt via API:t.

Vanliga lyckade JSON-svar har formen `{"success": true, "data": ...}`.
Vanliga fel har `{"success": false, "error": "..."}` och ibland `details`.
Inloggning, hälsosvar, filnedladdningar och SSE har egna svarsformat.

## Sidor och hälsa

| Metod och sökväg | Funktion |
| --- | --- |
| `GET /` | Verktygets gränssnitt; kräver konto när inloggning är på. |
| `GET /login` | Användarinloggning. |
| `GET /admin-ui` | Adminpanelens inloggning och gränssnitt. |
| `GET /health` | HTTP-hälsa, även med `LOCAL_DEV=true`. Inte ett live-test av AI-tjänsten. |
| `GET /robots.txt` | Instruktioner för sökmotorer, inte åtkomstskydd. |
| `POST /report-violation` | Rapportering av CSP-händelser. |

`GET /api/content` finns som en äldre rutt som läser en källkodsfil. Använd den
inte för nya integrationer; filen följer inte med standardbildens runtime.

## Användarinloggning

Rutterna monteras när `USER_LOGIN_ENABLED=true`:

| Metod och sökväg | Funktion |
| --- | --- |
| `POST /auth/login` | JSON med `username` och `password`. Skapar sessionscookie. |
| `GET /auth/check` | Kontrollerar session; ger 401 utan giltigt konto. |
| `POST /auth/logout` | Avslutar användarsessionen. |

Klienten måste behålla och skicka sessionscookien. Använd HTTPS för publik
inloggning och respektera `Retry-After` vid spärr.

## Bearbetning och kataloger

| Metod och sökväg | Funktion |
| --- | --- |
| `GET /api/tasks` | Aktiva uppgifter och deras nycklar. |
| `GET /api/target-audiences` | Målgrupper ordnade i kategorier. |
| `GET /api/quality-config` | Konfigurerat antal granskningsförsök. |
| `POST /api/summarize` | Textbearbetning och eventuell kvalitetsgranskning. |
| `GET /api/summarize-progress/:processId` | Förloppsstatus för ett jobb. |
| `GET /api/summarize-progress/stream/:processId` | Löpande status som SSE. |
| `POST /api/fetch-web` | Hämtar vald text från en publik webbsida; JSON med `url`. |

### Exempel: bearbeta text

Hämta först `GET /api/tasks` och använd en aktiv uppgifts `key` som `taskKey`.
`din-uppgiftsnyckel` nedan är en platshållare, inte en garanterad standarduppgift.

```json
{
  "text": "Här är den originaltext som ska bearbetas.",
  "taskKey": "din-uppgiftsnyckel",
  "processId": "REQ-eget-unikt-id",
  "targetAudience": "Allmän målgrupp",
  "checkboxContent": [],
  "qualityProcess": true
}
```

`text`, `taskKey` och `checkboxContent` behövs. Skicka gärna en tom lista om inga
tillägg valts. `targetAudience` och `processId` är valfria. Utan giltigt process-ID
skapar servern ett. Använd ett unikt ID för varje jobb om du ska följa status.
Granskning körs normalt; `qualityProcess=false` begär bearbetning utan granskning.

Anropet returnerar resultatet när bearbetningen är klar. Förenklat svar:

```json
{
  "success": true,
  "data": {
    "summary": "Den bearbetade texten.",
    "originalLength": 500,
    "summaryLength": 300,
    "processingTime": 12000,
    "compressionRatio": 2,
    "processId": "REQ-eget-unikt-id",
    "qualityStatus": "passed"
  }
}
```

`processingTime` anges i millisekunder. Granskningsfält som
`qualityEvaluationId`, `qualityAttempts`, `qualityScore`, `needsResubmission`
och `maxQualityAttempts` kan också finnas. Tolka inte `success: true` eller
en poäng som ett kvalitetsgodkännande: läs alltid `qualityStatus`.

| `qualityStatus` | Tolkning |
| --- | --- |
| `passed` | Godkänt av den automatiska granskningen. |
| `rejected` | Underkänt efter tillåtna försök. |
| `failed` | Granskningen misslyckades. |
| `disabled` | Granskningen var avstängd. |

De gamla rutterna `/api/quality/evaluate` och `/api/quality/:id` är borttagna.
Använd inte ett gransknings-ID för att försöka hämta lagrade texter.

### Förloppsstatus

SSE-strömmen skickar `stage`-händelser och heartbeat-kommentarer. Den ska inte
buffras i en mellanliggande proxy. Status finns i app-processens minne och är
inte ett beständigt jobbarkiv. En vanlig statusfråga kan ge 404 om jobbet
inte finns där, till exempel efter omstart.

## Dokumentimport

| Metod och sökväg | Funktion |
| --- | --- |
| `GET /upload/config` | Aktuell filgräns som `maxFileSizeMB`. |
| `POST /upload/process-document` | JSON med `fileName` och `fileData`, där `fileData` är base64-kodade filbytes. |

Base64-värdet ska inte ha något `data:...;base64,`-prefix.
Importen ger text som klienten därefter kan skicka till bearbetning. Kontrollera
importens varningar innan underlaget används. `POST /upload/document` är inte
en tillgänglig multipart-rutt i nuvarande kod.

Tillåtna format, extraktionsgränser och risken för saknat synligt innehåll
beskrivs i [Hur applikationen fungerar](Hur-applikationen-fungerar) och [Säkerhet](Säkerhet).

## Admin-API

Sökvägarna nedan börjar med `/admin`. För API-klienter används normalt
Bearer-nyckeln i en HTTP-header, aldrig i URL:en.

### Session, uppgifter och promptar

| Metod och sökväg | Funktion |
| --- | --- |
| `POST /admin/login` | Verifierar Bearer-nyckel och utfärdar admincookie. |
| `POST /admin/logout` | Tar bort webbläsarens admincookie. |
| `GET`, `POST /admin/tasks` | Lista eller skapa uppgifter. |
| `PUT /admin/tasks/reorder` | Ändra ordning. |
| `PUT`, `DELETE /admin/tasks/:taskKey` | Ändra eller ta bort uppgift. |
| `GET /admin/prompts` | Lista promptar. |
| `GET`, `PUT /admin/prompts/:name` | Läs eller uppdatera prompt. |
| `GET /admin/prompts/:name/versions` | Lista versioner. |
| `POST /admin/prompts/:name/activate/:version` | Aktivera version. |
| `PUT /admin/task-prompts/:taskKey` | Uppdatera uppgiftsinstruktion. |

### AI och konfiguration

| Metod och sökväg | Funktion |
| --- | --- |
| `GET /admin/config` | Hämta konfiguration. |
| `PUT /admin/config/global` | Ändra global konfiguration. |
| `GET /admin/ai/providers` | Tjänster, tillgänglighet och inställningar. |
| `GET /admin/ai/providers/:provider/models` | Lokal modellkatalog. |
| `PUT /admin/config/providers/:provider` | Spara tjänstens modellinställningar. |
| `POST /admin/ai/test` | Testanrop med `provider` och `settings`; kan kosta pengar. |
| `GET`, `PUT /admin/runtime-settings` | Läs eller ändra driftinställningar. |
| `GET /admin/ops/summarize-health` | Kö, samtidighet och aktiva driftinställningar. |
| `GET`, `PUT /admin/target-audience-catalog` | Målgrupper och kategorier. |
| `GET`, `POST /admin/ordlista` | Läs eller lägg till ordlisteposter. |
| `DELETE /admin/ordlista/:id` | Ta bort en ordlistepost. |
| `DELETE /admin/ordlista` | Töm ordlistan. |
| `GET /admin/secrets` | Äldre hemlighetsmetadata, inte nuvarande LLM-nycklar. |
| `PUT /admin/secrets/:name` | Äldre hemlighetshantering med begränsningar i serverkoden. |

`PUT /admin/providers/gemini` finns som kompatibilitetsadress. Använd den
generella provideradressen för nya integrationer. API-nycklar för AI ska anges
i servermiljön, inte via hemlighetsrutterna.

### Konton, loggar och backup

| Metod och sökväg | Funktion |
| --- | --- |
| `GET`, `POST /admin/users` | Lista eller skapa användarkonton. |
| `DELETE /admin/users/:id` | Ta bort konto. |
| `GET /admin/user-backup/export` | Separat kontobackup med lösenordshashar. |
| `POST /admin/user-backup/import` | Återställ konton till tom användarlista; högst 1 MiB. |
| `GET`, `PUT /admin/submission-log/settings` | Läs eller ändra textloggens lagringstid. |
| `GET /admin/submission-log/export.csv` | Hämta textlogg som CSV. |
| `GET /admin/backup` | Exportera konfiguration. |
| `POST /admin/backup` | Importera konfiguration. |

Kontohantering och användarbackup kräver att användarinloggning är på.
Konfigurationsbackup är inte full databasbackup. Se [Admin-guide](Admin-guide).

## Vanliga fel

| HTTP-status | Vanlig betydelse |
| --- | --- |
| `400` | Ogiltigt underlag, uppgift eller inställningsvärde. |
| `401` | Saknad eller ogiltig autentisering. |
| `403` | Anrop från fel ursprung. |
| `404` | Okänd rutt, saknad förloppsstatus eller avstängd funktion. |
| `409` | Konflikt, exempelvis användarimport till en lista som inte är tom. |
| `413` | För stor text, fil eller begäran. |
| `429` | För många anrop eller tillfällig inloggningsspärr. |
| `503` | Tillfällig överbelastning eller fel i en nödvändig tjänst, till exempel textloggning. |

Respektera `Retry-After` när det finns. Ett automatiskt nytt bearbetningsanrop
är en ny förfrågan och kan ge en ny textloggpost och ytterligare API-kostnad.
Ett eget `processId` är inte ett löfte om att dubbletter stoppas.
