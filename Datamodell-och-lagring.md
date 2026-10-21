# Datamodell och lagring

## Vad som sparas

Textverktyget använder PostgreSQL och lokala loggfiler. Även en installation
utan användarinloggning lagrar text. En extern AI-tjänst kan dessutom ha egna
villkor för behandling och lagring.

| Data | Plats | Viktigt att veta |
| --- | --- | --- |
| Promptar och versioner | `prompt_templates` | Anpassade instruktioner sparas mellan omstarter. |
| AI-val och providerinställningar | `provider_configs`, `global_config` | API-nycklar läses från servermiljön, inte dessa inställningar. |
| Uppgifter | `task_definitions` | Bland annat aktivering, utkast, tänkande och sökval. |
| Ordlista | `ordlista_entries` | Ord och föreslagna ersättningar. |
| Äldre krypterade hemligheter | `secrets` | Skyddas med `CONFIG_MASTER_KEY`; används inte för nuvarande LLM-nycklar. |
| Administrativa ändringar | `audit_log` | Spår av konfigurationsändringar. |
| Konton | `users` | Användarnamn och lösenordshashar, inte lösenord i klartext. |
| Användarsessioner | `user_sessions` | Sessionsdata och utgångstid. |
| Textlogg | `submission_logs` | Användarnamn, originaltext och UTC-tid. |
| Textloggens överstyrda lagringstid | `submission_log_settings` | Gäller installationen, inte ett enskilt konto. |
| Kvalitetsunderlag | `text_quality_control` | Bland annat originaltext, bearbetad text, instruktioner, utkast, poäng och status. |
| Dagliga textloggfiler | `/app/logs/ÅÅÅÅ-MM-DD.jsonl` i Docker | Separat kopia av nya textloggposter. |

Databasmodellerna, även `TextQualityControl`, finns i `prisma/schema.prisma`.
Schemaändringar levereras som Prisma-migrationer. Docker kör dem vid start.

## Textloggningen steg för steg

En giltig förfrågan till `/api/summarize` loggas före AI-bearbetningen.
Inloggade användares namn hämtas från serverns verifierade konto. Utan
inloggning används etiketten `default_user`, som inte är ett verkligt konto.

Även förfrågningar där AI-bearbetningen senare misslyckas finns i loggen.
Interna AI-försök skapar inte extra poster. Text som bara importerats men inte
skickats för bearbetning läggs inte i denna textlogg.

Varje ny post sparas i databasen och skrivs till dagens JSONL-fil. Om loggningen
misslyckas avvisas bearbetningen med HTTP 503. Databasposten kan redan ha skrivits
om det var filskrivningen som misslyckades; de två skrivningarna är inte en
gemensam databastransaktion.

JSONL betyder en JSON-post per rad, med `username`, `time_utc` och `text`.
Radbrytningar i texten JSON-kodas. Datum och tid är UTC. Äldre databasposter
skrivs inte retroaktivt till filer.

## Lagringstid och rensning

- Standard är 30 dagar, med tillåtet intervall 30–36500 dagar.
- `.env` anger `SUBMISSION_LOG_RETENTION_DAYS`.
- En sparad inställning under **Textlogg** har företräde tills administratören
  återgår till miljövärdet. Den överlever omstart.
- Rensning sker vid start och varje timme. Databasrensningen görs i begränsade
  batcher; en stor eftersläpning kan behöva flera körningar.
- En hel dagsfil tas bort först när hela dagen är äldre än gränsen. En post
  kan därför finnas kvar upp till ungefär en extra dag, plus väntan på rensning.
- Kontoborttagning tar inte bort textloggarna.

Kvalitetsunderlag har en separat rensning. Normalt kan avslutade och misslyckade
poster rensas efter 6 timmar vid en schemalagd körning varje dygn.
`QUALITY_PURGE_HOURS` och `QUALITY_PURGE_INTERVAL_MINUTES` styr detta.
Textloggens lagringstid styr inte kvalitetsunderlagen.

Automatisk rensning tar inte bort exporter, manuella filkopior eller
databasbackuper. Planera deras lagringstid separat.

## Docker-volymer och filer

Medföljande Compose använder dessa logiska volymnamn. De verkliga Docker-namnen
får normalt även projektnamnet som prefix:

| Volym | Sökväg i containern |
| --- | --- |
| `textverktyg_postgres_data` | `/var/lib/postgresql/data` i PostgreSQL |
| `textverktyg_logs` | `/app/logs` i appen |
| `textverktyg_data` | `/app/data` i appen |
| `textverktyg_uploads` | `/app/uploads` i appen |

Docker skapar volymerna. Nya standardinstallationer behöver ingen lokal
`logs/`-mapp. Nya loggfiler får läs- och skrivrättighet endast för ägaren;
befintliga filrättigheter ändras inte. Bind-mounts som du lägger till själv
måste vara skrivbara för appens UID/GID `1001:1001`.

Utan Docker skapas `logs/` i processens arbetsmapp vid behov.
`SUBMISSION_LOG_DIRECTORY` kan ange annan plats. Säkerställ då beständig
lagring och rätt volymkoppling. Gamla bind-mount-loggar flyttas inte automatiskt
till den namngivna volymen vid uppdatering.

## Export och säkerhetskopior

**Hämta CSV** exporterar poster inom aktuell lagringstid med användarnamn,
UTC-tid och text. Exporten använder UTF-8 och citerar radbrytningar, kommatecken
och citattecken. Möjliga kalkylbladsformler får apostrofprefix.
Export kräver adminåtkomst; lägg aldrig adminnyckeln i en URL.

Loggfiler kan kopieras till värddatorn:

```sh
docker compose cp app:/app/logs ./logs-export
```

Välj en ny exportmapp varje gång. Kopian omfattas inte längre av automatisk rensning.

Konfigurationsbackupen innehåller inte konton, sessioner, textloggar,
kvalitetsunderlag, miljöhemligheter, textloggens särskilda lagringsöverstyrning
eller externa profilfiler. Separat användarbackup innehåller konton med hashade
lösenord, inte sessioner och loggar.

För full återställning behövs en PostgreSQL-dump, skyddade hemligheter och
relevanta volymer/filer. Se [driftguidens backup- och återställningssteg](Drift-och-driftsättning).
Databasdump, exporter och kontobackup ska behandlas som känslig information.

## Startinnehåll och driftansvar

Vid en tom installation kan appen läsa grundkonfiguration från
`config/default-config.json`. Den är ett startinnehåll, inte en säkerhetskopia
av din installation.

Informera användarna om lagringens syfte och tid. Begränsa åtkomst till
databas, volymer och kopior. Lägg aldrig verkliga texter, användarbackuper,
databasdump eller `.env` i Git.
