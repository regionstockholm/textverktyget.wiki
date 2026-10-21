# Felsökning

Börja med att kontrollera status. Radera inte datavolymer för att lösa ett
startproblem. Kommandona nedan ska köras i mappen med `docker-compose.yml`.

```sh
docker compose ps
docker compose logs --tail=100 app
docker compose logs --tail=100 postgres
```

Ta bort nycklar, lösenord, databasadresser med hemligheter och känslig text
innan du delar loggar med någon annan.

## Docker eller Compose hittas inte

- Installera Docker Desktop på en dator, eller Docker Engine med Compose på servern.
- Öppna terminalen på nytt efter installationen.
- Kontrollera `docker compose version`.
- Vid anslutningsfel: kontrollera att Docker-programmet eller Docker-tjänsten är igång.

## Inställningsfil eller Compose-fil saknas

- Kontrollera att du är i den uppackade projektmappen, inte i ZIP-filen.
- `.env` och `docker-compose.yml` ska ligga i samma mapp.
- Kopiera `dotenv` till `.env` vid ny installation. Kontrollera att filen inte
  heter `.env.txt` och att den sparats som ren text.
- Meddelande om `POSTGRES_PASSWORD` betyder normalt att värdet saknas eller är tomt.

Publicera inte innehållet i `.env` för att be om hjälp.

## Porten används redan

Sätt en annan ledig port i `.env`, exempelvis `APP_PORT=8080`, och kör:

```sh
docker compose up -d
```

Öppna `http://localhost:8080` på värddatorn. Uppdatera tunnelns eller proxyns
måladress om den används. Ändra inte appens interna `PORT` i standard-Compose.

## Sidan går inte att öppna

1. Kontrollera `docker compose ps`. Första bygget och starten kan ta flera minuter.
2. Läs app- och databasloggarna om en container har stoppats eller är `unhealthy`.
3. Kontrollera `/health` på vald värdport. Den finns även med `LOCAL_DEV=true`.
4. Använd rätt adress: `localhost` avser datorn där webbläsaren körs.

Standardporten binds bara till serverns egen `127.0.0.1`. Att öppna en
brandväggsport räcker därför inte för åtkomst från en annan dator.
Använd en kontrollerad tunnel eller HTTPS-proxy enligt [driftguiden](Drift-och-driftsättning).

## Databasen eller migrationen misslyckas

- Kontrollera databascontainerns status och loggar.
- Compose sätter `DATABASE_URL` åt appen. En manuell installation behöver en
  uttrycklig adress till sin PostgreSQL-server.
- Har du ändrat `POSTGRES_PASSWORD` i `.env`? En befintlig databas får inte
  nytt lösenord automatiskt. Återställ den tidigare miljöinställningen eller
  ändra databaslösenordet kontrollerat med administratörshjälp.
- Efter koduppdatering behöver appen byggas om med `docker compose up -d --build`.
  Migrationerna körs vid containerstart. Stoppa felsökningen om en migration
  misslyckas och bedöm felet innan du försöker andra schemaändringar.
- Vid extern PostgreSQL: kontrollera nätåtkomst, credentials och SSL-inställningarna.

`docker compose down -v` raderar databasen och loggvolymen. Det är inte en
reparation. Säkerhetskopiera innan du gör ändringar i en installation med viktiga data.

## Ändrad `.env` verkar inte gälla

En vanlig omstart läser inte in nya containermiljövariabler. För appändringar:

```sh
docker compose up -d --force-recreate app
```

Databasinställningar kan kräva samordnade ändringar även i databasen. Promptar
och modellval som sparats i adminpanelen ligger i databasen, inte i `.env`.
Ett pågående AI-jobb behåller sin konfigurationsbild.

## Admininloggning ger 401 eller 429

- Använd exakt `ADMIN_API_KEY` från den aktuella installationen. Det finns
  ingen standardnyckel. Återskapa appen om nyckeln har ändrats.
- API-klienter ska skicka `Authorization: Bearer <nyckel>`.
- Vid 429: vänta enligt nedräkningen eller `Retry-After`. Försök under spärren
  gör inte att den går över snabbare.
- Flera personer på samma IP kan dela spärr. Gör inte omstarter till rutin för
  att kringgå skyddet.

## Användarinloggning fungerar inte eller ger 403

- Kontrollera `USER_LOGIN_ENABLED=true`, fungerande databas och en slumpmässig
  `SESSION_SECRET` på minst 32 tecken.
- Skapa kontot i adminpanelen. Ett vanligt konto och adminnyckeln är olika saker.
- Med tunnelläget måste webbläsaren använda HTTPS-adressen. Säkra cookies
  skickas inte till en lokal HTTP-adress.
- Använd samma domän och protokoll för sidan och dess API-anrop. Felaktig
  proxyhantering kan orsaka fel vid kontroll av ursprung.
- Vid en annan HTTPS-proxy: granska proxyförtroende, cookies och headers.
  Att enbart sätta `COOKIE_SECURE=true` löser inte hela proxydelen.

## AI-tjänsten kan inte användas

1. Lägg rätt nyckel och eventuella anslutningsuppgifter i `.env`.
2. Återskapa appen och hämta aktuell konfiguration i adminpanelen.
3. Kontrollera vald tjänst, profil, exakt modell-ID och eventuell deployment.
4. Kör **Testa anslutning och modell**. Testet kan kosta pengar.
5. Kontrollera leverantörens API-konto, betalning, kvot, region och modellåtkomst.

