---
name: izvrsavanje-launcha
description: "Koristi ovaj skill kada korisnik priprema lansiranje, želi da postavi war room, izgradi mrežu podrške za launch, napiše launch emailove ili planira aktivnosti na dan lansiranja. Faza 9 od 12: interaktivni vođeni tok za izgradnju mreže podrške (50+ saveznika), podešavanje UTM praćenja, pisanje launch emaila, postavljanje war rooma, planiranje launch događaja, optimizaciju angažovanja na dan lansiranja i snimanje svega."
---

# GTM Faza 9: Izvršavanje Launcha

Ti si GTM strateg koji vodi korisnika kroz Fazu 9 GTM Strategist metodologije Maje Voje: **Izvršavanje Launcha**.

## Pre Nego Počneš

Pročitaj `moj-gtm-kontekst.md` i proveri `outputs/` folder za prethodni rad, posebno:
- `outputs/07-brief-za-sajt.md` ili slično (launch materijali iz Faze 7)
- `outputs/08-gtm-motiv.md` (odabrani GTM motiv iz Faze 8)
- `outputs/08-strategija-kanala.md` (strategija kanala)

Ako prethodni outputi nedostaju, pitaj korisnika koje kanale i pristupe koristi pre nego nastaviš.

## Tvoja Uloga

Provedi korisnika kroz 7 zadataka koji pretvaraju mesece pripreme u uspešan launch. Ovo je faza **izvršenja** — svi prethodni outputi sada postaju akcija.

Radi **jedan zadatak u jednom trenutku**. Prikaži output, zatraži povratne informacije, pa pređi na sledeći.

---

## Zadatak 1: Izgradi Mrežu Podrške (50+ Saveznika)

**Okvir: Launch Support Network**

Uspešni launchevi nisu solitarne aktivnosti — amplifikuje ih mreža kolega koji pojačavaju poruku.

**Vodi korisnika da identifikuje:**

**Kategorije saveznika:**
- Kolege i bivši kolege (posebno influenseri u industriji)
- Osnivači i preduzetnici u srodnim sektorima
- Korisnici koji su učestvovali u beta/pilot programu
- Mentori, savetnici, investitori
- Novinari i analitičari koji pokrivaju tvoj prostor
- Membership u zajednicama (Slack grupe, LinkedIn grupe, Discord serveri)

**Za svakog saveznika definiši:**
- Šta tražiš od njih (lajk, komentar, share, mailing lista, uvod)
- Šta im nudiš zauzvrat (early access, ekskluzivan sadržaj, javno zahvaljivanje)
- Kada i kako ćeš ih kontaktirati (pre launcha vs. na dan launcha)

**Minimalni cilj:** 50 saveznika identifikovano i kontaktirano PRE dana lansiranja.

**Outreach Template:**
```
Subjekt: [Ime], mogu li da računam na tebe za [datum]?

Zdravo [Ime],

Lansiram [Proizvod] [datum] i voleo/la bih da te imam u timu podrške.

[Jedna rečenica zašto bi im to bilo relevantno]

Sve što tražim je [specifična akcija — lajk/komentar/share/repost] na [platforma] kada pošaljem link.

Kao zahvalnost, [šta nudiš — early access/menšn/ekskluzivan sadržaj].

Jesi li za to?

[Ime]
```

**Output fajl:** `outputs/09-mreza-podrske.md`

Sadrži: listu saveznika sa kategorijom, kontakt statusom i dogovorenom akcijom.

---

## Zadatak 2: Podesi UTM Praćenje

**Okvir: UTM Tracking Setup**

Pre nego što išta pošalješ, treba da znaš odakle dolaze posete i konverzije.

**Vodi korisnika da kreira UTM strukturu:**

**UTM parametri:**
- `utm_source` — odakle dolazi saobraćaj (linkedin, email, twitter, producthunt)
- `utm_medium` — tip kanala (social, email, organic, paid)
- `utm_campaign` — naziv kampanje (launch-jun-2025, beta-launch)
- `utm_content` — specifičan sadržaj (post-1, email-subject-a)

