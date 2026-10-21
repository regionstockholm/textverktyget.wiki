# Kända begränsningar och utvecklingsområden

## Resultat och underlag

- AI-modeller kan ändra fakta, missa innehåll eller ge olämpliga formuleringar.
  Automatisk granskning är inte en garanti. Användaren måste kontrollera resultatet.
- Office- och PDF-import kan missa synligt innehåll. Skannade dokument har
  inte garanterad textigenkänning. Äldre DOC, XLS, PPT och RTF måste konverteras.
- Webbinläsningen väljer statiskt huvudinnehåll, inte allt som syns i webbläsaren.
  JavaScript-innehåll och andra sidodelar kan saknas.
- Hela originalet och instruktionerna måste rymmas i modellens anrop för
  slutskrivning, granskning och rättning. Analys i delar gör inte kontexten obegränsad.
- Modellkatalogen är lokal. Leverantören kan ändra åtkomst, kvoter och livscykel
  efter katalogens senaste granskning. En listad modell behöver inte fungera i ditt konto.
- Nya modellprotokoll kan kräva adapterutveckling; en egen profil räcker inte alltid.

## Lagring och åtkomst

- Textloggning är aktiv i alla driftlägen med minst 30 dagars lagringstid.
  Det finns inget dokumenterat läge utan textloggning.
- Kvalitetsunderlag har separat rensning. Exporter och backuper rensas inte av appen.
- Alla användare delar verktyg och konfiguration. Inloggning skapar inte egna
  separata arbetsytor eller kundmiljöer.
- Kontoborttagning raderar inte tidigare textloggar.
- Konfigurationsbackup är inte en fullständig backup. Egna profiler, konton,
  filer, databas och hemligheter behöver hanteras enligt [driftguiden](Drift-och-driftsättning).

## Drift och integration

- Medföljande Compose bygger app-imagen lokalt och kör app plus PostgreSQL.
  Guiden förutsätter inte en publicerad färdig app-image.
- Porten binds till värddatorns loopback. Publik åtkomst kräver en separat
  tunnel eller anpassad HTTPS-proxy, inte bara ett annat portnummer.
- Kör en appinstans per installation. Jobbägarskap, status och inloggningsspärrar
  är inte samordnade för flera instanser. Redis för andra begränsningar räcker inte.
- Överbelastning kan ge väntan, 429 eller 503. Kvot, modellhastighet och
  antal granskningsanrop påverkar kostnad och svarstid.
- Annan proxy eller molnplattform behöver särskild granskning. Projektet har
  ingen färdig driftsättning för alla miljöer.
- Ingen komplett övervaknings- eller automatisk backuptjänst ingår.
- `/api/content` är en äldre rutt med ett källfilsberoende. Använd den inte i nya integrationer.
- API:t är inte separat versionshanterat. Kontrollera integrationer vid uppdatering.

## Utvecklingsområden

Tidigare önskemål omfattar bättre klarspråks- och lättlästresultat, tydligare
adminflöden, hjälp att skriva promptar och enklare anpassning av webbinläsning.
Modellstöd, säkerhet och användbarhet behöver följas upp löpande.

Detta är utvecklingsområden, inte löften om funktioner eller leveransdatum.
Skilj på vad som finns i aktuell kod och vad som diskuteras för framtiden.

Förslag och frågor: <marcus.g.pettersson@regionstockholm.se>.
Support och möjlighet att granska bidrag kan inte garanteras.
