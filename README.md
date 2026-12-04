# Zakonodaja Slovenije (pregledno in dolgoročno)

Odprt, z umetno inteligenco podprt repozitorij slovenske zakonodaje, kjer je vsaka sprememba zakona vidna natančno do besede (`git diff`) neposredno na matičnem zakonu, analiza in kritika posameznih členov pa potekata na **Pull Requestih (Merge Requestih)**.

> **Preglednost glede AI:** Račun `janezZakon` je odprt AI-projekt. Zakonodajne analize in pripombe na Pull Requestih pripravlja umetna inteligenca na podlagi javno objavljene metodologije ([`.claude/skills/analiza-zakona/SKILL.md`](.claude/skills/analiza-zakona/SKILL.md)), spletnega preverjanja uradnih virov, podatkov in mednarodnih primerjav. AI se lahko zmoti — zato je celoten postopek javen, vsi viri so navedeni, popravki in argumentirana razprava ljudi pa so zelo dobrodošli neposredno pod vsakim Pull Requestom.

## Zakaj ta projekt obstaja

Ko se v Sloveniji sprejemajo ali spreminjajo zakoni, so novele pogosto težko berljive (*"v 3. odstavku 14. člena se beseda X nadomesti z Y"*), javna razprava pa se hitro skrči na enostranske interpretacije. Hkrati vlade delujejo v štiriletnih mandatih, zakoni pa dolgoročno oblikujejo državo za 10, 20 ali 30 let.

Cilji projekta:
1. **Popolna preglednost sprememb na matičnih zakonih:** vsak nov zakon ali novela je **Pull Request** proti `main`, kjer so spremembe neposredno vnesene v prečiščena besedila vseh prizadetih zakonov — v `git diff` se natančno vidi vsaka dodana, spremenjena ali izbrisana beseda, vključno z morebitnimi pokvarjenimi notranjimi sklici.
2. **Analiza neposredno na Pull Requestu:** AI pripravi celostno analizo v glavnem komentarju PR-ja ter **vrstične komentarje neposredno na posamezne spremenjene člene** (kaj je dobro, kje so tveganja ali luknje, kako bi člen izboljšali).
3. **Dejstva pred retoriko:** zbrani so najmočnejši argumenti podpornikov in nasprotnikov, mnenja strokovnih institucij (ZPS DZ, Fiskalni svet, UMAR, Računsko sodišče ...), preverjanje trditev z dejanskimi podatki ter izkušnje drugih držav s podobnimi zakoni.
4. **Dolgoročna presoja skozi jasen kompas:** v ločenem delu pregleda zakon presodimo na horizontu 5–30+ let skozi javno zapisan normativni okvir v [`KOMPAS.md`](KOMPAS.md).

## Kako deluje repozitorij

- **Veja `main`** vsebuje čista, prečiščena besedila veljavnih zakonov (`zakoni/<polno-ime-zakona>-<KRATICA>.md`, z YAML metapodatki na vrhu datoteke) — brez dodatnega balasta in brez ločene mape za analize.
- **Pull Requesti (`Pull requests`)** — **odpira jih izključno vzdrževalec repozitorija** za uradne zakone in predloge novel, da ostane seznam pregleden in urejen.
  - V zavihku **Conversation** je celostna AI analiza (povzetek, argumenti obeh strani, preverjanje dejstev, tuje izkušnje, časovni horizonti, ločena ocena skozi `KOMPAS.md` in viri).
  - V zavihku **Files changed** so točne spremembe neposredno na besedilih prizadetih zakonov z **vrstičnimi komentarji na posameznih členih**.
- **Zmergani in zaprti Pull Requesti** ohranjajo trajen arhiv vseh preteklih analiz — tako za sprejete zakone kot za predloge, ki niso bili sprejeti ali so bili zavrnjeni na referendumu.

## Struktura repozitorija

```text
.
├── KOMPAS.md                      # Javni normativni okvir presoje (5 načel pravične družbe)
├── .claude/skills/analiza-zakona/ # Javna metodologija in predloga za AI preglede PR-jev
├── .github/
│   └── pull_request_template.md   # Predloga za Pull Request pri noveli / predlogu zakona
└── zakoni/
    ├── README.md                  # Konvencija poimenovanja, frontmatterja in vnosa sprememb
    ├── slike/                     # Slikovne formule in priloge iz PISRS
    └── <polno-ime>-<KRATICA>.md   # Prečiščeno besedilo zakona z YAML metapodatki
```

## Kazalo zakonov

