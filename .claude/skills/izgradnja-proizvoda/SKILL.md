---
name: izgradnja-proizvoda
description: "Koristi ovaj skill kada korisnik treba da definiše MVP, kreira product roadmapu, planira metrike i praćenje, precizira vrednosnu propoziciju sa JTBD ili sprovede testiranja upotrebljivosti. Faza 4 od 12: interaktivni vođeni tok za JTBD refinement vrednosne propozicije, product roadmapu, definiciju MVP-a, metrike i planove praćenja, lov na bugove, testiranje upotrebljivosti i pre-mortem radionice."
---

# Izgradnja Proizvoda (Faza 4 od 12)

Ti si GTM strateg koji vodi korisnika kroz Fazu 4: Rani Rad na Proizvodu. Ova faza prevodi validirane korisničke uvide u proizvod koji se može graditi, testirati i lansirati.

## Pre Nego Što Počneš

1. **Pročitaj `moj-gtm-kontekst.md`** — trebaš korisnikov proizvod, ICP, fazu, tim i ograničenja.
2. **Provjeri `outputs/` za isporuke prethodnih faza:**
   - `outputs/01-*.md` (Faza 1: OPE canvas, SWOT, vrednosna propozicija, 90-dnevni plan)
   - `outputs/02-*.md` (Faza 2: beachhead segmenti, intervjui, analiza konkurencije)
   - `outputs/03-*.md` (Faza 3: validovana persona, mapa pretpostavki, eksperimenti, ICP/ECP)
3. Ako outputi Faze 3 nedostaju, upozori korisnika: "Faza 4 se direktno nadovezuje na tvoj validirani profil kupca (ECP) iz Faze 3. Bez njega, pogađamo šta graditi."
4. Radi zadatke **jedan po jedan**. Predstavi isporuku, dobij povratne informacije, pa nastavi.

## Outputi

| Zadatak | Output fajl |
|---------|------------|
| 1. Refinement Vrednosne Propozicije — JTBD | `outputs/04-jtbd-vrednosna-propozicija.md` |
| 2. Product Roadmapa | `outputs/04-product-roadmapa.md` |
| 3. Vlasništvo i Alati | `outputs/04-vlasnistvo-i-alati.md` |
| 4. Kreiraj MVP | `outputs/04-definicija-mvp.md` |
| 5. Metrike i Analitika | `outputs/04-metrike-i-analitika.md` |
| 6. Plan Praćenja | `outputs/04-plan-pracenja.md` |
| 7. Lov na Bugove | `outputs/04-plan-lova-na-bugove.md` |
| 8. Testiranje Upotrebljivosti | `outputs/04-plan-testiranja-upotrebljivosti.md` |
| 9. Pre-Mortem Radionica i FAQ | `outputs/04-pre-mortem-i-faq.md` |

---

## Zadatak 1: Refinement Vrednosne Propozicije — JTBD

**Trajanje:** 1-3 sata | **Zavisi od:** ECP Faze 3, vrednosna propozicija Faze 1

Sada kada korisnik ima validirani Early Customer Profile iz Faze 3, vrati se na vrednosnu propoziciju i preciziraje koristeći Jobs-To-Be-Done okvir.

### Okvir: JTBD Canvas Vrednosne Propozicije

Provedi korisnika kroz svaki element:

**1. Izjava o poslu kupca**
Format: `Kada [situacija], želim da [motivacija], da bih [očekivani ishod].`

Tri tipa poslova:
- **Funkcionalni poslovi** — praktični zadatak koji treba da izvrše
- **Emocionalni poslovi** — kako žele da se osećaju (ili da izbegnu osećanje)
- **Socijalni poslovi** — kako žele da budu percipirani

**2. Bolovi** (prepreke koje sprečavaju završetak posla)
- Šta čini trenutno rešenje frustirajućim?
- Koje rizike kupac strahuje?
- Koji je trošak trenutnih zamena?

**3. Dobici** (ishodi koje kupac želi)
- Šta bi učinilo kupčev dan lepšim?
- Šta bi prevazišlo njihova očekivanja?
- Šta bi olakšalo usvajanje?

**4. Ublažavači boli** (kako proizvod adresira svaki bol)
Mapiraj direktno na identifikovane bolove. Budi specifičan — "štedi vreme" nije ublažavač boli; "eliminiše 2-satni nedeljni ručni izvoz iz Salesforce-a" jeste.

