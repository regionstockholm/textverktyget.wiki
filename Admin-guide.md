# Admin-guide

Adminpanelen styr hela installationen. Ändringar gäller alla användare, inte
bara den som är inloggad. Börja med en testtext och ändra en sak i taget.

## Logga in

Öppna `/admin-ui` på installationens adress, lokalt exempelvis
`http://localhost:3000/admin-ui`. Ange `ADMIN_API_KEY` från serverns `.env`.
Det finns ingen standardnyckel.

Efter godkänd inloggning använder webbläsaren en separat signerad cookie som
gäller i en timme. Adminnyckeln sparas inte i localStorage. Logga ut med
adminpanelens utloggningsknapp. Vanliga användarkonton ger aldrig adminåtkomst.

## Rekommenderad ordning vid första användningen

1. Hämta en konfigurationsbackup under **Backup**.
2. Välj och testa AI-tjänst och modell.
3. Anpassa roll och avsändarens intention till din verksamhet.
4. Kontrollera uppgifter, målgrupper och ordlista.
5. Prova både korta och långa texter och kontrollera granskningsstatus.
6. Bestäm lagringstid för textlogg och informera användarna.
7. Skapa användarkonton om inloggning är aktiverad.
8. Hämta en ny backup när anpassningen är klar.

## AI-tjänst och modell

API-nycklar och anslutningsuppgifter anges i `.env` på servern, inte i
adminpanelen. Efter ändrad `.env` behöver app-containern återskapas:

```sh
docker compose up -d --force-recreate app
```

Hämta den aktuella konfigurationen i adminpanelen. Under AI-inställningarna:

1. Välj **AI-provider (global)** och modell. En provider är en AI-tjänst eller
   modellserver. Tjänster som saknar miljökonfiguration är avstängda.
2. Kontrollera modellens svarslängd, tänkande och eventuella sökinställning.
3. Kör **Testa anslutning och modell**. Testet skickar en kort prompt och kan
   kosta pengar. En konfigurerad nyckel garanterar inte modellåtkomst.
4. Klicka på **Spara och aktivera AI-inställningar**.

Nya jobb använder det sparade valet. Pågående jobb behåller sin konfigurationsbild.
Normalt används samma modell i hela flödet. Separata uppgifts- och
bakgrundsmodeller kan anges under **Avancerat**.

Vid modellbyte sätts svarstaket till ungefär 95 procent av modellens registrerade
maximum, med hänsyn till kontextutrymme. Tänkande slås normalt på om modellen
stöder det. Taket gäller per AI-anrop och kan även omfatta tänkande-tokens.
Ladda sparade providerinställningar om du vill återgå till egna värden.
**Återställ modellens standardvärden** ändrar formuläret; spara sedan.

Modellistan kommer från en lokal katalog, inte från en automatisk sökning hos
leverantören. Läs uppgifter om granskningsdatum, gränser och adapterstöd.
Förhandsmodeller kräver ett uttryckligt val. Pensionerade modeller kan inte
aktiveras. Ett lyckat live-test i en installation garanterar inte åtkomst i en annan.

Reservprovider är valfri och måste väljas uttryckligen. Den används vid
tillfälliga fel och behöver egna fungerande modellinställningar. En molnbaserad
reserv till en lokal modell kan innebära att text skickas till molnet.

## Avsändare, målgrupper och ordlista

- **Roll och avsändarens intention:** beskriv vem som talar, till vem och med
  vilket syfte. Medföljande innehåll utgår från Region Stockholm.
- **Klarspråksregler:** ange gemensamma krav på begriplighet och faktatrohet.
- **Målgrupper:** ordna målgrupper i kategorier och beskriv deras behov.
- **Ordlista:** ange ord och föreslagna ersättningar. Kontrollera böjningar och
  betydelse i resultatet; listan är en AI-instruktion, inte en garanti.

Promptar kan ha sparade versioner. Kontrollera vilken version som är aktiv.
Nya standardpromptar skriver inte över tidigare anpassningar automatiskt.

## Uppgifter

En uppgift består av namn, instruktioner och inställningar. Beskriv vilket
resultat du vill ha: språk, form, längd och vad som måste bevaras.
Undvik motstridiga krav mellan uppgiften och de gemensamma instruktionerna.

