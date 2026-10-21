# Kom igång

Den fullständiga steg-för-steg-guiden för dig som inte är van vid GitHub eller
Docker finns i [README](https://github.com/regionstockholm/textverktyget#kom-igång-på-din-dator).
Den här sidan sammanfattar starten och vad du bör kontrollera efteråt.

## Det här behöver du

- Docker med Compose. På en vanlig dator är Docker Desktop den enklaste vägen.
- Projektfilerna, till exempel via **Code → Download ZIP** på GitHub.
- En API-nyckel till vald AI-tjänst, eller tillgång till en lokal modellserver.

Git, Node.js och PostgreSQL behöver inte installeras separat för Docker-vägen.
Grundkonfigurationen använder Gemini. Andra AI-tjänster väljs i adminpanelen
när deras anslutningsuppgifter har lagts till i `.env`.

## Starta lokalt

1. Packa upp projektet och öppna en terminal i mappen med `docker-compose.yml`.
2. Starta Docker och kontrollera `docker compose version`.
3. Kopiera mallen med `cp dotenv .env`.
4. Fyll i `GEMINI_API_KEY` samt separata slumpmässiga värden för
   `ADMIN_API_KEY`, `CONFIG_MASTER_KEY` och `POSTGRES_PASSWORD`.
5. Behåll `USER_LOGIN_ENABLED=false` och `CLOUDFLARE_ENABLED=false` för vanlig
   lokal drift. Låt `DATABASE_URL` vara tom; Compose sätter den åt appen.
6. Kör `docker compose up -d --build`.
7. Kontrollera `docker compose ps` och öppna `http://localhost:3000`.

Generera ett nytt hemligt värde för varje inställning genom att köra detta
kommando en gång per värde:

```sh
docker run --rm node:22-slim node -e "console.log(require('node:crypto').randomBytes(48).toString('hex'))"
```

Det kräver bara Docker. Spara resultaten i `.env`, inte i dokumentation eller Git.
Det finns ingen standardnyckel för admin. Använd inte värdet `admin`.

## Kontrollera första installationen

- `http://localhost:3000/health` ska svara med HTTP 200, även med `LOCAL_DEV=true`.
- `http://localhost:3000/admin-ui` ska först visa inloggning med adminnyckel.
- Prova en kort text utan känsliga uppgifter.
- Kontrollera AI-valet och testa anslutningen i adminpanelen.
- Anpassa avsändare och målgrupper; medföljande innehåll utgår från Region Stockholm.
- Hämta en konfigurationsbackup när dina grundinställningar är klara.

AI-granskning ersätter inte egen kontroll. Text som skickas för bearbetning
loggas även när verktyget körs på din egen dator.

## Nästa gång

| Åtgärd | Kommando i projektmappen |
| --- | --- |
| Starta | `docker compose up -d` |
| Stoppa utan att radera data | `docker compose down` |
| Visa status | `docker compose ps` |
| Visa senaste app-loggar | `docker compose logs --tail=100 app` |
| Läs in ändrad appmiljö | `docker compose up -d --force-recreate app` |

**Använd inte `docker compose down -v` för att lösa startproblem.** Det raderar
datavolymerna. Se [Felsökning](Felsökning) i stället.

Vill du ändra port, köra på server eller dela verktyget? Fortsätt till
[Drift och driftsättning](Drift-och-driftsättning).
