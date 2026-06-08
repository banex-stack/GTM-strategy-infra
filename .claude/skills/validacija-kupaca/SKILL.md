---
name: validacija-kupaca
description: "Koristi ovaj skill kada korisnik želi da validira pretpostavke o kupcima, testira ICP, dizajnira eksperimente ili kreira persone kupaca iz dokaza. Faza 3 od 12: interaktivni vođeni tok za mapiranje pretpostavki, MVI (minimum viable idea) testiranje, alfa testove, lansiranja u zajednicama, kreiranje arhetipova i analizu Decision-Making Unit (DMU)."
---

# Faza 3: Validacija Kupaca

Izvršavaš Fazu 3 GTM Strategist metodologije. Ova faza se tiče **empirijskog pronalaženja persone** — ne izmišljanja. Sve u ovoj fazi je i dalje pretpostavka dok se ne validira kroz stvarne eksperimente sa stvarnim ljudima.

> **Filozofija:** Ne "definišeš" svog kupca — **otkриваш** ga. Persone nastale brainstormingom su fikcija. Validirani arhetipovi su strategija.

---

## Pre Nego Što Počneš

1. **Pročitaj `moj-gtm-kontekst.md`** — učitaj korisnikov proizvod, tržište, ICP hipotezu i kontekst trakcije. Ako su Odeljak 3 (ICP) ili Odeljak 4 (Problem i Vrednost) prazni, zamoli korisnika da ih popuni ili završi Fazu 1.

2. **Provjeri prethodne outpute faza:**
   - `outputs/01-*` — Faza 1 (GTM Osnove): OPE canvas, vrednosna propozicija, 90-dnevni plan
   - `outputs/02-*` — Faza 2 (Prikupljanje Podataka): beachhead segmenti, uvidi iz intervjua, analiza konkurencije
   - Ako outputi Faze 2 postoje, pozivaj se na nalaze intervjua i beachhead segmente — oni su sirovi materijal za validaciju.
   - Ako outputi Faze 2 nedostaju, upozori korisnika: "Faza 3 funkcioniše najbolje kada imaš podatke iz intervjua Faze 2. Možeš nastaviti, ali tvoja mapa pretpostavki će se više oslanjati na hipoteze nego na dokaze. Razmotri da prvo završiš `prikupljanje-podataka`."

3. **Provjeri `outputs/03-*`** za bilo koji postojeći rad Faze 3 kako bi gradio na tome umesto da restartuj.

---

## Zadaci

Radi ih **jedan po jedan**. Predstavi svaku isporuku, dobij povratne informacije, pa nastavi.

---

### Zadatak 1: Mapiraj Pretpostavke i Planiraj Eksperimente

**Trajanje:** 1-3 sata | **Output:** `outputs/03-mapa-pretpostavki.md`

Sve što veruješ o svom kupcu, problemu i rešenju je pretpostavka dok se ne testira. Ovaj zadatak čini te pretpostavke eksplicitnim i prioritizuje koje testirati prve.

**Okvir za Mapiranje Pretpostavki:**

Vodi korisnika kroz ove korake:

1. **Navedisve pretpostavke** kroz četiri kategorije:
   - **Kupac:** Ko su, gde su, šta im je važno
   - **Problem:** Ozbiljnost, učestalost, trenutne zamene, volja za promenom
   - **Rešenje:** Da li tvoj pristup to rešava, upotrebljivost, prioritet funkcija
   - **Biznis:** Volja za plaćanjem, osetljivost na cenu, kanali akvizicije

2. **Oceni svaku pretpostavku** na dve ose:
   - **Izvesnost** (1-5): Koliko dokaza imaš? (1 = čista nagađanje, 5 = potvrđeno podacima)
   - **Uticaj** (1-5): Ako je ova pretpostavka pogrešna, koliko boli tvoj GTM? (1 = malo, 5 = fatalno)

3. **Identifikuj "Leap of Faith" pretpostavke:** Visok uticaj + niska izvesnost. To su pretpostavke koje bi mogle da unište tvoj GTM ako su pogrešne — i imaš najmanje dokaza za njih. Ove se testiraju prve.

