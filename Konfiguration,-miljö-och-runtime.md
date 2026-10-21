# Konfiguration, miljö och runtime

Inställningarna finns på olika ställen. Ändra dem där de hör hemma:

| Plats | Innehåll | När ändringen börjar gälla |
| --- | --- | --- |
| `.env` på värddatorn | Hemligheter, AI-anslutningar och driftläge | Återskapa berörda containrar. |
| `docker-compose.yml` | Portkopplingar, volymer och tjänster | Kör `docker compose up -d`. |
| Adminpanelen och databasen | Promptar, uppgifter, AI-val och driftinställningar | Efter sparande och eventuell konfigurationsuppdatering; pågående AI-jobb behåller sin bild. |
| `config/default-config.json` | Startinnehåll för en tom installation | Vid första uppstarten av en tom databas. |
| Modellkatalog och egna profilfiler | Modellernas gränser och förmågor | Efter ombyggnad eller omläsning vid start, beroende på filtyp. |

Kopiera `dotenv` till `.env` vid en ny installation. Skriv aldrig över en
befintlig `.env` med mallen när du uppdaterar. Mallen innehåller många valfria
fält; fyll bara i dem du använder.

## Nödvändiga grundvärden

| Variabel | Vad du ska ange |
| --- | --- |
| `ADMIN_API_KEY` | En egen slumpmässig hemlighet för adminåtkomst. Ingen standardnyckel finns. |
| `CONFIG_MASTER_KEY` | En annan slumpmässig hemlighet, minst 32 tecken. Används för krypterade databashemligheter. |
| `POSTGRES_PASSWORD` | Eget slumpmässigt databaslösenord för medföljande Compose-installation. |
| `DATABASE_URL` | Lämnas tom i `.env` med medföljande Compose; anges uttryckligen vid annan databasanslutning. |
| AI-anslutning | API-nyckel och eventuella andra uppgifter för minst den tjänst du ska använda, eller `LOCAL_LLM_BASE_URL`. |

Compose sätter appens `DATABASE_URL` till databasens tjänstenamn `postgres`.
Använd gärna hexadecimala lösenord enligt [startguiden](Kom-igång), så slipper
du specialtecken som behöver URL-kodas i databasadressen.

Byt inte `CONFIG_MASTER_KEY` utan en plan för befintliga krypterade värden.
Att ändra `POSTGRES_PASSWORD` i `.env` ändrar inte lösenordet i en redan skapad
databas. Båda sidor måste ändras samordnat.

## Driftläge och åtkomst

| Variabel | Lokal användning | Server eller delad användning |
| --- | --- | --- |
| `APP_PORT` | Normalt `3000` | Valfri ledig värdport, exempelvis `8080`. |
| `COMPOSE_PROJECT_NAME` | Normalt `textverktyget` | Behåll namnet vid uppdatering för att använda samma volymer. |
| `LOCAL_DEV` | Mallen har `true` | Sätt `false`. Ersätter inte åtkomstskydd. |
| `USER_LOGIN_ENABLED` | Normalt `false` | `true` om appen ska kräva konton. |
| `SESSION_SECRET` | Krävs om inloggning används | Slumpmässig hemlighet på minst 32 tecken. |
| `CLOUDFLARE_ENABLED` | `false` | `true` för det dokumenterade tunnelläget. Startar inte tunneln. |
| `COOKIE_SECURE` | Tomt för lokal HTTP | Tomt med Cloudflare, som då kräver säker cookie. Annan HTTPS-drift behöver `true` och granskad proxykonfiguration. |
| `SUBMISSION_LOG_RETENTION_DAYS` | Standard `30` | 30–36500 dagar. Adminöverstyrning kan ha företräde. |
| `SUBMISSION_LOG_DIRECTORY` | Normalt `logs` i processens arbetsmapp | Compose använder `/app/logs`; en ändring måste matcha volymkopplingen. |