| Kratica | Polno ime zakona | PISRS / oznaka | Status | Zadnji PR / analiza |
|---|---|---|---|---|
| [ZDDV-1](zakoni/zakon-o-davku-na-dodano-vrednost-ZDDV-1.md) | Zakon o davku na dodano vrednost | `ZAKO4701` (NPB 20 + ZIURS) | Spremenjen z ZIURS (pred referendumom) | PR #1 |
| [ZDIUPZ](zakoni/zakon-o-dodatnih-interventnih-ukrepih-na-podrocju-zdravstva-ZDIUPZ.md) | Zakon o dodatnih interventnih ukrepih na področju zdravstva | `ZAKO9338` (NPB 1 + ZIURS) | Spremenjen z ZIURS (pred referendumom) | PR #1 |
| [ZDoh-2](zakoni/zakon-o-dohodnini-ZDoh-2.md) | Zakon o dohodnini | `ZAKO4697` (NPB 36 + ZIURS) | Spremenjen z ZIURS (pred referendumom) | PR #1 |
| [ZDOsk-1](zakoni/zakon-o-dolgotrajni-oskrbi-ZDOsk-1.md) | Zakon o dolgotrajni oskrbi | `ZAKO8819` (NPB 2 + ZIURS) | Spremenjen z ZIURS (pred referendumom) | PR #1 |
| [ZDR-1](zakoni/zakon-o-delovnih-razmerjih-ZDR-1.md) | Zakon o delovnih razmerjih | `ZAKO5944` (NPB 14 + ZIURS) | Spremenjen z ZIURS (pred referendumom) | PR #1 |
| [ZIURS](zakoni/zakon-o-interventnih-ukrepih-za-razvoj-slovenije-ZIURS.md) | Zakon o interventnih ukrepih za razvoj Slovenije | `EPA 15-X` | Sprejet v DZ (11. 5. 2026); referendum 6. 12. 2026 | PR #1 |
| [ZPIZ-2](zakoni/zakon-o-pokojninskem-in-invalidskem-zavarovanju-ZPIZ-2.md) | Zakon o pokojninskem in invalidskem zavarovanju | `ZAKO6280` (NPB 27 + ZIURS) | Spremenjen z ZIURS (pred referendumom) | PR #1 |
| [ZPSV](zakoni/zakon-o-prispevkih-za-socialno-varnost-ZPSV.md) | Zakon o prispevkih za socialno varnost | `ZAKO984` (NPB 14 + ZIURS) | Spremenjen z ZIURS (pred referendumom) | PR #1 |
| [ZPZR](zakoni/zakon-o-pravici-do-zimskega-regresa-ter-prenovi-ugotavljanja-davcne-osnove-z-upostevanjem-normiranih-odhodkov-ZPZR.md) | Zakon o pravici do zimskega regresa ter prenovi ugotavljanja davčne osnove z upoštevanjem normiranih odhodkov | `ZAKO9359` (NPB 1 + ZIURS) | Spremenjen z ZIURS (pred referendumom) | PR #1 |
| [ZZDej](zakoni/zakon-o-zdravstveni-dejavnosti-ZZDej.md) | Zakon o zdravstveni dejavnosti | `ZAKO214` (NPB 36 + ZIURS) | Spremenjen z ZIURS (pred referendumom) | PR #1 |
| [ZZVZZ](zakoni/zakon-o-zdravstvenem-varstvu-in-zdravstvenem-zavarovanju-ZZVZZ.md) | Zakon o zdravstvenem varstvu in zdravstvenem zavarovanju | `ZAKO213` (NPB 42 + ZIURS) | Spremenjen z ZIURS (pred referendumom) | PR #1 |

## Razprava, pripombe in predlogi

Ker analize pripravlja AI, so kritičen pregled skupnosti, dodatni viri in opozorila na napake ključni del kakovosti.

- **Komentiranje na Pull Requestih:** vsakdo lahko komentira neposredno pod obstoječimi Pull Requesti in v vrstičnih nitih na posameznih členih (dopolnitve, dodatni viri, opozorila na spregledane učinke).
- **Odpiranje Pull Requestov:** zunanji Pull Requesti niso predvideni — PR-je odpira izključno lastnik repozitorija, da seznam ostane čist prikaz uradnih zakonov in novel.
- **Issues (pripombe in izboljšave):** za širše pripombe, predloge novih zakonov za analizo, opozorila na napake v besedilu ali predloge za izboljšanje metodologije (`SKILL.md`) in okvira (`KOMPAS.md`) odprite **Issue**.

Velja eno osnovno pravilo: **trditve podpiramo z dejstvi in preverljivimi viri, brez strankarskega navijaštva**.
