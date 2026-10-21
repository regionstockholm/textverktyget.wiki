# Textverktyget

Textverktyget är ett webbverktyg för att bearbeta texter med sparade
AI-instruktioner. Du väljer en uppgift, lämnar ett underlag och kontrollerar
resultatet. Administratören kan anpassa skrivregler, avsändare och målgrupper.

## Välj det du behöver hjälp med

| Du vill | Börja här |
| --- | --- |
| Installera på din dator | [Kom igång](Kom-igång) och [README](https://github.com/regionstockholm/textverktyget#kom-igång-på-din-dator) |
| Förstå textbearbetningen | [Hur applikationen fungerar](Hur-applikationen-fungerar) |
| Anpassa verktyget för din verksamhet | [Admin-guide](Admin-guide) |
| Välja AI-tjänst, modell eller lokala modeller | [Konfiguration, miljö och runtime](Konfiguration,-miljö-och-runtime) |
| Köra på server eller dela med andra | [Drift och driftsättning](Drift-och-driftsättning) |
| Förstå vad som sparas | [Datamodell och lagring](Datamodell-och-lagring) |
| Bedöma åtkomst och informationssäkerhet | [Säkerhet](Säkerhet) |
| Lösa ett problem | [Felsökning](Felsökning) |
| Anropa verktyget från annan kod | [API-referens](API-referens) |
| Se begränsningar och utvecklingsområden | [Kända begränsningar och roadmap](Kända-begränsningar-och-roadmap) |

## Viktigt före användning

- En lokal installation kan fortfarande skicka text till en molnbaserad
  AI-tjänst. Det är modellvalet som avgör var AI-bearbetningen sker.
- Text som skickas för bearbetning loggas i alla driftlägen. Lagringstiden är
  minst 30 dagar. Kvalitetskontrollen har också lagrade underlag.
- AI-resultat och AI-granskning kan innehålla fel. Läs alltid resultatet själv.
- API-anrop kan kosta pengar. Begränsa åtkomsten innan du delar installationen.

## Teknisk översikt

- App: Node.js 22, TypeScript och Express.
- Gränssnitt: webbsidor med byggd JavaScript-kod.
- Databas: PostgreSQL och Prisma.
- Rekommenderad startväg: Docker Compose med en app och en databas.
- AI: flera molntjänster och lokala servrar med OpenAI-kompatibelt API.
- Publik åtkomst: separat tunnel eller en anpassad och granskad HTTPS-proxy.

Wikin beskriver medföljande kod och standardkonfiguration. Den är inte en
certifiering av en viss servermiljö. Testa installation och återställning innan
du använder den för viktiga data.