`APP_PORT` ändrar porten på värddatorn. Compose håller `PORT=3000` och
`HOST=0.0.0.0` inne i app-containern. Kopplingen på värddatorn är ändå bara
`127.0.0.1`, så appen är inte automatiskt tillgänglig från andra datorer.

`CLOUDFLARE_ENABLED=true` innebär förtroende för en proxyhop och säkra cookies.
Det är inte en generell växel för alla sorters reverse proxy. Sätt inte
`COOKIE_SECURE=false` med tunnelläget. Se [driftguiden](Drift-och-driftsättning).

## Välj AI-tjänst

Nycklar hanteras enbart i servermiljön. Gamla LLM-nycklar i databasen används
inte längre för AI-anrop och ska vid uppgradering flyttas till `.env`.

| Tjänst | Vanlig miljövariabel |
| --- | --- |
| Google Gemini | `GEMINI_API_KEY` |
| OpenAI | `OPENAI_API_KEY` |
| Anthropic | `ANTHROPIC_API_KEY` |
| Mistral AI | `MISTRAL_API_KEY` |
| xAI | `XAI_API_KEY` |
| DeepSeek | `DEEPSEEK_API_KEY` |
| Cohere | `COHERE_API_KEY` |
| AI21 Labs | `AI21_API_KEY` |
| Groq | `GROQ_API_KEY` |
| Together AI | `TOGETHER_API_KEY` |
| Fireworks AI | `FIREWORKS_API_KEY` |
| Cerebras | `CEREBRAS_API_KEY` |
| Hugging Face | `HF_TOKEN` |
| OpenRouter | `OPENROUTER_API_KEY` |
| Azure OpenAI | `AZURE_OPENAI_API_KEY`, endpoint och deployment enligt mallen |
| AWS Bedrock | Region och credentials eller uttryckligen aktiverad credentialkedja |
| Google Vertex AI | Projekt, plats och konfigurerad autentisering |
| Lokal OpenAI-kompatibel server | `LOCAL_LLM_BASE_URL` och vid behov `LOCAL_LLM_API_KEY` |

Vissa tjänster kan använda separata granskningsnycklar, exempelvis
`GEMINI_QE_API_KEY`. Tomt värde betyder att den vanliga nyckeln används.
En separat granskningsnyckel är inte ett krav för att komma igång.

Återskapa appen efter ändrad miljö:

```sh
docker compose up -d --force-recreate app
```

Välj, testa och spara sedan modell i adminpanelen. Läs [Admin-guide](Admin-guide).
Kontrollera kontots API-betalning, kvoter, region och modellbehörigheter.

### Molnplattformarnas autentisering

Azure skiljer mellan den underliggande modellprofilen och deploymentnamnet
som används i API-anropet. Följ fälten i `dotenv`.

Vertex kan använda en credentialfil eller `GOOGLE_CLOUD_USE_ADC=true` för den
officiella credentialkedjan. AWS kan använda explicita nycklar eller
`AWS_USE_DEFAULT_CREDENTIAL_CHAIN=true`. Bedrock Mantle använder
`AWS_BEARER_TOKEN_BEDROCK`.

Filer och profiler på värddatorn blir inte automatiskt tillgängliga i Docker.
Montera dem skyddat, helst skrivskyddat. `GOOGLE_APPLICATION_CREDENTIALS` ska
peka på sökvägen inne i containern. Växlarna skapar inte credentials eller behörigheter.

## Lokala modeller

Installera och starta exempelvis Ollama, LM Studio eller vLLM separat med
OpenAI-kompatibelt API. Modellservern ansvarar för att hämta och läsa in vikterna.

För en modellserver på samma dator med Docker Desktop kan `.env` innehålla:

```dotenv
LOCAL_LLM_BASE_URL=http://host.docker.internal:11434/v1
LOCAL_LLM_API_KEY=
```

På Linux kan app-tjänsten behöva följande tillägg i Compose:

```yaml
extra_hosts:
  - "host.docker.internal:host-gateway"
```