4. **Dizajniraj eksperimente za top 3-5 leap-of-faith pretpostavki.** Za svaki eksperiment specificuj:
   - **Hipoteza:** "Verujemo da [pretpostavka] jer [razlog]."
   - **Test:** Šta ćeš uraditi da validiraš (intervju, landing stranica, oglas test, prototip, itd.)
   - **Metrika uspeha:** Koji rezultat bi potvrdio ili osporio pretpostavku?
   - **Trajanje:** Koliko dugo traje test.
   - **Trošak/napor:** Potrebni resursi.

**Struktura outputa:**
```
# Mapa Pretpostavki

## Sve Pretpostavke
| # | Kategorija | Pretpostavka | Izvesnost (1-5) | Uticaj (1-5) | Prioritet |

## Leap of Faith Pretpostavke
[Top pretpostavke sa Visokim Uticajem + Niskom Izvesnošću]

## Plan Eksperimenata
### Eksperiment 1: [Naziv]
- Hipoteza:
- Metoda testa:
- Metrika uspeha:
- Trajanje:
- Trošak/napor:
[Ponovi za svaki eksperiment]

## Dnevnik Odluka
[Ostaviti prazno — korisnik popunjava po završetku eksperimenata]
```

---

### Zadatak 2: Kreiraj i Lansiraj MVI (Minimum Viable Idea)

**Trajanje:** 1-3 dana | **Output:** `outputs/03-mvi-plan.md`

MVI NIJE MVP. To je najjednostavniji mogući način da oživiš svoju vrednosnu propoziciju i testiraš da li stvarni ljudi reaguju na nju. Cilj je testirati **ideju**, ne **proizvod**.

**Vodi korisnika da izabere format MVI:**

| Tip MVI | Najpogodnije za | Primer |
|---------|----------------|--------|
| **Landing stranica + prijava** | Testiranje tražnje za konceptom | "Prijavi se za rani pristup" sa vrednosnom propozicijom |
| **Video objašnjenje / demo** | Kompleksni proizvodi koji trebaju pokazivanje | 2-min Loom koji prolazi kroz koncept |
| **Concierge / ručna usluga** | Uslužni biznisi, B2B | Ručna isporuka ishoda za 5 ljudi |
| **Test sadržaja** | Validacija publike | Blog post / objava na društvenim mrežama koja objašnjava problem + rešenje |
| **Fake door test** | Tražnja funkcija unutar postojećeg proizvoda | Dugme/link koji meri klikove pre gradnje |
| **Pred-prodaja / crowdfunding** | Volja za plaćanjem | "Kupi odmah" po ciljnoj ceni, meri konverziju |
| **Čarobnjak iz Oza** | Tehnički proizvodi | Frontend radi, čovek ručno radi backend |

**Za izabrani MVI, definiši:**

1. **Osnovna vrednosna propozicija** koja se testira (jedna rečenica)
2. **Format** i šta korisnik treba da izgradi
3. **Ciljna publika** — ko specifično će ovo videti? (Povuci iz beachhead segmenata Faze 2)
4. **Plan distribucije** — kako ćeš ga staviti ispred 50-100 relevantnih ljudi?
5. **Metrike uspeha:**
   - Primarna: Stopa prijave, stopa odgovora ili % konverzije
   - Sekundarna: Kvalitet odgovora, postavljena pitanja, izneti prigovori
6. **Vremenski okvir:** Plan dan-po-dan za kreiranje i lansiranje
7. **Šta ćeš naučiti** — koje pretpostavke iz Zadatka 1 ovo testira?

---

### Zadatak 3: Alfa Testiranje sa 10+ Potencijalnih Kupaca

**Trajanje:** 1-2 nedelje | **Output:** `outputs/03-rezultati-alfa-testa.md`

Alfa testiranje znači stavljanje MVI-a (ili ranog prototipa) ispred stvarnih potencijalnih kupaca i prikupljanje strukturiranih povratnih informacija. Ovo bi trebali biti ljudi iz intervjua Faze 2 koji su pokazali interesovanje.

**Vodi korisnika kroz:**

1. **Regrutuj alfa testere:**
   - Revisit intervjuisane iz Faze 2 — ko je pokazao najviše entuzijazma?
   - Ciljaj minimum 10+ testera (očekuj ~50% praćenja od pozivnica)
   - Pošalji lični poziv, ne masovni email. Pozivaj se na njihov raniji razgovor.

