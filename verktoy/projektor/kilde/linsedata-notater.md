# Linsedata – notater (generert 2026-10-15)

Fil: `linsedata.json`. Struktur: `{"_meta", "projektorer", "linser", "kilder"}`. Alle kilde-ID-er i `kilder`/`kilde`-feltene peker til `kilder[]` (URL).

## Formel og enheter
- Alle avstandsformler er regnet om til **L [m] = a · W [m] + b**, der W er bildebredde. `a` = effektiv kaststigning, `b` = offset i meter.
- Originalformelen er lagret under `formel.original` (Epson: cm = c·x + d, x = diagonal i tommer; Panasonic: m = c·SD + d, SD i tommer eller meter).
- Bredde per tomme diagonal: 16:10 = 0,021539 m, 16:9 = 0,022138 m.
- **Viktig:** Kastforholdet Epson og Panasonic skriver i spesifikasjonene er L/W ved ca. 100" *med* offset. Selve stigningen `a` er 1–3 % høyere, og `b` er negativ (typisk −3 til −39 cm). Sjekk: ELPLM15 på PU2200 → 1,6017·2,154 − 0,082 = 3,37 m ved 100", som stemmer med Epson-tabellen (337 cm). Oppgitt kastforhold er 1,57, men ren 1,57·W gir 3,38 m ved 100" og 0,6 m for kort ved 1000" (ELPLL08 tele: ca. 2,2 m for kort ved 1000"). Kalkulatoren bør bruke a og b, ikke kastforholdet.

## Hvor måles avstanden fra?
| Merke | Referanse | Status |
|---|---|---|
| Panasonic (3-chip ET-D75LE/D3LE og 1-chip ET-C1) | **Linsens front** ("distance from the front end of the projection lens to the screen") | Bekreftet (RQ35K-manual, ET-C1-spec) |
| Panasonic ET-D75LE95 (speil-UST) | **Speilets reflekterende flate.** Linsespiss = L1+0,029 m, kabinettfront = L1−0,292 m, bakkant = L1−1,072 m | Bekreftet |
| Panasonic: omregning til kabinettfront | L_front = L + L1 (linsefremspring, `linsefremspring_L1_m`) | Bekreftet for listede linser |
| Epson | Ikke oppgitt i tekst. Formlene er identiske på PU2010 (436 mm dypt kabinett) og PU2200 (492 mm) selv om fremspringet er ulikt, så referansen sitter på linsen, mest sannsynlig i linsefront. | **Utledet, ikke bekreftet** |
| Epson ELPLX01/X02/ELPLR04 (fold/speil) | Ukjent | Mål fysisk |
| Barco | Ikke oppgitt i dagens dokumentasjon. Barco viser til lens calculator (±5 %). Et eldre Barco TLD-dokument (2006) målte fra kabinettfront/linsering. Barco publiserer ingen offset, så `b = null`. | Ukjent |

Epsons kalkulator gir sannsynligvis samme tabellverdier. Avvikene brukeren ser kan komme av (1) at man regner med det avrundede kastforholdet i stedet for a/b, (2) at man måler fra kabinettfront: legg til Epsons "Amount of Lens Protrusion" (`fremspring_fra_kabinettfront_mm`), som er opptil 117 mm, (3) at Epson selv oppgir ±5 % toleranse.

## Usikkerheter (verdier satt til null eller merket)
- **Epson-fremspring:** Samme linse har ulikt fremspring i ulike spec-ark (ELPLM15: 26 mm på PU2200, −3,8 mm på L17xx med samme 586×185×492-kabinett, 53 mm på PU2010). Enten ulik målepraksis eller feil i et av arkene. Bør måles.
- **Epson PU1007 lens-kompatibilitet:** Tabellen ble feiltolket ved uttrekk. PU1007 er antatt lik PU1008, fordi ELPLM08 er standardlinse.
- **Epson PQ2200:** Spec-arket oppgir 1920×1080-paneler (4K via pikselskift) på 1,04". Vekten (28,8/29,2 kg) kunne ikke kobles sikkert til modell, så den er satt til null. ELPLX02-kompatibilitet per modell er usikker.
- **Epson ELPLX02-shift:** L17xx-arket gir +20/−5 % V fra grunnstillingen (bildets underkant i linsesenterhøyde) = 45–70 % over linseaksen, og ca. 15 % H. PU2010-tabellen (bunnkant −0,07x til +0,27x cm) og Epson US sier det samme. På PU2200 står den fortsatt uten tall (bare figur i PU2220-arket).
- **Epson ELPLM08** står ikke i formel-, shift- og fremspringstabellen i L17xx/L15xx-spec-arket. `ikke_for_familie` i kompatibiliteten gjør at bygg.py gir L17xx-modellene egen gruppe uten linsen.
- **Epson ELPLM12/ELPLX03 osv.:** Hører til EB-L20000U/L25000U/L30000U og passer ikke PU/L1000. Ikke kartlagt.
- **Panasonic ET-D75LE-formler** er hentet fra PT-RZ31K-spec (16:10). RZ21K-spec merker sine tall 16:10 og har et eget 16:9-sett, så tolkningen av RZ21K-tallene som 16:9 var feil. LE6 og LE8 bruker nå tallene fra RZ21K-, RZ34K- og RQ35K2-spec (0,02027/0,02428 og 0,16051/0,30074 per tomme); RZ31K-spec (2019) avviker 0,6–1 % for disse to. LE10/LE20/LE30/LE40/LE50 er like i RZ21K- og RZ31K-spec. RQ35K/RZ34K/RZ21K har samme 0,96"-DMD og står i samme gruppe i Panasonics linse-specs. PT-RQ35K2/RZ34K2 er revisjoner av RQ35K/RZ34K med samme linser og forskyvning.
- **Panasonic ET-D3LEW200:** 16:10-koeffisientene er bekreftet mot Panasonics tabell. Oppgitt kastforhold gjelder ved 200" (bildestørrelse 200–600"), som forklarer avviket på ca. 3,5 % ved 100".
- **Panasonic "ET-D75LE100"** finnes ikke hos Panasonic. Jeg antok at det betyr ET-D3LEU100/101 (0,37 UST). Formelen er bekreftet mot Panasonics tabell; oppgitt 0,370 gjelder ved 200" (bildestørrelse 200–600"). Sideveis forskyvning er +25 % til én side og 0 % til den andre; kalkulatoren regner sideveis likt begge veier og bruker derfor 0 %.
- **Panasonic ET-D75LE90:** Ingen formel funnet. Den er erstattet av LE95.
- **Panasonic RQ22K/RQ32K (WQXGA):** ET-D75LE-formlene (LE6–LE50), D3LEU100 og D3LEW200 er lagt inn 23.11.2026 fra RQ22K- og RQ32K-spec og linse-specene (m per tomme regnet om med 0,0254 × 0,848 m bredde per tomme). DMD 0,9" og vekt 54,0 kg er bekreftet i Panasonics spec-fil. ET-D3LEW300 gir ±56 % V / ±19 % H på RQ22K (linsens spec). Forskyvningen for D3LEW600 på RQ22K er ikke oppgitt; den er satt lik LE6/D3LEW60 (56/19).
- **Panasonic ET-C1W400/W500/T800/T900/U200:** Formler fra Panasonics linse-spec (m per m diagonal, 16:10), regnet om som de andre ET-C1-linsene. T900 har positiv offset b (+0,29 m), sjekket mot Panasonics tabell. U200 er speil-UST som LE95: avstanden måles fra speilflaten, og forskyvningen (+78–88 % V, ±9 % H) er et område som kalkulatoren bare viser som tekst.
- **Panasonic PT-MZ (LCD, ET-EM-linser):** Ikke dekket, fordi den er lite brukt i utleie for store venues. Kan legges til.
- **Barco shift per linse** publiseres ikke. Bare prosjektornivå er oppgitt ("avhengig av linse"). Barcos prosent er bekreftet i UDX- og G100-manualen: 100 % = bildesenteret flyttet en halv bildehøyde/-bredde. Kalkulatoren regner i % av hel bildehøyde/-bredde, så alle Barco-tall er delt på 2 (Barcos egne tall står i `merknad`). HDX-tall per linse for faste linser er forhandlerdata (Audio General), antatt å være Barco-% og også delt på 2.
- **Barco TLD+ kastforhold:** Barcos egne sider er inkonsistente (f.eks. 1,87–2,56 og 1,89–2,55 for samme linse). JSON bruker tallene i UDX-produktsidens tilbehørsliste for WU, WQ og 0,98", med avvik i `merknad`.
- **Barco TLD+ 0.73 (fast), R9862000:** "0.73" er SXGA+-navnet. Barco oppgir 0,67:1 på WUXGA, og det er tallet som brukes. Navnet er beholdt fordi bygg.py matcher forskyvning per linse på navn.
- **Barco G-linser** fra brukerens liste (1,52–2,03, 2,0–4,0, 3,9–7,8) finnes ikke i dagens G62-manual. Der er det 1,52–2,92 og 2,90–5,50. 2,0–4,0 er en GC-linse for G100.
- **Barco GC 0,65–0,75, 4,0–7,2 og 7,2–10,8:** Delenummer er ikke funnet.
- **Barco G62:** DMD-størrelse er ikke oppgitt.
- **XLD 5,5–8,5** (HDQ-2K40) er ikke tatt med, fordi den ikke passer UDX/HDX.