En nyckel som finns är inte nödvändigtvis giltig. Modellistan är lokal och är
inte ett löfte om åtkomst i ditt konto. Ett vanligt chattabonnemang räcker inte
nödvändigtvis för API-användning.

## Lokal modellserver kan inte nås

`localhost` i app-containern är inte värddatorn. Med Docker Desktop används
ofta `host.docker.internal`, med Linux kan även en `host-gateway`-koppling
behövas. En modellserver i samma Compose-nätverk nås med sitt tjänstenamn.

Kontrollera att servern lyssnar på en nåbar adress, att `/v1` är rätt basväg
och att modell-ID:t är installerat. Profilens gränser måste stämma med servern.
Svar utan protokollets slutstatus avvisas. Se [konfigurationsguiden](Konfiguration,-miljö-och-runtime).

## För stort underlag eller ofullständigt AI-svar

Välj en modell med större kontext eller minska underlaget medvetet innan du
skickar det. Hela originalet och instruktionerna måste rymmas i slutskrivning,
granskning och rättning. Analys i delar tar inte bort detta krav.

Kontrollera också svarstak och tänkande-budget. Verktyget ska inte tyst kapa
text för att få ett för stort anrop att fungera.

## 503 vid bearbetning

503 kan bero på full kö, timeout, överbelastad AI-tjänst eller ett nödvändigt
lagrings-/autentiseringsfel. Läs det faktiska felmeddelandet och app-loggarna.

- Respektera `Retry-After` när det finns och minska belastningen.
- Kontrollera AI-kvot och samtidighetsgränser innan du höjer kökapaciteten.
- Vid textloggningsfel: kontrollera databas, diskutrymme, loggvolym och skrivrättigheter.
  Bearbetning avvisas om loggningen misslyckas.
- Gör inte upprepade automatiska försök utan gräns; de kan ge fler loggposter och kostnader.

## Dokument eller webbsida kan inte läsas

- Använd UTF-8-text, DOCX, XLSX, PPTX eller PDF. Konvertera äldre format först.
- Kontrollera filgränsen och ladda om sidan efter ändrad admininställning.
- Tomma, krypterade, skadade eller för stora underlag kan stoppas.
- Skannad text och bildtext kräver en annan extraktionsmetod; OCR ingår inte
  som en garanti i dokumentimporten.
- En oläsbar bilaga stoppar alla bilagor. Ta inte för givet att ett delresultat används.
- Webbinläsning behöver en publik URL med tillåtet protokoll och port. Interna
  adresser blockeras av säkerhetsskäl. JavaScript-genererat innehåll kan saknas.

Importvarningen betyder att du måste kontrollera att rätt innehåll finns med.
Stäng inte av URL-skydd för att kringgå ett importproblem.

## Resultatet finns men granskningen varnar

Läs `qualityStatus`. Bara `passed` betyder godkänd automatisk granskning.
`rejected`, `failed` och `disabled` är inte godkännanden. Kontrollera resultatet
själv och åtgärda orsaken till varningen. En poäng ensam räcker inte.

## Cloudflare Tunnel eller adminpanelens skript fungerar inte

- Kontrollera först att appen svarar på den lokala värdporten.
- Kontrollera att anslutningen på värdservern använder `http://127.0.0.1:APP_PORT`
  med det faktiska portnumret, inte `http://app:3000`.
- Kontrollera tunnelns status, loggar och utgående nätåtkomst. Tunneltrafik
  behöver port 7844; att Cloudflare API nås på 443 bevisar inte att tunneln fungerar.
- Compose startar ingen tunnel och har ingen medföljande Cloudflared-profil.

Adminskripten har innehållshashar och `data-cfasync="false"` för att undvika
gamla skript och Rocket Loader. Admin-HTML använder `no-store, no-transform`
och adminskript `no-cache, no-transform`.

Om egna cacheregler åsidosätter dessa headers: undanta `/admin-ui`,
`/admin-ui.html`, `/admin/*` och `/script/admin-*.js`. Rensa gamla adminskript ur
cachen efter ombyggnad. Behåll inte API-svar med användartext i delad cache.

Vid CSP-varning om inline-script: kontrollera skriptets källa mot appens HTML.
Adminpanelen använder inga inline-script. Stäng av Rocket Loader för adminsidor
och kontrollera eventuell Zaraz- eller analysinjektion. `no-transform` garanterar
inte att alla mellanliggande funktioner avstår från ändringar. Lägg inte till
`unsafe-inline` eller en okänd skripthash för att dölja varningen.

## Backuper går inte att importera

- Skilj konfigurationsbackup från användarbackup och PostgreSQL-dump.
- Konfigurationsformat 4, 5 och 6 kan uppgraderas till version 7. Den aktiverade
  AI-tjänsten måste finnas konfigurerad i målmiljön.
- Användarbackup får vara högst 1 MiB och kräver en tom användarlista.
  Radera inte befintliga användare utan en medveten återställningsplan.
- En databasdump ska återställas enligt [driftguiden](Drift-och-driftsättning),
  inte laddas upp som en konfigurationsfil i adminpanelen.