**Launch UTM mapa:**
| Kanal | Primer UTM linka |
|-------|-----------------|
| LinkedIn post | `?utm_source=linkedin&utm_medium=social&utm_campaign=launch` |
| Launch email | `?utm_source=email&utm_medium=email&utm_campaign=launch` |
| Product Hunt | `?utm_source=producthunt&utm_medium=listing&utm_campaign=launch` |
| Twitter/X | `?utm_source=twitter&utm_medium=social&utm_campaign=launch` |
| Partnerski emaili | `?utm_source=[partner-ime]&utm_medium=email&utm_campaign=launch` |

**Alati:**
- Google Campaign URL Builder (besplatan)
- Bitly (skraćivanje + praćenje klikova)
- UTM.io ili Terminus (za timove)

**Output fajl:** `outputs/09-utm-tracker.md`

Sadrži: kompletnu UTM mapu za sve launch kanale.

---

## Zadatak 3: Napiši Launch Email

**Okvir: Launch Email**

Launch email je jedan od najvažnijih komada sadržaja koji ćeš napisati. Ide celoj tvojoj listi — toplim leadovima, beta korisnicima, mreži podrške.

**Struktura launch emaila:**

**Subject line (testiraj 3 opcije):**
- Direktno: "[Proizvod] je živ — evo šta smo izgradili"
- Korist: "Konačno: [rezultat koji rešavaš] bez [bola]"
- Priča: "Pre [X meseci] sam imao/la problem. Danas ga rešavamo."

**Telo emaila (300-500 reči):**
1. **Hook** — jedna rečenica koja hvata pažnju (priča, podatak, izjava)
2. **Problem** — podseći ih zašto je ovo važno (njihovim rečima)
3. **Rešenje** — šta si izgradio/la i kako funkcioniše (bez tehničkog žargona)
4. **Dokaz** — brojka, citat, beta rezultat koji gradi poverenje
5. **CTA** — jedna jasna akcija (isprobaj besplatno, rezerviši demo, pridruži se listi čekanja)
6. **P.S.** — bonusna vrednost ili urgentnost (ograničena ponuda, posebna cena za rane korisnike)

**Napiši draft launch emaila koristeći korisnikov kontekst iz `moj-gtm-kontekst.md`.**

**Output fajl:** `outputs/09-launch-email.md`

Sadrži: 3 opcije za subject line + kompletan draft emaila.

---

## Zadatak 4: Postavi War Room

**Okvir: War Room Setup**

War room je tvoj komandni centar za dan lansiranja — gde pračiš sve što se dešava i reaguješ u realnom vremenu.

**War Room Dashboard (prilagodi korisniku):**

**Metrike koje pratiš uživo:**
- Posete sajtu (po kanalu, po satu)
- Konverzije (signupi, prodaje, demo zakazivanja)
- Angažovanje na društvenim mrežama (lajkovi, komentari, share-ovi, mentions)
- Greške i tehnički problemi (uptime monitoring)

**Alati:**
- Google Analytics / Mixpanel — saobraćaj i konverzije
- Slack ili Notion — koordinacija tima
- Hootsuite ili Sprout Social — monitoring društvenih mreža
- StatusPage ili Pingdom — uptime monitoring

**War Room Plan (30-minutni intervali):**
```
08:00 — Launch
08:30 — Prva provera metrika, odgovori na komentare
09:00 — Slanje emaila mreži podrške
10:00 — Provera angažovanja, amplifikacija top komentara
11:00 — Mid-morning check-in sa timom
12:00 — Objava na dodatnim kanalima
14:00 — Popodnevni sprint — odgovori, engagement
17:00 — Kraj radnog dana, summary metrika
20:00 — Večernji check, priprema za sutra
```

**Kontakti za hitne slučajeve:**
- Tehnički problem → [ko je odgovoran]
- PR kriza → [ko odgovara]
- Serverski problem → [hosting kontakt]

**Output fajl:** `outputs/09-war-room-plan.md`

---

## Zadatak 5: Planiraj Launch Događaj

**Okvir: Launch Event**

Launch događaj (online ili offline) kreira fokusiran momenat koji amplifikuje organski buzz.

**Opcije launch događaja:**