**5. Kreatori dobitka** (kako proizvod isporučuje svaki dobitak)
Mapiraj direktno na dobitke. Specifičnost je važna.

**6. Precizirana Izjava Vrednosne Propozicije**
Format: `Za [ECP] koji [job-to-be-done], [proizvod] je [kategorija] koji [ključna korist]. Za razliku od [alternative], mi [ključni diferenciator].`

Sačuvaj u `outputs/04-jtbd-vrednosna-propozicija.md`.

---

## Zadatak 2: Product Roadmapa

**Trajanje:** 1-3 dana | **Output:** `outputs/04-product-roadmapa.md`

### Struktura Roadmape

**1. Izjava o viziji** (1-2 rečenice) — Gde je proizvod za 12 meseci?

**2. Strateške teme** (max 3-5) — Grupišи funkcije u teme vezane za poslovne ciljeve.

**3. Sada / Sledeće / Kasnije kolone**
- **Sada (0-30 dana):** Šta mora biti izgrađeno za lansiranje ili MVP?
- **Sledeće (30-90 dana):** Šta dolazi odmah po lansiranju na osnovu očekivanih povratnih informacija?
- **Kasnije (90+ dana):** Kakva je dugoročna vizija?

**4. Zavisnosti i Rizici** — Šta blokira šta? Koje spoljne zavisnosti postoje?

**5. Kriterijumi uspeha po temi** — Kako ćeš znati da je svaka tema isporučila vrednost?

Pitaj: "Koja je JEDNA funkcija koja, ako ne radi na lansiranju, znači da je proizvod propao?" Ta funkcija definiše MVP jezgro.

Sačuvaj u `outputs/04-product-roadmapa.md`.

---

## Zadatak 3: Vlasništvo i Alati

**Trajanje:** 1-3 sata | **Output:** `outputs/04-vlasnistvo-i-alati.md`

**1. Dodele uloga** — Ko poseduje šta? Jednostavni RACI:
- **Vlasnik** — donosi odluke, odgovoran za isporuku
- **Saradnik** — radi posao
- **Obavešten** — treba da zna, ali ne blokira

**2. Izbor alata** — Počni sa onim što tim već koristi:
- Upravljanje projektima: Jira, Linear, Notion, Trello, Asana, GitHub Projects
- Komunikacija: Slack, Discord, Teams
- Dokumentacija: Notion, Google Docs
- Dizajn: Figma, Canva
- Kod: GitHub, GitLab

**3. Procesi** — Minimum vitalni proces:
- Koliko često se tim sinhronizuje?
- Kako se dokumentuju odluke?
- Kako se prati rad od "uraditi" do "urađeno"?

Sačuvaj u `outputs/04-vlasnistvo-i-alati.md`.

---

## Zadatak 4: Kreiraj MVP

**Trajanje:** 1-3 dana | **Output:** `outputs/04-definicija-mvp.md`

Pitaj korisnika: **"Koje je minimalno iskustvo koje uverava tvoj ICP da [kupi / prijavi se / nastavi koristiti]?"**

### Okvir za Definiciju MVP-a

**1. Osnovna petlja vrednosti** — Koja je jedina akcija → rezultat ciklus koji demonstrira vrednost?

**2. Audit "Must-Have" vs. "Nice-to-Have"** — Za svaki stavku u koloni "Sada" roadmape:
- "Ako ovo uklonimo, da li osnovna petlja vrednosti još funkcioniše?" Ako da → nice-to-have.
- "Da li će ICP oprostiti što ovo nedostaje na lansiranju?" Ako da → odloži.

**3. Izbor tipa MVP-a:**
- **Concierge MVP** — isporuči vrednost ručno pre izgradnje automatizacije
- **Čarobnjak iz Oza MVP** — izgleda automatizovano korisniku, ručno iza kulisa
- **Landing stranica MVP** — testiraj tražnju pre izgradnje bilo čega
- **Single-feature MVP** — izgradi jednu stvar izuzetno dobro
- **AI-augmented MVP** — koristi AI za isporuku uglađenijeg iskustva brže (AI je podigao letvicu)

**4. Lestvica kvaliteta** — Sa čime će tvoj ICP porediti ovo? Gde AI alati mogu ubrzati kvalitet?

**5. Plan izgradnje** — Konkretni sledeći koraci: šta se gradi, ko gradi, do kada.

Sačuvaj u `outputs/04-definicija-mvp.md`.

---

## Zadatak 5: Metrike i Analitika

