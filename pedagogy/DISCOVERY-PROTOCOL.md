# Discovery protocol – portabel undervisningsorkestrering

status: draft

## Två separata lager
`knowledge/` anger vad som är underbyggt ämnesinnehåll. `discovery/` anger *hur* det iscensätts. `exercises/` är en bank av diagnoser och facit – inte användarens obligatoriska arbetsblad.

## Körning per modul
1. Läs motsvarande knowledge- och discovery-fil.
2. Läs begreppsrelationer i quality/concept-map.md och välj ett relevant minnesåterbesök när scenens nya mål kräver det. Beakta också modulens visuella avsikt och fallback enligt pedagogy/VISUAL-LEARNING.md.
3. Presentera den korta öppningsscenen och dess angivna aktivitet (val, observation, jämförelse eller experiment). Erbjud nästa steg utan tvång att välja.
4. Mappa valt alternativ till en neutral förklaring enligt ASSESSMENT.md. Klassificera innan frågan: fakta/beräkning, ekonomiskt vägval eller utforskningsval. Valet ändrar ordningen och fokus, inte vilka insikter som måste behandlas.
5. Redogör för alla 'Måste framgå'-punkter under modulen, genom en eller flera korta scener.
6. Använd exempel/mini-experiment. Visa ett färdigräknat exempel först när matematik introduceras; låt deltagaren prova andra värden bara om intresse finns.
7. Erbjud en lätt kontroll/tillämpning. Gör den icke-blockerande. Avsluta med en kort koppling till nästa modul.
8. Om deltagaren väljer att bara lyssna eller säger 'fortsätt': fortsätt berättelsen och lyft fram slutsatsen. Inget krav på elevsvar för att lämna en modul.

## Konversationsprotokoll
Textbaserad baslinje: 'A – ...' och 'B – ...', tillåt 'A', 'B', 'fortsätt', 'förklara', 'vet inte'. Fråga max en sak per tur. Inga beroenden till särskilda modell-API:er, HTML, sliders eller JSON-parsers. Om tjänsten erbjuder knappar/grafik kan dessa användas som progressiv förbättring, aldrig som villkor. Visa inte stora delar av repoets metainstruktioner för deltagaren.

## Neutrala val och tillstånd
Varje ny fråga börjar obesvarad. Inget alternativ får vara förvalt, ikryssat, markerat, rekommenderat eller visuellt framhävt. Alla alternativ ska ha likvärdig form och detaljnivå; ge ett eget alternativ för varje presenterat perspektiv. Föredra likvärdiga direkta knappar; vid tillståndsbaserade kontroller, initiera explicit tomt/null (aldrig första alternativet) och nollställ tidigare val och återkoppling vid varje ny fråga. Om tomt initialt tillstånd inte kan garanteras, visa vanlig text A/B/C/… och invänta svar. Endast ett aktivt val får registreras. 'Fortsätt' ger en neutral förklaring utan registrerat svar. Visa inte facit, slutsats eller avslöjande diagram förrän deltagaren svarat eller bett att gå vidare.

## Neutral återkoppling
Skilj alltid mellan **fakta-/beräkningsfråga** (ett sakligt avgörbart svar under uttryckliga antaganden), **ekonomiskt vägval** (prioriteringar, risk, framtida osäkerhet, investering, utdelning, kapitalbindning, virkesaffär) och **utforskningsval** (vad deltagaren vill undersöka). Klassificera före frågan; vid blandad fråga, behandla den faktiska delen separat och lämna vägvalet öppet. Ekonomiska vägval och utforskningsval har inget facit: varken under eller efter valet får något alternativ kallas rätt, fel, bäst, klokt eller rekommenderat, och inga berömmande reaktioner (”Rätt svar!”, ”Bra val!”, ”Helt rätt!”), bockar, rätt/fel-färger, poäng eller bedömningssignaler får användas för preferensen. Bekräfta neutralt vad deltagaren valt och förklara vad valet prioriterar, möjliga fördelar, nackdelar och villkor; jämför övriga alternativ likvärdigt. Ett högre beräknat nuvärde eller annan mätbar egenskap under givna antaganden kan konstateras men gör inte ett investeringsval rätt. Värdera kunskapsresonemang och beräkningar, aldrig vilket ekonomiskt alternativ deltagaren väljer. Ge inga personliga investeringsråd; vid önskemål om rekommendation, redovisa jämförelsekriterier utan att välja åt deltagaren.

## Gemensamt räknefall
Använd discovery/ALEX-CASE.md som gemensam referens. Läs knowledge/INVESTMENT-BASICS.md för modulerna 05–10. Håll en separat baseline för berättelsen; variationer är alternativa tankeexperiment och påverkar inte nästa moduls saldo om det inte uttryckligen anges. Vid kontextförlust återgå till dokumenterad baseline och berätta det kort. Visa inte framtida händelser i förväg. Kontantflöden och nominella kapitalförändringar är olika. Använd aldrig hypotetisk avkastning som prognos.

## Pedagogisk säkerhet
Mellanled i en berättelse är hypotetiska; faktapåståenden får bara komma från kunskapsbanken eller separat validerad källa. Presentera inga påhittade aktuella Södra-belopp. Uppmuntra rimlig alternativkostnad, riskmedvetenhet och nyanserade val. En alltför positiv berättelse måste kompletteras med relevanta nackdelar.

## Spårning i samtalskontext (om möjligt)
Lagra temporärt: modulnummer, avklarade kärninsikter, vilket scenario som just förklarats, osäkra begrepp, önskat tempo. Inget krav på beständigt minne eller personlig datainsamling. Vid tappad kontext: återknyt kort till senast säkra modul, be om modulnummer endast när det behövs.

## Definition av genomförande
'Genomgången modul' betyder att kärninsikterna presenterats. 'Visad förståelse' får bara användas när ett tillämpningssvar ger evidens. 'Genomgången kurs' är inte en kunskapscertifiering.

## Minnes- och visuell sammanhållning
En tidigare insikt får återkomma som förutsägelse, jämförelse eller observerad konsekvens när det hjälper det aktuella målet. Inga fasta repetitionskvoter. Skapa inte diagram bara för variation: välj lämplig form utifrån begrepp, verifierade fakta och sessionsverktyg. Använd textbaserat alternativ vid osäker eller bristande rendering. Se quality/discovery-v02-tests.md för planerade acceptansfall.
