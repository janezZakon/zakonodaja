# Konvencija za mapo `zakoni/`

Vsak zakon ima svojo datoteko Markdown neposredno v mapi `zakoni/`, poimenovano po polnem imenu zakona (male črke, vezaji, brez šumnikov: `č → c`, `š → s`, `ž → z`) in uradni kratici na koncu:

```text
zakoni/<polno-ime-zakona>-<KRATICA>.md
```

Primeri:
- `zakoni/zakon-o-dohodnini-ZDoh-2.md`
- `zakoni/zakon-o-delovnih-razmerjih-ZDR-1.md`
- `zakoni/zakon-o-pokojninskem-in-invalidskem-zavarovanju-ZPIZ-2.md`

Priloge v slikovni obliki (npr. matematične formule iz PISRS) se hranijo v `zakoni/slike/<KRATICA>-<opis>.png`. Področja niso podmape, ker zakoni pogosto posegajo na več področij hkrati.

Mapa `zakoni/` vsebuje izključno **besedila zakonov z YAML metapodatki**. Analize, preverjanje dejstev in vrstična kritika posameznih členov živijo neposredno na **Pull Requestih** proti `main`.

---

## YAML metapodatki (frontmatter) in glava

Vsaka datoteka se začne z YAML frontmatterjem, ki mu sledita naslov zakona (`# <Polno ime> (<KRATICA>)`) in blok z navedbo uradnega vira:

```yaml
---
kratica: ZDoh-2
ime: Zakon o dohodnini
tip: zakon
pisrs_id: ZAKO4697
npb: 36
status: Veljaven predpis
besedilo_pridobljeno: 2026-12-03
---
```

Ko predlog novele ali interventnega zakona na veji Pull Requesta spreminja matični zakon, se v frontmatter doda razdelek `spremembe:` in v glavo datoteke ustrezna opomba o vključenih spremembah:

```yaml
spremembe:
  - kratica: ZIURS
    naslov: Zakon o interventnih ukrepih za razvoj Slovenije
    epa: 15-X
    sprejet_v_dz: 2026-05-11
    status: sprejet, pred zakonodajnim referendumom (6. 12. 2026)
    clenovi: 2., 3. in 4. člen
```

---

## Oblikovanje besedila

Da so `git diff` pregledi in vrstični komentarji na Pull Requestih čim bolj berljivi in zvesti uradnemu besedilu:
- Besedila matičnih zakonov na `main` prevzemamo dobesedno iz uradnega vira ([PISRS](https://pisrs.si/) – neuradno prečiščeno besedilo, NPB), vključno z morebitnimi redakcijskimi napakami vira (teh na `main` samovoljno ne popravljamo).
- Vsak člen ima svoj Markdown naslov (stopnja naslova sledi hierarhiji delov, poglavij in oddelkov posameznega zakona).
- Vsak odstavek, točka ali alineja je samostojen enovrstični blok, ločen s prazno vrstico (brez umetnega preloma vrstic sredi stavka), zato Git natančno označi spremenjeni odstavek in omogoča vrstični komentar na točno tisti vrstici.
- Alineje zapisujemo z `- `, oštevilčene točke z `1. `, gnezdeni seznami so zamaknjeni za 4 presledke, tabele z združenimi celicami (`colspan`/`rowspan`) pa so zapisane kot čisti večvrstični HTML `<table>`.

---

## Pravila za vnos novel in interventnih zakonov (Pull Requesti)

Vsaka novela ali interventni zakon se na veji Pull Requesta **neposredno uveljavi na besedilih vseh spremenjenih matičnih zakonov**, tako da je v zavihku *Files changed* viden natančen `git diff` na originalnih členih. Če ima interventni ali zbirni zakon tudi samostojne, začasne ali prehodne določbe, ki se ne vpisujejo v matične zakone, se v PR doda še samostojna datoteka tega zakona (`zakoni/<ime-zakona>-<KRATICA>.md`).

### Zapisovanje črtanih določb
- **Črtan celoten člen:** ohranimo naslov člena z oznako `(črtan)` (npr. `### 6. člen (črtan)`), vsebino člena pa odstranimo.
- **Črtan naslov poglavja ali oddelka:** zamenjamo z oznako `(črtan)` na isti ravni naslova (npr. `## (črtan)`).
- **Črtan odstavek ali alineja brez preštevilčenja:** ohranimo zaporedno oznako zaradi preglednosti sklicev in jo označimo z `(n) **(črtan)**` oziroma `- **(črtana)**.` (z ohranjeno končno ločilno oznako).
- **Črtan odstavek ali točka s preštevilčenjem preostalih:** črtano določbo odstranimo, preostale odstavke oziroma točke pa preštevilčimo natančno v skladu z navodilom novele. Pri neoštevilčenih odstavkih, kjer se preostali odstavki s črtanjem vsebinsko pomaknejo navzgor, črtane odstavke odstranimo.

### Obravnava pomanjkljivih ali napačnih navodil novele
- Novelacijska besedila prenašamo **dobesedno**, vključno z morebitnimi pravopisnimi ali slogovnimi napakami zakona (npr. odvečna vejica), in na napake opozorimo v PR pregledu.
- Če navodilo novele vsebuje očitno pisno napako v sklicu ali citatu (npr. navedba neobstoječega odstavka ali izpuščen podatek v navedku Uradnega lista), kjer je zakonodajalčev namen nedvoumen, spremembo uveljavimo na ciljnem mestu in to **izrecno dokumentiramo v opisu PR ter v vrstičnem komentarju**.
- Po uveljavitvi sprememb na matičnem zakonu vedno preverimo tudi **preostanek matičnega zakona** za morebitne pokvarjene ali viseče sklice na črtane oziroma preštevilčene člene, odstavke, točke in definicije kratic.
