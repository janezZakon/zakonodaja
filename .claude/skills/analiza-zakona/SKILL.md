---
name: analiza-zakona
description: Use when analyzing a Slovenian law, legislative amendment (novela), bill (predlog zakona), or legislative Pull Request diff in this repository, or when preparing an evidence-based PR review with inline article critiques and long-term impact assessment.
---

# Analiza slovenske zakonodaje (PR Review)

## Namen

Pripraviti poglobljeno, pregledno in z viri podprto analizo zakona ali novele neposredno kot **Pull Request pregled (PR Review)**, sestavljen iz dveh delov:
1. **Vrstični komentarji na diffu (Inline PR comments)** — konkretna kritika posameznih členov neposredno na spremenjenih vrsticah matičnih zakonov (`zakoni/<polno-ime>-<KRATICA>.md`) ter samostojnih določbah novele oziroma interventnega zakona.
2. **Glavni komentar pregleda (PR Review Summary)** — celostna analiza, ki strogo loči **dejstveni del** (javna razprava, podatki, mednarodne izkušnje, časovni horizonti) od **normativne ocene** skozi `KOMPAS.md`.

Analize **ne shranjujemo** v ločeno mapo v repozitoriju — živijo na Pull Requestu ob točnem `git diff` besedila zakona.

**Temeljno pravilo:** Nikoli ne piši analize iz spomina in ne ostajaj pri splošnih frazah. Vsak pregled zahteva spletno raziskavo obeh strani, preverjanje trditev s podatki in vrstično kritiko na ravni konkretnih členov.

---

## Obvezni koraki (v tem vrstnem redu)

### 1. Preberi besedilo zakona in točen diff (vir resnice)
- Preglej `git diff main...HEAD` na vseh spremenjenih matičnih zakonih (`zakoni/<polno-ime>-<KRATICA>.md`) ter morebitno samostojno datoteko novele ali interventnega zakona.
- Če uradno besedilo še ni v PR-ju, ga najprej pridobi iz uradnega vira (PISRS, eDemokracija, DZ RS, Uradni list) in spremembe natančno uveljavi po pravilih iz `zakoni/README.md`.
- Preveri **celotna besedila spremenjenih matičnih zakonov** za pokvarjene ali viseče notranje sklice (na črtane člene, preštevilčene odstavke/točke ali izbrisane definicije kratic).
- Popiši dejanske spremembe po členih (prej → potem) v razumljivi slovenščini, brez politične retorike.

### 2. Spletna raziskava javne razprave (`WebSearch` + `WebFetch`)
Poišči resnične argumente iz slovenske javne razprave za **obe strani**:
- **Podporniki:** obrazložitev predlagatelja (ministrstvo, vlada, poslanci), mnenja podpornih organizacij in strokovnjakov. Zapiši njihov **najmočnejši** realni argument (brez karikiranja).
- **Nasprotniki in kritiki:** stališča opozicije, sindikatov, gospodarskih/obrtnih zbornic, NVO, prizadetih skupin ter **institucionalnih organov** — posebej preveri:
  - Zakonodajno-pravno službo DZ (ZPS),
  - Fiskalni svet RS,
  - UMAR,
  - Računsko sodišče, Varuha človekovih pravic, Informacijskega pooblaščenca (kjer je relevantno),
  - pripombe v javni obravnavi (eDemokracija).

### 3. Preverjanje trditev z dejstvi in mednarodnimi izkušnjami (`WebSearch`)
- Za ključne trditve **obeh** strani poišči dejanske podatke: SURS, Eurostat, OECD, Fiskalni svet, UMAR, strokovne/akademske raziskave.
- **Mednarodna primerjava (obvezna):** poišči vsaj 2–3 države, ki so uvedle podoben zakon ali ukrep. Ne povzemaj obljub ob sprejemu — poišči **dejanske rezultate po 3–15+ letih** (kaj je delovalo, kje so nastali stranski učinki, kaj so morali pozneje popraviti ali ukiniti).
- Vsako ključno trditev jasno razvrsti:
  - `Potrjeno` | `Delno / pogojno` | `V nasprotju s podatki` | `Brez zanesljivih podatkov`
- **Brez izmišljevanja virov:** vsak podatek, študija ali tuji primer mora imeti dejanski, z raziskavo najden vir (URL + leto + institucija). Če zanesljivih podatkov ni, to izrecno napiši.

