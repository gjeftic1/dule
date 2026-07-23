# Objavljivanje na GitHub + deploy (Vercel)

Kratko uputstvo kako da ovaj projekat postaviš na GitHub i objaviš.

## 1. Napravi Next.js projekat
```bash
npx create-next-app@latest autoskola-dule --typescript --tailwind --app --eslint
cd autoskola-dule
npm i lucide-react framer-motion
```

## 2. Prenesi dizajn
- Otvori `Auto škola Dule.dc.html` kao referencu (vidi README.md).
- Napravi `src/data/siteData.ts` sa svim promenljivim podacima (telefon, e-mail, lokacije, kategorije, cene, vozila, tim, recenzije, akcija, `formEndpoint`).
- Napravi stranice po rutama iz README-a i zajedničke komponente (Navbar, Footer, MobileBottomBar, BackToTop).
- Slike u `/public/` (`logo-dule.png`, `hero-instruktor.jpg`).

## 3. .gitignore (već postoji u create-next-app)
Proveri da sadrži:
```
node_modules
.next
.env*.local
```

## 4. Postavi na GitHub
```bash
git init
git add .
git commit -m "Auto škola Dule — inicijalni sajt"
git branch -M main
git remote add origin https://github.com/<korisnik>/autoskola-dule.git
git push -u origin main
```
(Prvo napravi prazan repozitorijum na github.com — bez README/gitignore da ne bude konflikta.)

## 5. Deploy (preporučeno: Vercel)
1. Idi na vercel.com → „Add New… → Project".
2. Poveži GitHub nalog i izaberi repo `autoskola-dule`.
3. Vercel automatski prepoznaje Next.js — samo „Deploy".
4. Dodaj domen (npr. `autoskoladule.rs`) u Project → Settings → Domains i podesi DNS kod registra domena.

## 6. Environment varijable (kada se poveže formular)
U Vercel → Settings → Environment Variables dodaj npr.:
```
RESEND_API_KEY=...        # ili
FORMSPREE_FORM_ID=...
```
i u kodu koristi `siteData.formEndpoint` / API rutu `app/api/upis/route.ts`.

## 7. Pre objave — čeklista
- [ ] Zameniti sve DOPUNITI/POTVRDITI stvarnim podacima (vidi README).
- [ ] Ubaciti prave fotografije (vozni park, tim, partneri).
- [ ] Povezati slanje formulara i testirati.
- [ ] Uneti prave URL-ove društvenih mreža.
- [ ] Dodati sitemap.xml, robots.txt, strukturirane podatke za obe lokacije.
- [ ] Provera na mobilnom (320px), bez grešaka u konzoli.