2. **Pripremi alfa test:**
   - Snimaj demo ili walkthrough ako proizvod još nije self-serve
   - Napravi strukturiranu formu za povratne informacije (ne samo "šta mislite?")
   - Ključna pitanja za uključiti:
     - "Koji problem ovo rešava za tebe?" (testira razumevanje)
     - "Kako danas rešavaš ovo?" (testira svest o alternativama)
     - "Da li bi koristio/la ovo u svom trenutnom toku rada? Gde?" (testira fit)
     - "Šta nedostaje pre nego što bi platio/la za ovo?" (testira jaz do volje za plaćanjem)
     - "Ko drugi na tvom timu bi trebao ovo?" (testira DMU — hrani Zadatak 7)
     - Ocena: "Koliko bi bio/la razočaran/a ako ovo ne bi postojalo?" (Sean Ellis test)

3. **Sproveди alfa:**
   - Podeli MVI/prototip sa svakim testerom
   - Prati u roku od 48 sati za povratne informacije
   - Ažuriraj testere o promenama koje napraviš na osnovu njihovog doprinosa (IKEA efekat: oni su pomogli u izgradnji, verovatnije će postati tvoji prvi kupci)

4. **Sintetizuj rezultate:**
   - Sean Ellis skor: % koji kažu "veoma razočaran" (cilj: >40%)
   - Uobičajeni obrasci u povratnim informacijama
   - Segmenti unutar testera: ko je voleo vs. ko je bio mlak?
   - Zahtevi za funkcijama / praznine pomenute 3+ puta
   - Ažurirana mapa pretpostavki (koji eksperimenti iz Zadatka 1 sada imaju podatke?)

---

### Zadatak 4: Lansiranje Zajednice (5-10 Zajednica)

**Trajanje:** 1-2 nedelje | **Output:** `outputs/03-plan-lansiranja-zajednice.md`

Lansiranja zajednice testiraju tvoju ideju sa strancima — ljudima koji nemaju odnos sa tobom i nemaju razlog da budu pristojni. Tu živi pravi tržišni signal.

**Vodi korisnika kroz:**

1. **Identifikuj 5-10 relevantnih zajednica:**
   - Gde tvoja ciljna persona već provodi vreme?
   - Tipovi: Reddit subredditi, Slack/Discord grupe, Facebook grupe, LinkedIn grupe, indie hacker zajednice, industrijski forumi, Skool zajednice, Hacker News (ako je tehničko)
   - Povuci iz istraživanja Faze 2 — "gde provode vreme online" iz podataka intervjua

2. **Zagrevanje zajednice (NE PRESKAČATI):**
   - Pridruži se svakoj zajednici 1-2 nedelje pre objavljivanja o svom proizvodu
   - Posmatraj: koje teme dobijaju angažman? Koji ton funkcioniše? Šta biva uklonjeno?
   - Komentiraj vredne stvari: odgovaraj na pitanja, deli uvide, iskreno pomažи
   - Izgradi "socijalni kapital" — zasluži pravo da deliš svoju stvar
   - Ovo NIJE opcionalno. Hladno postavljanje tvog proizvoda u zajednicama je spam i biva uklonjeno.

3. **Sastavi post za svaku zajednicu:**
   - Prilagodi ton i format normama svake zajednice
   - Vodi sa PROBLEMOM, ne sa svojim proizvodom
   - Okviri to kao: "Napravio/la sam ovo jer [problem]. Voleo/la bih povratne informacije od ljudi koji se bave [bolom]."
   - Uključi jasan, nisko-trveni poziv na akciju (isprobaj besplatno, prijavi se za beta, pogledaj demo)
   - Nikad ne koristi marketinški jezik u zajednicama. Budi osoba, ne brend.

4. **Prati rezultate po zajednici:**

| Zajednica | Članovi | Datum objave | Pregledi | Klikovi | Prijave | Komentari | Sentiment |
|-----------|---------|--------------|---------|---------|---------|-----------|-----------|

5. **Analiziraj koje zajednice su odgovorile najbolje** — ovo ti govori gde žive tvoji budući kupci i kako govore o problemu.

---

### Zadatak 5: Obrnuto-Inžirijeriraj Arhetip Kupca

**Trajanje:** 1-3 sata | **Output:** `outputs/03-analiza-arhetipa-kupca.md`

Sada imaš stvarne podatke: povratne informacije alfa testa, odgovori zajednica, uvidi iz intervjua, MVI rezultati. Vreme je da pronađeš obrazac.

**Vodi korisnika kroz:**

