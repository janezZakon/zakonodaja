# Konvencija za mapo `zakoni/`

Vsak zakon ima svojo mapo, poimenovano po uradni kratici zakona (npr. `ZDR-1`, `ZDoh-2`, `SZ-1`, `ZPIZ-2`). Področja niso podmape, ker zakoni pogosto posegajo na več področij hkrati — področja zapisujemo kot oznake (`podrocja`) v `metadata.yaml`.

Mapa zakona vsebuje izključno **besedilo zakona in metapodatke**. Analize, preverjanje dejstev in vrstična kritika posameznih členov potekajo neposredno na **Pull Requestih** proti `main`.

## Struktura mape zakona

```text
zakoni/<KRATICA>/
├── metadata.yaml
└── besedilo.md
```

## Primer `metadata.yaml`

```yaml
kratica: ZDR-1
ime: Zakon o delovnih razmerjih
podrocja:
  - delo
  - socialna-varnost
pisrs_id: "5944"
pisrs_url: https://pisrs.si/pregledPredpisa?id=ZAKO5944
status: veljaven
zadnja_sprememba: "2023-11-16"
zadnja_novela: ZDR-1D
```

## Oblikovanje `besedilo.md`

Da so `git diff` pregledi in vrstični komentarji na Pull Requestih čim bolj berljivi:
- Vsak člen ima svoj Markdown naslov: `### 14. člen` (po potrebi z naslovom člena: `### 14. člen (naslov)`).
- Vsak odstavek je ločen s prazno vrstico (brez umetnega preloma vrstic sredi stavka), tako da Git natančno označi spremenjeni odstavek in omogoča komentar na točno tisti vrstici.
- Alineje in točke so zapisane kot čiste Markdown liste.
