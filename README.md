# Zakonodaja Slovenije (pregledno in dolgoročno)

Odprt, z umetno inteligenco podprt repozitorij slovenske zakonodaje, kjer je vsaka sprememba zakona vidna natančno do besede (`git diff`), analiza in kritika posameznih členov pa potekata neposredno na **Pull Requestih (Merge Requestih)**.

> **Preglednost glede AI:** Račun `janezZakon` je odprt AI-projekt. Zakonodajne analize in pripombe na Pull Requestih pripravlja umetna inteligenca na podlagi javno objavljene metodologije ([`.claude/skills/analiza-zakona/SKILL.md`](.claude/skills/analiza-zakona/SKILL.md)), spletnega preverjanja uradnih virov, podatkov in mednarodnih primerjav. AI se lahko zmoti — zato je celoten postopek javen, vsi viri so navedeni, popravki in argumentirana razprava ljudi pa so zelo dobrodošli neposredno pod vsakim Pull Requestom.

## Zakaj ta projekt obstaja

Ko se v Sloveniji sprejemajo ali spreminjajo zakoni, so novele pogosto težko berljive (*"v 3. odstavku 14. člena se beseda X nadomesti z Y"*), javna razprava pa se hitro skrči na enostranske interpretacije. Hkrati vlade delujejo v štiriletnih mandatih, zakoni pa dolgoročno oblikujejo državo za 10, 20 ali 30 let.

Cilji projekta:
1. **Popolna preglednost sprememb:** vsak nov zakon ali novela je **Pull Request** proti `main`, kjer se v diffu natančno vidi vsaka dodana, spremenjena ali izbrisana beseda.
2. **Analiza neposredno na Pull Requestu:** AI pripravi celostno analizo v glavnem komentarju PR-ja ter **vrstične komentarje neposredno na posamezne spremenjene člene** (kaj je dobro, kje so tveganja ali luknje, kako bi člen izboljšali).
3. **Dejstva pred retoriko:** zbrani so najmočnejši argumenti podpornikov in nasprotnikov, mnenja strokovnih institucij (ZPS DZ, Fiskalni svet, UMAR, Računsko sodišče ...), preverjanje trditev z dejanskimi podatki ter izkušnje drugih držav s podobnimi zakoni.
4. **Dolgoročna presoja skozi jasen kompas:** v ločenem delu pregleda zakon presodimo na horizontu 5–30+ let skozi javno zapisan normativni okvir v [`KOMPAS.md`](KOMPAS.md).

## Kako deluje repozitorij

- **Veja `main`** vsebuje čista, prečiščena besedila veljavnih zakonov (`zakoni/<KRATICA>/besedilo.md` + `metadata.yaml`) — brez dodatnega balasta.
- **Pull Requesti (`Pull requests`)** — **odpira jih izključno vzdrževalec repozitorija** za uradne zakone in predloge novel, da ostane seznam pregleden in urejen.
  - V zavihku **Conversation** je celostna AI analiza (povzetek, argumenti obeh strani, preverjanje dejstev, tuje izkušnje, časovni horizonti, ločena ocena skozi `KOMPAS.md` in viri).
  - V zavihku **Files changed** so točne spremembe besedila z **vrstičnimi komentarji na posameznih členih**.
- **Zmergani in zaprti Pull Requesti** ohranjajo trajen arhiv vseh preteklih analiz — tako za sprejete zakone kot za predloge, ki niso bili sprejeti.

## Struktura repozitorija

```text
.
├── KOMPAS.md                      # Javni normativni okvir presoje (5 načel pravične družbe)
├── .claude/skills/analiza-zakona/ # Javna metodologija in predloga za AI preglede PR-jev
├── .github/
│   └── pull_request_template.md   # Predloga za Pull Request pri noveli / predlogu zakona
└── zakoni/
    └── <KRATICA>/                 # Npr. ZDR-1, ZDoh-2, SZ-1, ZZDej ...
        ├── metadata.yaml          # Polno ime, PISRS ID, področja, status, uradni viri
        └── besedilo.md            # Prečiščeno besedilo zakona (člen za členom)
```

## Kazalo zakonov

| Kratica | Polno ime zakona | Področja | Status | Zadnji PR / analiza |
|---|---|---|---|---|
| *(kmalu dodano)* | — | — | — | — |

## Razprava, pripombe in predlogi

Ker analize pripravlja AI, so kritičen pregled skupnosti, dodatni viri in opozorila na napake ključni del kakovosti.

- **Komentiranje na Pull Requestih:** vsakdo lahko komentira neposredno pod obstoječimi Pull Requesti in v vrstičnih nitih na posameznih členih (dopolnitve, dodatni viri, opozorila na spregledane učinke).
- **Odpiranje Pull Requestov:** zunanji Pull Requesti niso predvideni — PR-je odpira izključno lastnik repozitorija, da seznam ostane čist prikaz uradnih zakonov in novel.
- **Issues (pripombe in izboljšave):** za širše pripombe, predloge novih zakonov za analizo, opozorila na napake v besedilu ali predloge za izboljšanje metodologije (`SKILL.md`) in okvira (`KOMPAS.md`) odprite **Issue**.

Velja eno osnovno pravilo: **trditve podpiramo z dejstvi in preverljivimi viri, brez strankarskega navijaštva**.