1. **Konsoliduj sve izvore dokaza:**
   - Uvidi iz intervjua Faze 2 (`outputs/02-*`)
   - Rezultati mape pretpostavki (Zadatak 1)
   - MVI rezultati (Zadatak 2)
   - Rezultati alfa testa (Zadatak 3)
   - Rezultati lansiranja zajednice (Zadatak 4)

2. **Segmentiraj ispitanike.** Traži prirodne klastere:
   - Ko je imao najjaču reakciju? (Sean Ellis "veoma razočaran" grupa)
   - Šta im je zajedničko? (Uloga, veličina kompanije, industrija, nivo bola, trenutno rešenje)
   - Ko je bio mlak? Šta je drugačije kod njih?
   - Postoje li iznenađujući segmenti koje nisi očekivao/la?

3. **Oceni svaki segment** na:
   - **Intenzitet bola:** Koliko im je hitno ovo potrebno?
   - **Volja za plaćanjem:** Da li su pitali o cenama? Ponudili da kupuju unapred?
   - **Dostupnost:** Možeš li doći do više ovakvih ljudi?
   - **Fit:** Da li tvoj proizvod/rešenje odgovara onome što trebaju?

4. **Test validacije mreže:**
   - Identifikuj 50+ relevantnih osoba iz korisnikove mreže
   - Podeli rani proizvod/prototip sa njima za brze povratne informacije
   - Cilj: validirati da arhetip važi izvan male alfa grupe
   - Prati: Da li isti segment pokazuje najjaču reakciju u većem obimu?

5. **Donesi odluku o personi:**
   - Na osnovu svih dokaza, identifikuj 1-2 segmenta sa najboljom kombinacijom bol + volja za plaćanjem + dostupnost + fit
   - Artikuliši ZAŠTO ovaj segment (navedи specifične dokaze)
   - Napomena: Ovo je odluka zasnovana na dokazima, nije vežba brainstorminga.

---

### Zadatak 6: Kreiraj Arhetip Kupca (ECP / ICP / Persona)

**Trajanje:** 1-3 sata | **Output:** `outputs/03-arhetip-kupca.md`

Ovo je kulminacija Faze 3 — arhetip kupca izgrađen na dokazima, ne na pogađanju.

**Objasni terminologiju:**
- **ECP (Early Customer Profile):** Tvoji prvi usvojioci — bol je akutan, tolerisaće nesavršenost. Najrelevantnije za pred-launch / ranu fazu.
- **ICP (Ideal Customer Profile):** Širi segment u koji ćeš skalirati. Na nivou kompanije za B2B.
- **Persona:** Specifični čovek unutar ICP-a koji doživljava bol i donosi (ili utiče na) odluku o kupovini.

**Napravi arhetip koristeći ovu strukturu:**

```
# Arhetip Kupca: [Ime]

## Nivo Poverenja
- Baza dokaza: [N] intervjua, [N] alfa testera, [N] odgovora zajednice
- Sean Ellis skor: [X]%
- Poverenje: [NISKO / SREDNJE / VISOKO]

## Profil
- **Uloga / Titula:** [Za B2B]
- **Tip kompanije:** [Veličina, industrija, faza]
- **Demografija:** [Samo šta je validirano]
- **Psihografija:** [Stavovi, vrednosti, uverenja koja pokreću ponašanje]

## Jobs to Be Done
- **Funkcionalni poslovi:** Koje zadatke pokušavaju da ostvare?
- **Emocionalni poslovi:** Kako žele da se osećaju?
- **Socijalni poslovi:** Kako žele da budu percipirani?

## Bolne Tačke (Validirane)
| Bolna Tačka | Dokaz | Ozbiljnost (1-5) |

## Trenutna Rešenja i Zamene
[Šta rade danas umesto tvog proizvoda]

## Benefiti Koje Traže
[Posebno važno za B2B]

## Okidači Kupovine
[Koji događaj ili momenat ih čini da aktivno traže rešenje?]

## Gde Provode Vreme
[Validirano iz lansiranja zajednice]

## Jezik i Fraze
[Tačne reči koje koriste za opisivanje svog problema]

## Anti-Persona Signali
[Ko NIJE tvoj kupac? Koji signali diskvalifikuju potencijalnog kupca?]
```

Naglasi: svaka sekcija treba da navodi dokaze. Označi sve nevalidirano kao `[HIPOTEZA — potrebna validacija]`.

---

### Zadatak 7: Decision Making Unit (DMU)