| Inställning | Betydelse |
| --- | --- |
| Aktiv för användare | Om uppgiften ska kunna väljas i verktyget. |
| Visa målgrupp | Om användaren ska välja målgrupp för uppgiften. |
| Omskrivningsutkast | Om hela underlaget först ska få en gemensam disposition. |
| Tänkande | Om modellen ska använda tänkande när uppgiften utförs, där det stöds. |
| Sökning / grounding | Om uppgiftsanropet ska ärva, stänga av eller slå på stödd webbsökning. |

**Tänkande** gäller uppgiftskörningen. Analys, utkast, kvalitetsgranskning och
rättning har egna inställningar. Vissa modeller kan inte stänga av tänkande;
då är kontrollen låst. Modellens och adapterns stöd styr vad som kan skickas.

**Sökning / grounding** har tre val:

- **Providerstandard:** ärv den sparade tjänstens sökinställning där modellen stöder den.
- **Av för uppgiften:** skicka inget sökverktyg i uppgiftsanropet.
- **På för uppgiften:** kräv stöd i den modell och adapter som faktiskt används.
  Saknas stöd avbryts jobbet, även vid byte till reservprovider.

Sökverktyget gör sökning möjlig; modellen avgör om den behöver söka.
Bakgrundsanrop och utkast följer providerstandarden. Kvalitetsbedömning använder
inte sökning. Källor från Google visas som textlänkar när grounding-data returneras.

## Kvalitet och kapacitet

Inställningar för granskning, rättningsförsök, kö, samtidiga jobb, API-gränser,
providerkvoter och filstorlek påverkar kostnad och belastning. Börja med
standardvärden och ändra efter mätning. Fler samtidiga jobb ger inte automatiskt
snabbare svar om AI-kontots kvot är begränsad.

Filstorleken kan sättas till 1–100 MiB, normalt 50 MiB. Användaren behöver
ladda om sidan för att få den nya gränsen.
Se [konfigurationsguiden](Konfiguration,-miljö-och-runtime).

## Användare

Sidan för användare används när `USER_LOGIN_ENABLED=true`. Skapa konton med
unika användarnamn och genererade lösenord. Användarnamn får ha högst 100 tecken
och lösenord minst 16 tecken och högst 72 UTF-8-bytes. Lämna lösenordet via en säker kanal.
Endast lösenordshashar lagras. För att byta lösenord tar du bort och skapar
kontot på nytt. Gamla sessioner kan då inte användas, även om namnet återanvänds.

Alla användare delar uppgifter och inställningar. Kontoborttagning raderar inte
tidigare textloggar. Användare har inte egna separata arbetsytor.

Den separata **användarbackupen** innehåller användarnamn och lösenordshashar,
inte sessioner eller textloggar. Import kräver en tom användarlista och avslutar
gamla användarsessioner. Lösenorden fungerar igen efter återställningen.
Förvara filen som känslig information.

## Textlogg

Textloggning är aktiv även utan inloggning. Under **Textlogg** kan du ändra
lagringstiden, hämta CSV och återgå till värdet i `.env`.
En sparad överstyrning gäller hela installationen och finns kvar efter omstart.
Tillåtna värden är 30–36500 dagar; standard är 30.

CSV innehåller användarnamn, UTC-tid och text. Servern exporterar i batcher,
men webbläsaren håller nedladdningen i minnet. Stora exporter kan därför bli
tunga. Kalkylbladsformler neutraliseras med apostrofprefix.
Exporter rensas inte automatiskt. Se [lagringsguiden](Datamodell-och-lagring).

## Konfigurationsbackup

**Backup** exporterar promptar, uppgifter, målgrupper, ordlista och
AI-/driftinställningar i konfigurationsformatet. API-nycklar, användarkonton,
sessioner och textloggar ingår inte. Den separata textloggens lagringsöverstyrning
ingår inte heller.

Nuvarande format är version 7. Version 4, 5 och 6 uppgraderas vid import.
Saknat tänkandeval i version 4 blir på; saknat sökval blir providerstandard.
Den AI-tjänst som aktiveras måste vara konfigurerad i servermiljön.
Import kan ersätta befintlig konfiguration: spara en aktuell backup först.

En konfigurationsbackup är inte en fullständig återställningskopia.
Följ [driftguiden](Drift-och-driftsättning) för hela installationen.