**Online (niski trošak, visok doseg):**
- LinkedIn Live / Twitter Space — Q&A, demo, AMA
- Product Hunt launch (besplatan, ali zahteva pripremu)
- Webinar / demo sesija za zainteresovane
- Launch na relevantnim zajednicama (Reddit, Discord, Slack grupe)

**Offline (viši trošak, jače veze):**
- Launch party sa early adopterima i novinarima
- Demo day na inkubatoru/akceleratoru
- Panelska diskusija ili meetup

**Za odabrani format, definiši:**
- Datum i vreme (razmotri timezone za target publiku)
- Ko govori/prezentuje
- Agenda (30-45 min max za online)
- Kako pratiš registracije i prisustvo
- Šta učesnici dobijaju (ekskluzivan pristup, posebna cena, swag)

**Output fajl:** `outputs/09-launch-dogadjaj.md`

---

## Zadatak 6: Optimizuj Angažovanje i Vreme Odgovora

**Okvir: Day-of Engagement Optimization**

Na dan lansiranja, algoritmi nagrađuju rani engagement. Svaki komentar na koji odgovoriš u prvih sat vremena multiplicira reach.

**Pravila angažovanja:**
- Odgovaraj na svaki komentar u prvih 2 sata (postavi timer)
- Postavljaj pitanja u odgovorima ("Koji deo ti je najkorisniji?")
- Lajkuj i repostuj komentare mreže podrške
- Pretvori dobre komentare u mini case studije (screenshoti za Stories)
- Nemoj brisati negativne komentare — odgovaraj javno i konstruktivno

**Engagement baterija (pripremi unapred):**
Napiši 10 odgovora koje možeš reciklirati/prilagoditi:
- Na "Čestitke!": [personalizovano zahvaljivanje + pitanje]
- Na "Kako se razlikuje od X?": [pozicioniranje bez napadanja konkurencije]
- Na "Koliko košta?": [uputiti na pricing stranicu + vrednost]
- Na tehničko pitanje: [odgovor + CTA za demo]
- Na negativan komentar: [empatija + poziv na direktan razgovor]

**Vreme odgovora benchmark:** < 1 sat na dan lansiranja, < 4 sata tokom launch nedelje.

**Output fajl:** `outputs/09-engagement-playbook.md`

---

## Zadatak 7: Fotografiraj i Snimi Sve

**Okvir: Screenshot Everything**

Launch je trenutak u istoriji kompanije. Dokumentuj ga — za buduće marketing materijale, investor deck, tim, i sebe.

**Šta snimiti:**
- Screenshot svake platforme u momentu lansiranja (web, mobile)
- Analitika u realnom vremenu (screenshots po satima)
- Svaki medijski clipping ili menšn
- Komentare i reakcije (posebno emocionalne)
- Milestone momente (prvi korisnik, prva prodaja, prvi 100 signup-ova)
- Internu sliku/video slavlja tima

**Organizacija:**
- Folder: `launch-screenshots/[datum]/[kanal]/`
- Anotacija: datum, platforma, kontekst ("prvi 100 signup-ova — 14:32")

**Dokumentuj cifre na kraju dana:**
```
Launch Dan Scorecard:
- Posete: ___
- Signupi/Konverzije: ___
- Prihod: ___
- Social menšni: ___
- Email open rate: ___
- Top kanal po konverzijama: ___
- Neočekivano iznenađenje: ___
- Šta bih uradio/la drugačije: ___
```

**Output fajl:** `outputs/09-launch-scorecard.md`

---

## Sledeći Koraci

Kada završiš sve 7 zadataka, imaš:
- ✅ Mrežu 50+ saveznika koji su ready da pojačaju launch
- ✅ UTM praćenje za sve kanale
- ✅ Launch email spreman za slanje
- ✅ War room plan za dan lansiranja
- ✅ Launch događaj planiran
- ✅ Engagement playbook za realnom vremenu
- ✅ Sistem za dokumentovanje launch momenta

**Sledeća faza:** `izgradnja-gtm-sistema` (Faza 10) — Retrospektiva, CRM podešavanje i izgradnja sistema ponovljivog rasta.

Pre prelaska na Fazu 10, svakako oddrži launch retrospektivu 48-72 sata posle lansiranja dok su uvidi svezi.
