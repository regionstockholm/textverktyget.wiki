# Säkerhet

Den som driver installationen ansvarar för åtkomst, lagring, AI-leverantör och
säkerhetskopior. Inbyggda skydd gör inte en godtycklig serverinstallation säker.

## Före första riktiga texten

1. Bedöm om materialet får behandlas av vald AI-tjänst. Kontrollera avtal,
   region, underleverantörer och villkor för lagring och träning.
2. Bedöm den lokala lagringen. Textloggning är alltid aktiv med minst 30 dagars
   lagringstid, och kvalitetsunderlag lagras separat.
3. Informera användarna om syfte, åtkomst och lagringstid.
4. Använd egna starka hemligheter och skyddad lagring för `.env` och backuper.
5. Använd HTTPS och åtkomstskydd innan andra får tillgång till installationen.

En lokal modell undviker molnanrop bara om hela AI-konfigurationen, även
reservprovider och eventuella separata modeller, håller sig till avsedd miljö.
Webbinläsning och aktiverad sökning kan också innebära nätverkstrafik.

## Hemligheter

- Använd separata slumpmässiga värden för `ADMIN_API_KEY`, `CONFIG_MASTER_KEY`,
  `POSTGRES_PASSWORD` och, vid inloggning, `SESSION_SECRET`.
- `CONFIG_MASTER_KEY` och `SESSION_SECRET` ska vara minst 32 tecken.
- Dela inte `.env`, nycklar, databasadresser med lösenord eller tunnel-token.
- AI-nycklar anges bara i servermiljön. De ingår inte i konfigurationsbackupen.
- Krypterade äldre databashemligheter behöver rätt `CONFIG_MASTER_KEY`.
  Byt inte den nyckeln utan en plan för befintliga värden.
- Ett ändrat lösenord i `.env` ändrar inte automatiskt en befintlig PostgreSQL-användare.

Delad åtkomst tillåter inte kända lokala standardnycklar, även med `LOCAL_DEV=true`.
Använd alltid egna starka värden i stället för att förlita dig på lokala undantag.

## Adminåtkomst och användarkonton

Adminpanelen verifierar nyckeln på servern innan gränssnittet öppnas. Den använder
en separat signerad `HttpOnly`-cookie med `SameSite=Strict` och en timmes giltighet.
Nyckeln sparas inte i localStorage. API-klienter kan använda Bearer-nyckeln.

Utloggning tar bort den lokala cookien. En kopierad cookie kan annars fortsätta
gälla till sin utgångstid. Byte av `ADMIN_API_KEY`, följt av att appen återskapas,
ogiltigförklarar tidigare admincookies.

`USER_LOGIN_ENABLED=true` skyddar verktyget med vanliga användarkonton och
PostgreSQL-lagrade sessioner. Ett sådant konto ger inte adminbehörighet.
Alla användare delar konfigurationen; det är inte separata kundmiljöer.
Konton lagrar lösenordshashar. Kontoborttagning gör gamla sessioner obrukbara
men raderar inte tidigare textloggar.

Användarbackup innehåller lösenordshashar. Skydda filen mot åtkomst och
offline-angrepp. Import kräver en tom användarlista och tar bort gamla sessioner.

## Skydd mot upprepade försök

Vanlig inloggning och adminautentisering har separata spärrar per klient-IP:

- Femte misslyckandet ger 30 sekunders väntetid.
- Nästa misslyckande efter väntetiden fördubblar spärren, upp till 30 minuter.
- Anrop under spärren räknas inte som nya misslyckanden.
- Lyckad inloggning eller en timme utan nya misslyckanden nollställer räknaren.
- HTTP 429 innehåller `Retry-After`; gränssnittet visar en nedräkning.

Delad IP innebär delad spärr inom respektive inloggningsflöde. Spärrarna finns
i processminnet och nollställs vid omstart. Vanliga API-gränser räknas per
verifierat användarkonto efter inloggning, men anonyma anrop begränsas per IP.

Flera appinstanser behöver gemensamt spärrlager eller motsvarande proxyskydd.
Redis-stöd för andra gränser täcker inte automatiskt dessa spärrar.

