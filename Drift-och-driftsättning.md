# Drift och driftsättning

Den enklaste installationen använder Docker Compose med en app-container och
en PostgreSQL-container. Samma upplägg kan köras på en dator eller en server.
Publik åtkomst kräver dessutom HTTPS och ett genomtänkt åtkomstskydd.

## Starta på en server

1. Installera [Docker Engine och Compose](https://docs.docker.com/engine/install/).
2. Hämta projektet med ZIP eller Git. Öppna en terminal i projektmappen.
3. Kopiera `dotenv` till `.env`. Fyll i AI-anslutning och separata starka värden
   för `ADMIN_API_KEY`, `CONFIG_MASTER_KEY` och `POSTGRES_PASSWORD`.
4. Sätt `LOCAL_DEV=false`. Välj en ledig värdport, exempelvis `APP_PORT=8080`.
5. Kör:

   ```sh
   docker compose up -d --build
   docker compose ps
   ```

6. Kontrollera `http://127.0.0.1:8080/health` från servern.

Compose bygger appens image från källkoden. PostgreSQL använder imagen
`postgres:16`. Det här upplägget förutsätter inte en publicerad app-image.
En ensam `docker run` för appen ersätter inte databas, volymer och övrig konfiguration.

### Så fungerar porten

Medföljande koppling är:

```yaml
ports:
  - "127.0.0.1:${APP_PORT:-3000}:3000"
```

Med `APP_PORT=8080` lyssnar värddatorn på `127.0.0.1:8080` och skickar trafiken
till port `3000` inne i app-containern. Behåll den interna porten. Efter byte
av `APP_PORT`, kör `docker compose up -d` och ändra även tunnelns eller proxyns
måladress. `localhost` i en annan dator betyder den datorn, inte servern.

PostgreSQL har ingen publicerad värdport i standardfilen. Appen ansluter via
Docker-nätverket. Öppna inte databasporten för internet.

## Gör tjänsten tillgänglig med Cloudflare Tunnel

Det dokumenterade tunnelläget använder en separat `cloudflared`-anslutning på
värdservern. Följ Cloudflares installationsanvisningar för serverns operativsystem.

1. Ordna en domän i Cloudflare och skapa en fjärrhanterad tunnel enligt
   [Cloudflares guide](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel/).
2. Installera och starta anslutningen på servern enligt Cloudflares anvisningar.
   Förvara tunnelns token i den tjänstens skyddade konfiguration, inte i Git.
3. Peka tunnelns publika värdnamn mot `http://127.0.0.1:8080`, eller din valda
   `APP_PORT`. Använd inte `http://app:3000` för en anslutning på värddatorn.
4. Sätt i appens `.env`:

   ```dotenv
   LOCAL_DEV=false
   CLOUDFLARE_ENABLED=true
   COOKIE_SECURE=
   USER_LOGIN_ENABLED=true
   SESSION_SECRET=ersätt_med_en_egen_slumpmässig_hemlighet
   ```

5. Använd en slumpmässig `SESSION_SECRET` på minst 32 tecken och starka
   admin-/krypteringsnycklar. Genereringskommandot finns i [Kom igång](Kom-igång).
6. Återskapa appen med `docker compose up -d --force-recreate app`.
7. Öppna adminpanelen via den publika HTTPS-adressen och skapa användarkonton.
8. Kontrollera vanlig inloggning, utloggning och bearbetning via HTTPS-adressen.

`CLOUDFLARE_ENABLED` startar ingen tunnel. Compose startar bara app och databas;
det finns ingen `cloudflared`-profil i medföljande Compose-fil. Äldre kommentarer
om Docker-connector i `dotenv` beskriver inte den nuvarande standardfilen.
Tunnel-token behöver inte anges i appens miljö.

Tunnelläget litar på en proxyhop. Behåll origin, alltså appens interna
HTTP-adress, privat. Exponera inte samma app-port direkt mot internet.
Använd HTTPS-adressen för inloggning; säkra cookies skickas inte över vanlig HTTP.

En tunnel kräver normalt ingen inkommande routerport. Nätverket måste däremot
tillåta tunnelns utgående trafik, bland annat port 7844 enligt Cloudflares
anvisningar. Publicera inte 7844 som en inkommande Docker-port.

## Andra sätt att publicera verktyget

En HTTPS-proxy, exempelvis Nginx, Caddy eller en driftplattform, kan ge domännamn,
certifikat och åtkomstskydd. Det finns ingen färdig generell proxykonfiguration
i projektet. Granska följande innan du tar en sådan lösning i bruk:

- hur appen känner igen HTTPS och sätter säkra sessionscookies,
- vilka proxyadresser och vidarebefordrade headers den får lita på,
- att klient-IP blir rätt för inloggningsspärrar och anropsgränser,
- att `Origin` och värdnamn stämmer för skyddade anrop,
- att origin inte kan nås vid sidan av åtkomstskyddet,
- att tidsgränser och SSE fungerar för längre AI-jobb,
- att svar med text, inloggning och admininnehåll inte lagras i delad cache.

Nuvarande kod aktiverar proxyförtroende genom tunnelläget. Att bara sätta
`COOKIE_SECURE=true` konfigurerar inte förtroende för en annan proxy.
Det kan behövas en kod- eller konfigurationsändring och riktade tester.

På en molnplattform behöver du också beständig PostgreSQL, skyddad
hemlighetshantering och lagring för loggfiler. Containerns tillfälliga filsystem
räcker inte för textloggar. Guiden garanterar inte färdig drift på Azure eller
någon annan viss plattform.

## Välj om användare ska logga in

`USER_LOGIN_ENABLED=true` kräver konto för verktyget och dess bearbetnings- och
uppladdnings-API. Det fungerar även utan tunnel. Alla konton delar installationens
inställningar, men har separata sessioner. Adminpanelen har ett separat skydd.

Med `USER_LOGIN_ENABLED=false` kan alla som når appen använda den. En publik
installation kan då förbruka API-kvot och få in oönskade dokument. Inbyggda
anropsgränser är inte ett fullständigt skydd mot missbruk eller oväntade kostnader.

## Beständig lagring och kapacitet

Compose använder namngivna volymer för databas, data, uppladdningar och loggar.
Docker skapar dem; du behöver inte skapa en lokal `logs/`-mapp eller ändra
ägare för en ny standardinstallation. Appen kör som UID/GID `1001:1001`.

Behåll `COMPOSE_PROJECT_NAME` vid uppdatering. Ett annat projektnamn kan ge nya,
tomma volymer i stället för den befintliga databasen.
`docker compose down` behåller volymerna. **`docker compose down -v` raderar dem.**

Kör en appinstans per installation. Kvalitetsjobben ägs av app-processen och
övergivna jobb markeras som misslyckade vid start. Redis-stöd för vissa
begränsningar löser inte gemensamt jobbägarskap, förloppsstatus eller
inloggningsspärrar.

Sätt en container- eller OS-minnesgräns efter belastningsprov, särskilt om andra
kan ladda upp PDF-filer. Dokumentläsarens V8-heapgräns begränsar inte all
inbyggd minnesanvändning. Följ även diskutrymme, databasstorlek, AI-kostnad och kö.

## Säkerhetskopiera

Olika säkerhetskopior täcker olika delar:

| Kopia | Innehåll |
| --- | --- |
| Konfigurationsbackup i adminpanelen | Sparad konfiguration, inte konton eller textloggar. |
| Separat användarbackup | Användarnamn och lösenordshashar, inte sessioner. |
| PostgreSQL-dump | Databasens konfiguration, konton, sessioner, loggar och kvalitetsunderlag. |
| Loggvolym och andra egna filer | Dagliga JSONL-loggar och eventuella andra beständiga filer. |
| Skyddad kopia av `.env` och egna modellprofiler | Hemligheter och profiler som inte ingår i konfigurationsbackup. |

### Exempel: databasdump och loggkopia

Exemplet gäller medföljande PostgreSQL-tjänst. Välj nya fil- och katalognamn för
varje kopia så att du inte skriver över en tidigare backup. Förvara kopiorna
skyddat och utanför projektets versionshantering.

Stoppa appen under kopieringen så att nya bearbetningar och rensning inte ändrar
underlaget. Databasen ska fortfarande vara igång:

```sh
docker compose stop app
docker compose exec -T postgres pg_dump -U textverktyg -d textverktyg -Fc -f /tmp/textverktyget.dump
docker compose cp postgres:/tmp/textverktyget.dump ./textverktyget-backup.dump
docker compose cp app:/app/logs ./logs-backup
docker compose exec -T postgres pg_restore --list /tmp/textverktyget.dump
docker compose up -d app
```

Avbryt om något kopieringskommando misslyckas och kontrollera felet. Starta
appen igen när du är klar. Listningen kontrollerar att dumpens innehåll kan
läsas, men ersätter inte ett återställningsprov. Metoden använder inte binär
terminalomdirigering, som kan skada dumpfiler i äldre PowerShell.

Kopiera även `.env`, egna profilfiler och eventuella andra volymdata med en
skyddad metod. Dumpen är inte krypterad. Loggkopior och dumpfiler rensas inte
av appens lagringstidsregler.

### Återställ först i en separat installation

1. Skapa en separat installation med rätt kodversion och skyddad `.env`.
   Behåll den ursprungliga installationen orörd.
2. Starta bara dess nya PostgreSQL: `docker compose up -d postgres`.
   Vänta tills databasen är frisk. Appen får inte först ha fyllt den nya
   databasen med standardtabeller eller innehåll.
3. Kopiera dumpen och återställ till den tomma databasen:

   ```sh
   docker compose cp ./textverktyget-backup.dump postgres:/tmp/textverktyget.dump
   docker compose exec -T postgres pg_restore --exit-on-error --no-owner --no-privileges -U textverktyg -d textverktyg /tmp/textverktyget.dump
   ```

4. Återställ loggvolymen och andra filer innan publik trafik tillåts. För
   standardvolymen kan du först skapa app-containern och kopiera logginnehållet:

   ```sh
   docker compose create --build app
   docker compose cp ./logs-backup/. app:/app/logs
   docker compose run --rm --no-deps --user 0 --entrypoint chown app -R 1001:1001 /app/logs
   ```

5. Kontrollera att rätt hemligheter och externa profiler finns. Starta med
   `docker compose up -d --build` och granska loggar, inloggning och testbearbetning.

Återställ inte dumpen ovan ovanpå en befintlig databas. Importera inte dessutom
konfigurations- eller användarbackup om full databasåterställning redan har gjort
det jobbet. Planera en separat, kontrollerad återställning om måldatabasen inte
är tom. Radera inte gamla volymer förrän återställningen är verifierad.

## Uppdatera utan att radera data

1. Ta och kontrollera säkerhetskopiorna.
2. Hämta ny kod. Bevara `.env`, egna profiler, volymkopplingar och projektnamn.
3. Kör `docker compose up -d --build`.
4. Kontrollera `docker compose ps`, app-loggar, `/health` och en provbearbetning.

Containerstarten väntar på PostgreSQL och kör `prisma migrate deploy` innan
appen startar. Gamla anpassade promptar behålls. Granska dem efter större
förändringar; äldre begränsningar i utkast- eller kvalitetspromptar kan leva kvar.
En äldre image är inte alltid kompatibel med en ny migrerad databas. Återgång
kan därför kräva den databasbackup som togs före uppdateringen.

Vid uppgradering från en gammal logg-bind-mount flyttas `./logs/` inte automatiskt
till den nya volymen och rensas inte längre av appen. Om du behåller bind-mounten
måste den vara skrivbar för `1001:1001`. Planera flytt och rensning av gamla filer.

## Övervaka och felsök

```sh
docker compose ps
docker compose logs --tail=100 app
docker compose logs --tail=100 postgres
```

`/health` visar att HTTP-appen svarar; det är inte ett fullständigt live-test av
databasen och AI-tjänsten. Adminrutten `/admin/ops/summarize-health` visar bland
annat kö och samtidighet. Ingen komplett övervakningstjänst ingår.

Se [Felsökning](Felsökning), [Säkerhet](Säkerhet) och
[Datamodell och lagring](Datamodell-och-lagring).

## Utan Docker och för utvecklare

En manuell installation behöver Node.js 22, pnpm enligt `package.json` och
PostgreSQL. Ange en fungerande `DATABASE_URL` i `.env`, konfigurera hemligheter
och AI-tjänst, och kör i en lämplig skalmiljö:

```sh
pnpm install
pnpm exec prisma migrate deploy
pnpm run build
pnpm start
```

Med PostgreSQL på värddatorn används dess adress, inte Compose-namnet `postgres`.
Byggskripten använder delvis POSIX-skalsyntax. Docker-vägen undviker skillnader
mellan operativsystem. Ordna separat processhantering, beständig lagring och HTTPS.

### Testa säkert

`pnpm test` kräver `TEST_DATABASE_URL` till en separat, disponibel databas.
Testkörningen migrerar den och kan radera testdata. Den avvisar samma identifierade
databas som `DATABASE_URL`, men kan inte upptäcka olika DNS-namn för samma databas.
Använd aldrig produktionsdatabasen.

`pnpm test:nodb` kör tester utan databasanslutning. Vissa integrationstester
kräver dessutom uttryckliga miljöväxlar, exempelvis
`RUN_SUBMISSION_LOG_INTEGRATION_TESTS=true`. När testskriptet körs används
testdatabasen som processens `DATABASE_URL`.