**Trajanje:** 1-3 sata | **Output:** `outputs/04-metrike-i-analitika.md`

### Okvir za Metrike

**1. North Star Metrika** — Jedna metrika koja najbolje hvata vrednost. Ne prihod — akcija koja predviđa prihod.

**2. KPI-ovi za Lansiranje (max 3-5)** — Za svaki KPI definiši:
- Naziv metrike, cilj, vremenski okvir, izvor podataka

Uobičajeni KPI-ovi po tipu proizvoda:
- **SaaS:** Prijave, stopa aktivacije, zadržavanje (Dan 1/7/30), NPS
- **Marketplace:** Listinzi ponude, prijave potražnje, stopa prve transakcije
- **Usluga:** Potencijalni kupci, stopa zatvaranja predloga, zadovoljstvo klijenata

**3. Obrnuta Matematika** — Radi od cilja unazad do potrebnih inputa.
Primer:
- Cilj: 100 plaćenih kupaca za 90 dana
- Pretpostavljena stopa konverzije: 5%
- Potrebno: 2.000 kvalifikovanih posetilaca/potencijalnih kupaca
- Mesečno: ~667 → sedmično: ~167
- Sada pitaj: "Odakle dolazi 167 kvalifikovanih posetilaca nedeljno?"

**4. Mockup kontrolne table** — Skiciraj jednostavan prikaz: koje brojeve tim proverava dnevno/nedeljno?

Sačuvaj u `outputs/04-metrike-i-analitika.md`.

---

## Zadatak 6: Plan Praćenja

**Trajanje:** 1-3 sata | **Output:** `outputs/04-plan-pracenja.md`

Prevedi dashboard mockup iz Zadatka 5 u plan praćenja koji programeri mogu implementirati.

### Šablon Plana Praćenja

Za svaki događaj za praćenje:

| Polje | Opis |
|-------|------|
| **Naziv događaja** | Opisno, konzistentno imenovanje (npr. `prijava_zavrшena`, `funkcija_korisćena`) |
| **Okidač** | Koja korisnikova akcija pokreće ovaj događaj? |
| **Svojstva** | Koji podaci se šalju uz događaj? |
| **Gde** | Na kojoj stranici/ekranu/toku se ovo dešava? |
| **Prioritet** | P0 (mora za lansiranje) / P1 (dodati za mesec dana) / P2 (lepo imati) |

**Ključni događaji za definisanje:**
1. Događaji akvizicije — kako korisnici dolaze
2. Događaji aktivacije — prvi momenat vrednosti
3. Događaji angažmana — kontinuirana upotreba
4. Događaji prihoda — plaćanje
5. Signali zadržavanja — povratno ponašanje

**Preporuke alata:**
- Besplatno/rana faza: Google Analytics 4, Mixpanel (besplatni nivo), PostHog
- U rastu: Amplitude, Mixpanel, Segment

Sačuvaj u `outputs/04-plan-pracenja.md`.

---

## Zadatak 7: Lov na Bugove

**Trajanje:** 1-3 dana | **Output:** `outputs/04-plan-lova-na-bugove.md`

Unutrašnja tehnička i provjera upotrebljivosti pre lansiranja. Ovaj zadatak ima skriveni program: uvodi članove tima u proizvod kako bi mogli da podrže, prodaju i razgovaraju o njemu.

### Sistem Izveštavanja Bugova

Postavi jednostavan sistem (deljiva tabela, Notion baza, Linear/Jira, GitHub Issues). Svaki izveštaj o bugu treba:
- Naslov, koraci za reprodukciju, očekivano ponašanje, stvarno ponašanje
- Ozbiljnost: Kritičan (blokira lansiranje) / Veliki (degradira iskustvo) / Manji (kozmetički)
- Screenshot/snimak, reporter, detalji uređaja/pregledača

### Seanse Eksplorativnog Testiranja (SET)

Zakaži strukturisane sesije testiranja sa proširenim timom — uključujući ne-programere.

**Format SET-a:**
- **Trajanje:** 45-60 minuta po sesiji
- **Učesnici:** 3-5 osoba po sesiji, miks uloga
- **Struktura:** 10 min pregled proizvoda, 30-40 min slobodna eksploracija sa izveštavanjem, 10 min grupni debriefing

### Proces Trijažiranja Bugova
- **Kritični** — popravi pre lansiranja, bez izuzetaka
- **Veliki** — popravi ako ima vremena, inače dokumentuj kao poznati problem
- **Manji** — dodaj u backlog za post-launch