## Anbefaling til kalkulatoren
1. Bruk a og b per linse og projektorfamilie. Vis hvilket referansepunkt avstanden gjelder (linsefront, kabinettfront eller speil).
2. La brukeren velge "fra linsefront" eller "fra kabinettfront" og legg til fremspringet.
3. For Barco: bruk kastforhold × bredde. Marker at offset er ukjent, og tilby en manuell korreksjon i mm.
4. Vis ±5 % toleranse, som alle tre produsentene oppgir.
- **Ukentlig sjekk 16.11.2026:** Barco F80 GLD-kastforhold regnes mot hele 2716-brikken (Barcos navn gjelder 2560 × 1600). Epson PU22xx/L17xx/PQ22xx har nå sideveis forskyvning per linse (18 %, PQ 16 %); på L17xx oppgir en fotnote ca. 10 % for ELPLU03/U03S/W05 (én kilde). ELPLR04 vises ikke for PU2200 (ikke i Epsons PU2220-spec). PQ2200 bruker PU2200-fremspringet (samme tabell i PQ-spec). ET-D75LE40 L1 = 0,124 (fire spec-filer; RQ35K-manualen sier 0,135).
- **Ukentlig sjekk 23.11.2026:** Epson L17xx/L15xx bruker nå 10 % sideveis for ELPLU03/U03S/W05 (fotnote 8 i både japansk rev3 og engelsk Rev05). PU1007/PU1008 (nøkkel PU1000) bruker PU2010-tabellens fremspring (samme 545 × 164 × 436-kabinett). Nye Panasonic-linser ET-D3LEW10 og ET-D3LET30 (egen optikk, ikke lik LE10/LE30) og PT-REQ15/REZ15 (samme formler som REQ12/REZ12). L1 lagt inn for D3LEW600 (0,232) og ET-C1U100/W300/W400/W500/S600/T700/T800. PT-RZ31K har egen L1-tabell per linse (ca. 30 mm kortere enn RZ21K/RQ35K, bygg.py: 'L1' på prosjektoren). Speillinsene LE95 og C1U200 har negativt fremspring (kabinettfronten står 0,292 / 0,2477 m nærmere lerretet enn speilflaten; RZ31K 0,26). Barco UDM-W22 og TLD+ 1.2 (fast), R9840775 (SXGA+-navn, 1,14:1 på WUXGA, forskyvning ikke publisert for UDX/HDX). Den døde kilden BA_TLD187 er fjernet.
- **Ukentlig sjekk 30.11.2026:** Barco-forskyvningen er delt på 2 (se over); UDM-4K22/UDM-W22 bruker Barcos manualtall 160/150/50 → 80/75/25. Ny Panasonic-linse ET-D3LET40 (nesten samme formel som LE40, men L1 0,135 m; 0,105 på RZ31K). Nye PT-RQ25K/RZ24K/RQ18K/RZ17K (0,8" WUXGA) med egen linsegruppe: formlene er fra RQ25K-, RZ24K-, RQ18K- og RZ17K-spec (02/2025), D3LEW600 er utledet fra avstandstabellen. Nye Epson EB-PQ2010B/W og EB-PQ2008B/W bruker PQ2200-linsene og PU2010-fremspringet (samme kabinett, utledet); forskyvning ±58 % V etter Epson AU/SG (Epson Europa oppgir ±64 %).
- **Ukentlig sjekk 07.12.2026:** Nye Panasonic PT-RQ45K/RZ44K (0,96" WUXGA, 42 000 lm) med egen gruppe: Panasonic oppgir bare D3-linsene og ET-D75LE95, så ET-D75LE10/LE30/LE40/LE90 vises ikke (`ikke_for_familie`); forskyvning som RQ35K. Ny linse ET-D3LES250 (egen optikk, nesten som LE20; L1 0,126 m, 0,096 på RZ31K). Epson: ELPLX02 (PU2010, L17xx) og ELPLX01 (PU1007/PU1008) er UST-linser der bildesenteret alltid ligger over linseaksen (45–70 % og 50–67 %); L17xx-arkets +20/−5 % er målt fra grunnstillingen, der bildets underkant er i linsesenterhøyde. bygg.py gir da negativ «ned», og siden sjekker at bildesenteret ligger innenfor båndet (over eller under aksen, så takmontering opp ned også går). PU2010: ELPLU03/U03S/W05/M08 ±24 % (Epsons bunnkantformel). ELPLR04 har ingen forskyvning på PU2010/PU1007/PU1008/L17xx, heller ikke sideveis.
- **Rettet etter gjennomgang 14.12.2026:** Panasonics speillinser (ET-D75LE95 og ET-C1U200) er nå også bånd målt fra linseaksen, ikke ±5 %: 0,96"-gruppen (RQ35K/RZ34K/RZ31K/RZ21K, RQ35K2/RZ34K2, RQ45K/RZ44K) 68–78 % og side ±12 %, PT-RQ22K 69–84 % og ±21 %, 0,8"-gruppen (RQ25K/RZ24K/RQ18K/RZ17K) 71–93 % og ±14 %, ET-C1U200 78–88 % og ±9 %. Tallene står i Panasonics spec for hver projektor (og LE95-arket).
