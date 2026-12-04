# Predloga za PR pregled (AI analiza zakona)

Analiza je sestavljena iz dveh delov na Pull Requestu:
1. **Glavni komentar PR pregleda (PR Review Body)**
2. **Vrstični komentarji na diffu (Inline PR Review Comments)**

---

## DEL A: Glavni komentar PR pregleda

```markdown
# AI analiza: <KRATICA / Oznaka novele> — <Polno ime zakona>

- **Datum analize:** YYYY-MM-DD
- **Status predloga / zakona:** (veljavni zakon – prvi pregled / v javni obravnavi / v proceduri DZ / sprejet / referendum)
- **Oznaka / EPA / PISRS:** <povezava do uradnega besedila>
- **Predlagatelj:** <ministrstvo / skupina poslancev / ...>

> **Opomba o AI in metodologiji:** Ta pregled je pripravila umetna inteligenca na podlagi javne metodologije analize, objavljene v tem repozitoriju (povezava do metodologije je v [`README.md`](https://github.com/janezZakon/zakonodaja)), in spodaj navedenih virov. Poglavja 1–5 so strogo dejstvena; šele 6. poglavje vsebuje normativno oceno skozi [`KOMPAS.md`](https://github.com/janezZakon/zakonodaja/blob/main/KOMPAS.md). Podrobna kritika posameznih členov je dodana kot **vrstični komentarji neposredno na diffu** spremenjenih matičnih zakonov (zavihek *Files changed*). Če opazite napako ali manjkajoč vir, prosimo za popravek v komentarjih.

---

## 1. Povzetek v 1 minuti
- **Kaj se dejansko spreminja:** (3–5 kratkih alinej v preprosti slovenščini)
- **Kdo pridobi in kdo nosi breme:** (kratko, konkretno)
- **Glavna ugotovitev:** (2–3 stavki: kaj je dobro, kje so glavne težave, kaj pokaže dolgoročni pogled)

---

## 2. Pregled ključnih sprememb po členih

| Člen | Matični zakon | Prej | Predlog / Zdaj | Praktični pomen |
|---|---|---|---|---|
| X. člen | `KRATICA` | ... | ... | ... |

*(Podrobna kritika teh členov je pripeta kot vrstični komentarji neposredno na spremenjene datoteke v `zakoni/`.)*

---

## 3. Javna razprava: podporniki, nasprotniki in institucije

### Argumenti podpornikov (najmočnejša oblika)
- **[Vir / akter]:** ... ([vir](URL))

### Argumenti nasprotnikov in kritikov (najmočnejša oblika)
- **[Vir / akter]:** ... ([vir](URL))

### Mnenja strokovnih institucij (ZPS DZ, Fiskalni svet, UMAR, Računsko sodišče, Varuh, eDemokracija)
- **[Institucija]:** ključne pripombe in opozorila ([vir](URL))

---

## 4. Preverjanje trditev z dejstvi in mednarodne izkušnje

### Preverjanje ključnih trditev obeh strani

| Trditev (in kdo jo navaja) | Ocena | Kaj pravijo podatki / raziskave | Vir |
|---|---|---|---|
| "..." (podporniki) | `Potrjeno` / `Delno` / `V nasprotju` / `Brez podatkov` | ... | [Vir, leto](URL) |
| "..." (nasprotniki) | `Potrjeno` / `Delno` / `V nasprotju` / `Brez podatkov` | ... | [Vir, leto](URL) |

### Mednarodne izkušnje (dejanski rezultati drugje po 3–15+ letih)
- **[Država 1, leto — ukrep]:** kaj so pričakovali vs. kaj se je v resnici zgodilo; kaj so pozneje popravili ([vir](URL)).
- **[Država 2, leto — ukrep]:** ... ([vir](URL)).

---

## 5. Dolgoročna analiza (nad 4-letnim mandatom)

- **0–4 leta (mandatni učinek):** ...
- **5–15 let (učinki drugega reda — prilagoditve trga, institucij in ljudi):** ...
- **15–30+ let (sistemska in medgeneracijska vzdržnost):** odpornost na staranje prebivalstva, gospodarske cikle in menjave oblasti; vprašanje odlaganja stroškov na prihodnje generacije.

---

## 6. Normativna ocena skozi `KOMPAS.md`

> *Ta razdelek je ločen od zgornjega dejstvenega dela in presoja zakon skozi pet načel iz [`KOMPAS.md`](https://github.com/janezZakon/zakonodaja/blob/main/KOMPAS.md).*

| Načelo (`KOMPAS.md`) | Ocena | Konkretna utemeljitev (s sklici na člene) |
|---|---|---|
| 1. Dolgoročnost in medgeneracijska pravičnost | `Krepi` / `Mešano` / `Nevtralno` / `Slabi` / `Ne zadeva` | ... |
| 2. Široka delitev napredka | ... | ... |
| 3. Razumen družbeni razpon | ... | ... |
| 4. Kakovostne in pregledne javne storitve | ... | ... |
| 5. Čas, predvidljivost in osebna avtonomija | ... | ... |

### Zaključna priporočila
- **Dobri deli (vredni podpore):** ...
- **Potrebni popravki pred sprejemom:** ...
- **Dolgoročno problematični deli:** ...

---

## 7. Viri
1. [Naslov vira — Institucija, leto](URL)
```

---

## DEL B: Oblika vrstičnega komentarja na diffu (Inline PR Comment)

Vsak vrstični komentar se pripne neposredno na spremenjeno vrstico konkretnega člena/odstavka v `zakoni/<polno-ime>-<KRATICA>.md` (za samostojne, začasne ali prehodne določbe pa na datoteko samega interventnega zakona):

```markdown
**[<X>. člen <KRATICA> (ZIURS <Y>. člen) — <kratek naslov teme>]**

- **Kaj dejansko naredi:** (1–2 stavka v preprosti slovenščini)
- **Kaj je dobro:** (realna prednost tega člena)
- **Kritika in tveganja:** (pravne luknje, pokvarjeni sklici, možnosti izigravanja, skriti stroški, administrativno breme, učinki drugega reda)
- **Predlog izboljšave:** (konkretna sprememba besedila ali pogoja)
```