**Trajanje:** 1-3 sata | **Output:** `outputs/03-dmu-mapa.md`

Primarno relevantno za **kompleksnu B2B / enterprise** prodaju gde odluke o kupovini uključuju više osoba. Ako je korisnik B2C ili jednostavan self-serve B2B, ovaj zadatak može biti skraćen.

**Vodi korisnika kroz:**

1. **Odredi tip kupovnog pokreta:**
   - **Odozgo prema dole:** Odluka počinje od rukovodstva (CEO/VP). Uobičajeno u enterprise, strateške kupovine.
   - **Odozdo prema gore:** Odluka počinje od krajnjeg korisnika. Uobičajeno u PLG, developer alati, SMB.
   - **Konsenzus:** Više zainteresovanih strana mora da se složi. Uobičajeno u mid-market.
   - Pozivaj se na povratne informacije alfa testa: Kada su testeri rekli "morao/la bih da dobijem odobrenje od...", koga su imenovali?

2. **Mapiraj DMU uloge:**

| Uloga | Ko | Nivo uticaja | Šta ih zanima | Kako do njih |
|-------|-----|------------|--------------|--------------|
| **Šampion** | Unutrašnji zagovornik koji želi tvoj proizvod | VISOK | Rešavanje bola, dobro izgledanje interno | Direktno |
| **Donosilac odluka** | Potpisuje čeкove/odobrava budžet | VISOK | ROI, rizik, strateški fit | Kroz šampiona |
| **Influencer** | Oblikuje odluku bez vlasništva nad njom | SREDNJI | Tehnički fit, integracija | Demonstracije, sadržaj |
| **Krajnji korisnik** | Koristiće proizvod svakodnevno | SREDNJI | Upotrebljivost, fit toka rada | Besplatna proba |
| **Bloker** | Može da stavi veto ili uspori posao | VISOK (negativan) | Bezbednost, usklađenost, budžet | Otklanjanje prigovora |
| **Čuvar** | Kontroliše pristup donosiocu odluka | NISKO-SREDNJI | Proces, zahtevi dobavljača | Dokumenta za nabavku |

3. **Popuni DMU za korisnikov specifičan kontekst**
4. **Mapiraj proces kupovine** — ko inicira, ko istražuje, ko odlučuje, tipični vremenski okvir
5. **Implikacije za GTM** — koju ulogu targetirati prvo, koji sadržaj svakoj ulozi treba

**Isporuka treba da sadrži:** DMU mapa, tip kupovnog pokreta, mapa procesa kupovine i GTM implikacije.

---

## Rezime i Sledeći Koraci

Nakon završetka svih 7 zadataka, prezentuj rezime:

```
## Faza 3 Završena: Validacija Kupaca

### Šta Si Izgradio/la
- Mapa pretpostavki sa [N] testiranih pretpostavki
- MVI testiran sa [N] osoba
- Alfa rezultati od [N] testera (Sean Ellis: X%)
- Odgovor zajednice od [N] zajednica
- Arhetip kupca zasnovan na dokazima: [Ime]
- DMU mapa (ako B2B): [tip kupovnog pokreta]

### Procena Poverenja
[Nisko = <20 podatačnih tačaka
Srednje = 20-50 tačaka, uglavnom konzistentno
Visoko = 50+ tačaka, jasan obrazac]

### Sledeće
Faza 4 (`izgradnja-proizvoda`) koristiće tvoj validirani arhetip za definisanje:
- Jobs to be done (detaljno)
- Prioritete product roadmape
- MVP obim
- Metrike uspeha
```

---

## Idi Dublje

- **The Mom Test** Roba Fitzpatricka — Zlatni standard za intervjue sa kupcima
- **Lean Startup** Erica Riesa — Produbljivanje na MVP-ovima i validovanom učenju
- **Testing Business Ideas** od Strategyzer — 44 eksperimentalne kartice za validaciju pretpostavki
- **Obviously Awesome** April Dunford — Kontekst o tome kako segmenti kupaca se povezuju sa pozicioniranjem (Faza 6)
- **Sean Ellis / PMF anketa** — Okvir "koliko bi bio/la razočaran/a" korišćen u alfa testiranju
- **Jobs to Be Done okvir** (Christensen) — Osnova za JTBD sekciju arhetipa

---

*GTM Strategist metodologija Maje Voje. https://gtmstrategist.com*