## HTTPS, proxy och cache

Standard-Compose binder appen till värddatorns `127.0.0.1` och publicerar inte
PostgreSQL. Behåll origin privat när en tunnel eller proxy används.
Tunnelläget litar på en proxyhop. Fel proxyförtroende kan ge fel klient-IP eller
låta en angripare påverka vidarebefordrade uppgifter.

Med Cloudflare är cookies säkra automatiskt när `CLOUDFLARE_ENABLED=true` och
`COOKIE_SECURE` är tomt. Använd då HTTPS-adressen, inte lokal HTTP, för inloggning.
Annan HTTPS-proxy kräver `COOKIE_SECURE=true` och en separat granskning av
proxyhanteringen. Se [driftguiden](Drift-och-driftsättning).

Webbläsaranrop med sessioner kontrolleras för samma ursprung. En gammal
localhost-baserad CORS-lista är inte en beskrivning av nuvarande skydd och ska
inte användas som instruktion för att öppna tjänsten publikt.

Helmet, säkerhetsheaders och CSP begränsar bland annat skriptkörning. Tillåt inte
`unsafe-inline` för att dölja ett fel. Undanta admininnehåll och känsliga svar
från delad cache. Cloudflare-specifik felsökning finns i [Felsökning](Felsökning).

## Dokumentimport

Filtyp, storlek och innehåll valideras. Office- och PDF-filer läses i högst två
separata processer med 30 sekunders tidsgräns, 256 MiB V8-heap och högst 20 MiB
extraherad UTF-8-text. Normal filgräns är 50 MiB, inställbar till 1–100 MiB.
Base64-överföringens storleksökning hanteras separat.

Office-arkiv begränsas till 1000 poster, 32 MiB per post och 100 MiB totalt
uppackat innehåll. ZIP64 och krypterade arkiv avvisas. Överskridna gränser
stoppar importen; verktyget ska inte fortsätta med tyst avkortad text.

V8-heapgränsen begränsar inte all inbyggd minnesallokering. Sätt även en
container- eller OS-minnesgräns för drift med opålitliga dokument.
Importvarningen om möjliga saknade dokumentdelar är viktig även för korrekta filer.

## Webbinläsning

URL-skyddet kontrollerar bland annat protokoll, port, värdnamn, IP-adress,
omdirigeringar, innehållstyp och svarsstorlek. Privata och reserverade nätadresser
blockeras för att minska risken att servern används för interna nätverksanrop
(SSRF). Stäng inte av skyddet för att läsa en intern sida; välj en kontrollerad
importväg i stället.

Delvisa HTTP-svar och oläsbar teckenkodning avvisas. Hämtat innehåll är fortfarande
opålitlig indata. AI-modeller kan påverkas av instruktioner i källtexten;
promptar och automatisk granskning garanterar inte skydd mot alla sådana angrepp.

## Personkopplad text, export och radering

Textloggar, kvalitetsunderlag och backuper kan innehålla personuppgifter eller
känsliga uppgifter. Begränsa databas- och filåtkomst och använd skyddad lagring.
Ge inte alla användare tillgång till CSV-exporter eller loggvolymer.

Automatisk rensning omfattar inte manuella exporter och backuper. Att ta bort
ett konto raderar inte loggposternas användarnamn och texter. Säkerställ egna
rutiner för kopior och eventuella krav på radering.

`docker compose down -v` är inte en säker rutin för enstaka raderingsärenden;
det raderar hela installationens datavolymer. Se [Datamodell och lagring](Datamodell-och-lagring).

## Viktiga kodkällor

- Åtkomstläge: `src/config/security/access-config.ts`.
- Proxy: `src/server/app.ts`.
- Sessionsskydd: `src/config/security/session-config.ts` och `src/auth/`.
- Adminskydd: `src/middleware/admin-auth.ts`.
- Inloggningsspärrar: `src/middleware/auth-cooldown.ts`.
- URL-skydd: `src/utils/security/url-fetch-guard.ts`.
- Headers: `src/config/security/helmet-config.ts`.