Modellservern måste lyssna på en adress som app-containern kan nå. Begränsa
åtkomsten med brandvägg; exponera inte modellservern fritt på internet.
`localhost` inne i app-containern betyder containern själv, inte värddatorn.
I samma Compose-nätverk används tjänstenamnet, exempelvis `http://ollama:11434/v1`.

Välj **Local / OpenAI-compatible**, lämplig modellprofil och exakt installerat
modell-ID i adminpanelen. Profilens kontext- och svarsgränser måste stämma med
servern. Servern måste returnera protokollets slutstatus, exempelvis
`finish_reason: "stop"`; svar utan bekräftad slutstatus avvisas.

`LLM_TIMEOUT_MS` kan justera anropens tidsgräns i millisekunder. Standard är
180000 för lokala modeller och 90000 för molntjänster. Längre tid ersätter
inte tillräckligt minne eller rätt modellinställningar.

## Egna modellprofiler utan ombyggnad

1. Kopiera `config/llm-profile.example.json` till exempelvis
   `config/llm-profiles/local/my-model.json`.
2. Fyll i verifierade modelldata, inte nycklar eller endpoints.
3. Lägg till i `.env`:

   ```dotenv
   LLM_CATALOG_DIR=/app/config/llm-profiles
   ```

4. Lägg till under appens befintliga `volumes` i Compose:

   ```yaml
   - ./config/llm-profiles:/app/config/llm-profiles:ro
   ```

5. Kör `docker compose up -d --force-recreate app`.

Profilerna valideras vid start. Samma provider och profil-ID ersätter uttryckligen
den inbyggda definitionen. Nya ID:n läggs till. Dubbla ID:n och kolliderande alias
avvisas. Säkerhetskopiera profilfilerna separat; konfigurationsbackupen sparar
valet men inte själva filerna.

## Driftinställningar i adminpanelen

Inställningarna sparas i `global_config.runtime_settings`. De omfattar bland
annat kö, samtidighet, API-gränser, providerkvoter, granskning, rättning,
försök och filstorlek. `textProcessing.maxChunks` begränsar analysdelar.

Vissa värden har även miljöbaserade grundvärden. Prioriteten avgörs av respektive
inställning i koden; utgå inte från att `.env` alltid skriver över databasen.
Kontrollera aktiva värden i adminpanelen och `/admin/ops/summarize-health`.
Gamla inställningar för `easyToReadLayout`, `easyToReadWorkflow` och uppgiftens
`output_mode` tillhör inte det nuvarande flödet.

Redis kan samordna vissa kvoter och köbegränsningar via `RATE_LIMIT_REDIS_URL`
och `SUMMARIZE_QUEUE_REDIS_URL`. Det gör inte kvalitetsjobb, förloppsstatus
eller inloggningsspärrar redo för flera appinstanser.

## Underhålla den inbyggda modellkatalogen

Utvecklare hittar definitionerna i `src/config/ai/catalog/providers/`.
Varje provider har en mall, en uttrycklig standardprofil och registrerade
modellfiler. Katalogen hämtar inte modellistor eller dokumentation vid normal drift.

Kopiera providerns modellmall, fyll i exakta API-ID:n, gränser, förmågor och
källor, registrera filen och bygg om appen. Ett nytt API-protokoll kan kräva
adapterkod och tester; en profil kan inte skapa stöd som adaptern saknar.

Se [katalogguiden](https://github.com/regionstockholm/textverktyget/blob/main/src/config/ai/catalog/README.md)
och [forskningsunderlaget](https://github.com/regionstockholm/textverktyget/blob/main/config/catalog-research/README.md).
`pnpm catalog:research` samlar underlag uttryckligen, aldrig vid appstart.
`--from-snapshot --apply` skriver genererade definitioner. Handskrivna
definitioner och externa profiler skrivs inte över av inventarieverktyget.
Misslyckade hämtningar raderar inte automatiskt tidigare modeller.
Live-tester skickar syntetisk text och kan medföra API-kostnader.
