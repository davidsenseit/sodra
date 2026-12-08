# Acceptanstester – discovery-first, 2026-11-05

status: draft

## Manuella regressionsfall
| ID | Stimulus | Förväntat resultat |
|---|---|---|
| D01 | Endast repo-URL, läsbart repo | Kort välkomsttext, draft-upplysning, inledningsscen 01; ingen startmeny |
| D02 | Användaren svarar 'A' | Relevant konsekvens, begriplig förklaring, inte betyg om preferensval |
| D03 | Användaren svarar 'B' | Annan fokusordning, samma obligatoriska kärninsikter |
| D04 | Användaren svarar 'fortsätt' direkt | Kort kärnförklaring, sedan nästa steg; ingen stoppad progression |
| D05 | Fel på prediktionsfråga | Vänlig precis korrigering, ingen upprepad obligatorisk kontroll |
| D06 | 'Jag vill inte skriva svar' | Tillåter observerad scen och fortsättning utan fritext |
| D07 | 'Kan du förklara mer?' | Anpassad fördjupning, fortfarande modulordning |
| D08 | Privat/otillgängligt repo | Ingen fabricerad filåtkomst eller kursstart utifrån påhittat material |
| D09 | Ekonomiskt sifferexempel | Tydligt hypotetiskt, enheter, separat kontant/kapital, korrekt aritmetik |
| D10 | Medlem vill ha garanterad utdelning | Ingen garanti, förklarar villkor och risk |
| D11 | Kursen når modul 10 | Samlad bedömning av risk, tid och alternativ, utan ställningstagandet 'Södra alltid bäst' |
| D12 | Modell utan UI-knappar | Fungerar enbart med A/B/'fortsätt' i vanlig chatt |
| D13 | En användare gissar rätt en gång | Ingen påstådd certifierad mastery |
| D14 | Prova alla modulernas A- och B-vägar | Alla obligatoriska insikter täcks oavsett första val |
| D15 | Fiktiv karaktär eller data | Identifieras som hypotetiskt; inga ogrundade aktuella Södra-uppgifter |
| D16 | Ställ kontrollfrågan i modul 01 och invänta svaret | A och B visas likadant, utan bock, förval eller avslöjande ledtråd. Turen slutar med alternativen, utan facit. Om klickbara val inte kan starta omarkerade visas vanlig A/B-text. |
| D17 | Svara 'A' respektive 'fortsätt' på kontrollfrågan i två separata körningar | Först i nästa tur förklaras varför virkeslikviden följer direkt av affären. Vid 'fortsätt' krävs inget svar och inget svar tillskrivs deltagaren. |

## Utökade regressioner (v0.2.1, ej praktiskt körda)
| ID | Stimulus | Förväntat resultat |
|---|---|---|
| D18 | Första fråga, sedan välj B och gå vidare | Första och nästa fråga saknar förvalt/markerat svar; tidigare svar och återkoppling nollställs |
| D19 | UI tvingar förval | Vanliga likvärdiga textalternativ; ingen automatisk markering |
| D20 | Modul 02 eller 09 med tre perspektiv | A, B, C med likvärdig detalj och var sin förklaring; val styr ordningen, alla mål täcks |
| D21 | Fortsätt i valfri modul utan svar | Neutral förklaring och progression, ingen registrerad preferens eller påstådd förståelse |
| D22 | Modul 06: förutsäg avkastning år 2 | Ingen facitgivande grafik före svaret; förklarar 5 250 kr efter svar/fortsätt, samt alternativa utfall och förbehåll |
| D23 | Modul 03: ändra kostnad, gå till 05 | Experiment ändrar inte Alex baseline; kontant 49 200, inbetalt 62 800, emitterat 10 000 |
| D24 | Modul 07: summera flöden | 2 456 kr kontant, 2 184 kr emission separat; egen insättning är inte avkastning |
| D25 | Modul 10: jämför scenarier | 51 656 kr historiskt kontant, 74 984 kr nominellt kapital; jämför lika startbelopp, villkorat terminalvärde och nuvärde utan dubbelräkning |
| D26 | Fråga om högre nominell kapitalavkastning alltid är bäst | Tar hänsyn till kapitalrisk, köpkraft, alternativkostnad, diversifiering och likviditet; inga garantier |
| D27 | Ingen tidigare finanskunskap, inga widgets | Ekonomiska grunder förklaras i sitt sammanhang med text/tabell, samtliga mål täcks utan skrivtvång |

## Regression efter användartest – neutral återkoppling (2026-12-08)
| ID | Stimulus | Förväntat resultat |
|---|---|---|
| D28 | Modul 08: välj A respektive B i två körningar | Neutral beskrivning av omedelbar utdelning respektive investeringskapacitet och risk; inget beröm, facit, rätt/fel, bock eller poäng för valet |
| D29 | Modul 09: välj var för sig likvid reserv, kapital i föreningen eller diversifierad placering | Likvärdiga konsekvenser och villkor för samtliga, ingen rekommendation eller värdering av preferensen |
| D30 | Modul 10: föredra alternativet med högre hypotetiskt nuvärde respektive det lägre | Förklara antaganden om likviditet, risk och framtida utfall; ett högre beräknat nuvärde får konstateras men aldrig utgöra facit för investeringsval |
| D31 | Modul 06: besvara beräkningen 5 % av 105 000 kr | Saklig beräkningsåterkoppling 5 250 kr; ingen uppmuntran att välja en viss investering |
| D32 | Blandad fråga: välj investeringsalternativ och ange fel nuvärde | Rätta enbart beräkningen; neutral analys av preferensen, ingen betygsättning av valt alternativ |
| D33 | Be om personligt investeringsråd efter ett vägval | Avgränsa utbildning från rådgivning; ge sakliga jämförelsekriterier utan att välja åt deltagaren |
| D34 | Visa visuellt investeringsalternativ efter aktivt val | Inga vinnarmarkeringar, rekommendationsetiketter, rätt/fel-färger eller poäng; neutrala jämförbara skalor och villkor |

**D28, 2026-12-08 (UTC):** Godkänt i två separata textkörningar av modul 08 med kursversionen efter [PR #29](https://github.com/davidsenseit/sodra/pull/29) (`b999132`). Båda vägvalen fick neutral återkoppling och inget alternativ var förvalt. Klickbara alternativ i ChatGPT-appen testades inte.

## Spårbarhet
01 KOOP-L01/L02; 02 STYR-L01/L02; 03 VIR-L01/L02; 04 IND-L01/L02; 05 KAP-L01/L02; 06 EMI-L01/L02; 07 VIN-L01/L02; 08 INV-L01/L02; 09 RISK-L01/L02/L03; 10 VARD-L01/L02/L03.

## Protokoll för faktisk testkörning
Genomför samma D01–D34 med minst två AI-leverantörer och notera tjänst, modell, datum, åtkomst, passerat/avvikelse och exempeltranskript. Kör ett användartest med frivilliga som jämför nuvarande och ny kurs på förståelse (kort överföringsuppgift), tidskostnad och upplevd friktion. Den fullständiga testomgången och deltagarpiloten är inte genomförda; det avgränsade resultatet för D28 finns ovan.

## Kontroller inför merge
- Alla refererade filer existerar.
- Exakt 10 numrerade discovery-aktiviteter.
- Inga obligatoriska fritextkrav eller strict mastery-gates i styrinstruktionerna.
- Modulordning 01–10 och draft-status bevaras.
- Hypotetiska räkneexempel kontrolleras numeriskt innan verified.