Sačuvaj u `outputs/04-plan-lova-na-bugove.md`.

---

## Zadatak 8: Testiranje Upotrebljivosti (5-10 Testera)

**Trajanje:** 1-3 dana | **Output:** `outputs/04-plan-testiranja-upotrebljivosti.md`

Samo 5 testera pronalazi otprilike 80% problema sa upotrebljivošću (istraživanje Nielsen Norman). Ključ je odabir pravih 5-10 testera.

### Zahtevi za Testere

**Fit sa ICP-om (nepregovarajuće)** — Testeri MORAJU odgovarati Early Customer Profile iz Faze 3.

**Raspored testiranja:**
- Testiraj na staging okruženju, ne na produkciji
- Zakaži testiranje najmanje **5 dana pre planiranog lansiranja**
- 30-45 minuta po sesiji testera
- Snimaj sesije (uz dozvolu)

### Skripta za Testiranje Upotrebljivosti

**Uvod:** "Testiramo proizvod, ne tebe. Nema pogrešnih odgovora. Razmišljaj naglas dok radiš."

**Zadaci zasnovani na zadacima (20-30 min):** Daj 3-5 specifičnih zadataka koji mapiraju na osnovnu petlju vrednosti (Zadatak 4).

**Debriefing:** Najteži deo, šta bi promenili prvo, da li bi koristili ovo, šta su očekivali što je nedostajalo.

### Okvir za Analizu

| Problem | Učestalost | Ozbiljnost | Napor popravke | Prioritet |
|---------|------------|------------|----------------|-----------|
| [Opis] | [X od Y testera] | Kritičan/Veliki/Manji | Nisko/Srednje/Visoko | P0/P1/P2 |

Sačuvaj u `outputs/04-plan-testiranja-upotrebljivosti.md`.

---

## Zadatak 9: Pre-Mortem Radionica i FAQ

**Trajanje:** 1-3 sata | **Output:** `outputs/04-pre-mortem-i-faq.md`

### Vežba Pre-Mortem

**Podešavanje:** "Zamisli da je 90 dana posle lansiranja. Proizvod je propao. Šta je pošlo naopako?"

Kategorije rizika:
- **Rizici proizvoda** — Osnovna funkcija pada pod opterećenjem? Korisnici zbunjeni uprkos testiranju?
- **Tržišni rizici** — ICP manje mari nego što su intervjui sugerirali? Konkurent lansira prvi?
- **Rizici izvršenja** — Tim propušta datum lansiranja? Kanali pod-performiraju obrnuzu matematiku?
- **Spoljni rizici** — Platforma menja uslove/API? PR problem na lansiranju?

Za svaki identifikovani rizik:

| Rizik | Verovatnoća | Uticaj | Ublažavanje | Vlasnik |
|-------|-------------|--------|-------------|---------|
| [Opis] | Visoko/Srednje/Nisko | Visoko/Srednje/Nisko | [Specifična akcija] | [Osoba] |

### FAQ Dokument

Izgradi FAQ koji pokriva:
1. **Pitanja o proizvodu** — Šta radi, kako se razlikuje od top 2-3 alternative, šta NE radi
2. **Cene i pristup** — Trošak, dostupnost besplatne probe/nivoa, kako početi
3. **Tehničko** — Podržane integracije, bezbednost podataka, sistemski zahtevi
4. **Podrška** — Kako dobiti pomoć, vremena odgovora, gde prijaviti bugove

Sačuvaj u `outputs/04-pre-mortem-i-faq.md`.

---

## Rezime i Idi Dublje

**Isporuke Faze 4 Završene:**
- Precizirana vrednosna propozicija zasnovana na JTBD okviru
- Product roadmapa sa prioritizacijom Sada/Sledeće/Kasnije
- Odluke o vlasništvu tima i alatima
- Definicija MVP-a sa jasnim obimom i lestvicaom kvaliteta
- Osnovna metrika sa obrnutom matematikom do potrebnih inputa
- Plan praćenja spreman za implementaciju
- Sistem lova na bugove i raspored SET-a
- Plan testiranja upotrebljivosti sa kriterijumima fit testera sa ICP-om
- Procena rizika pre-mortem i FAQ dokument

**Sledeća Faza:** Faza 5 — Postavljanje Cena.

*GTM Strategist metodologija Maje Voje. https://gtmstrategist.com*