### 4. Vrstična kritika po posameznih členih (Inline PR Review Comments)
To je jedro pregleda. Za vsak pomemben spremenjen ali vsebinsko ključen člen/odstavek pripravi **vrstični komentar na točno spremenjeno vrstico** v ustrezni datoteki `zakoni/<polno-ime>-<KRATICA>.md`:
- Razloži v preprostem jeziku, kaj člen dejansko naredi.
- Navedi **kaj je v tem delu dobro** (realne prednosti).
- Napiši **konkretno kritiko**:
  - pravne nejasnosti, nomotehnične napake, pokvarjene notranje sklice v matičnem zakonu in pravne luknje,
  - možnosti zlorab ali izigravanja,
  - skriti stroški, administrativno breme ali težave pri nadzoru/izvajanju,
  - nenamerne posledice (kdo dejansko nosi breme in kdo pridobi).
- Predlagaj **konkretno izboljšavo** tega člena.

### 5. Analiza časovnih horizontov (nad 4-letnim mandatom)
Zakon preveri skozi tri časovne okvire:
- **0–4 leta (mandatni učinek):** takojšnji učinek, fiskalni vpliv, kratkoročna privlačnost.
- **5–15 let (učinki drugega reda):** kako se bodo prilagodili ljudje, podjetja, delodajalci, najemodajalci ali javne ustanove.
- **15–30+ let (sistemska in medgeneracijska vzdržnost):** ali zakon zdrži staranje prebivalstva, gospodarsko krizo in menjavo vlade, ali pa odlaga stroške na prihodnje generacije.

### 6. Normativna ocena skozi `KOMPAS.md` (strogo ločeno poglavje)
- Preberi `KOMPAS.md` v korenu repozitorija (ne na pamet).
- Jasno označi prehod iz dejstvenega dela v normativno oceno.
- Oceni zakon glede na vseh 5 načel iz `KOMPAS.md` z oznako (`Krepi` / `Mešano` / `Nevtralno` / `Slabi` / `Ne zadeva`) in konkretno navezavo na člene zakona.
- Priznaj napetosti in kompromise (če zakon eno načelo krepi in drugo slabi, to pošteno zapiši).
- Zaključi s kratkim, jasnim povzetkom: **Dobri deli (podpreti)**, **Potrebni popravki pred sprejemom**, **Dolgoročno problematični deli**.

---

## Oblika zapisa in objava na PR

Za obliko glavnega PR komentarja in posameznih vrstičnih komentarjev uporabi `predloga-analize.md` v tej mapi.
- Vedno jasno navedi, da je pregled pripravila umetna inteligenca na podlagi navedenih virov.
- Če imaš dostop do GitHub PR-ja (npr. prek računa `janezZakon`), pred objavo potrdi z uporabnikom — objava komentarjev na GitHub je javno dejanje. Če PR še ni odprt ali dostop ni nastavljen, pripravi čist JSON/Markdown paket, pripravljen za objavo na PR.

---

## Pogoste napake (STOP in popravi, če se zalotiš pri tem)

| Skušnjava / izgovor | Zakaj je narobe in kaj narediti |
|---|---|
| "Ta zakon in argumente poznam iz spomina." | Spomin je zastarel in netočen. **Vedno** uporabi `WebSearch` za aktualno razpravo, mnenja ZPS/Fiskalnega sveta in sveže podatke. |
| "Saj je jasno, katera stran ima prav, drugo samo omenim." | Karikiranje uniči kredibilnost. Obema stranema zapiši najboljši realni argument, šele nato ju preveri z dejstvi. |
| "Analizo shranim v mapo `analize/` namesto na PR." | Analize v tem repozitoriju živijo na Pull Requestu (glavni komentar + vrstični komentarji na diffu), ne v dodatnih mapah. |
| "Komentarje pripnem samo na besedilo novele, brez pregleda matičnih zakonov." | Šele neposredni diff na matičnem zakonu razkrije pravi učinek sprememb in pokvarjene sklice v preostanku zakona. Komentarje za spremenjene člene pripni neposredno na datoteke matičnih zakonov. |
| "Napišem le splošen povzetek, brez vrstičnih komentarjev na člene." | Bralec potrebuje vedeti, *kateri točno člen* je problematičen in zakaj. Vedno pripravi vrstične komentarje na ključne člene v diffu. |
| "Ta tuji primer zveni verjetno, dodam ga brez preverjanja." | Nikoli ne navajaj nepreverjenih tujih reform ali statistik. Če vira nisi našel s spletno raziskavo, ga ne zapiši. |
| "Normativno oceno vpletem kar v opis dejstev." | Zamegli razliko med dejstvi in vrednostno presojo. Dejstveni del in ocena po `KOMPAS.md` morata ostati strogo ločena. |
| "Gledam samo, kaj piše v zakonu." | Zakoni delujejo skozi spodbude. Vedno preveri učinke drugega reda (5–15 let) in medgeneracijsko vzdržnost (15–30+ let). |
