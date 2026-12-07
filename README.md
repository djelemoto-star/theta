# djermanovic.rs – Theta Valuations

Statički sajt spreman za Vercel. Nema build koraka.

## Objava (jednom)
1. Napravi novi GitHub repo (npr. `djermanovic-sajt`) i ubaci sve fajlove iz ovog foldera.
2. vercel.com → Add New → Project → izaberi repo.
3. Framework Preset: **Other**. Build Command: prazno. Output Directory: prazno (root). Deploy.
4. Proveri sajt na adresi `*.vercel.app` (telefon + desktop).

## Domen djermanovic.rs
1. Vercel → projekat → Settings → Domains → dodaj `djermanovic.rs` i `www.djermanovic.rs`.
2. Kod registra domena podesi DNS kako Vercel pokaže (A zapis `76.76.21.21` za koren, CNAME `cname.vercel-dns.com` za www).
3. Pre prebacivanja DNS-a sačuvaj stari WordPress (backup) i proveri da mejl `ivan@djermanovic.rs` ne zavisi od istog hostinga (MX zapisi ostaju kakvi jesu).

## Posle objave
- Google Search Console: dodaj domen i pošalji `https://djermanovic.rs/sitemap.xml`.
- Google Business Profile za Valjevo i Beograd, sa istim adresama i telefonom kao na sajtu.
- PageSpeed Insights (mobilni) na pravom domenu.

## Izmene
Menjaš `index.html`, commit na GitHub, Vercel sam objavi novu verziju. Za veće izmene napravi granu – Vercel daje preview link.

## Napomene
- `vercel.json` ima sigurnosne headere i CSP. Ako dodaš skriptu, sliku ili video sa drugog sajta, dodaj njegov domen u CSP, inače će ga browser blokirati. Ako izmeniš inline `<script>`, ažuriraj njegov sha256 hash u CSP-u.
- Stare adrese `/about` i `/saradnici` preusmerene su na početnu.
- Video i fotografije učitavaju se sa Pexels-a. Za veću sigurnost preuzmi ih u `/media` i promeni putanje.
