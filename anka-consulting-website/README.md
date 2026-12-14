# ANKA Consulting — website (ΕΛ / EN)

Στατικό website, έτοιμο για Cloudflare Pages. Δεν χρειάζεται build.

```
site/
├── index.html          ← Ελληνικά (/)
├── en/index.html       ← English (/en/)
├── 404.html
├── _headers            ← security & cache headers για Cloudflare
├── robots.txt
└── assets/
    ├── logo-white.png, favicon.png, apple-touch-icon.png, icon-512.png, og-image.jpg
    └── img/            ← εικόνες κλάδων (.webp + .jpg)
```

## Deploy στο Cloudflare Pages

**Α. Από το dashboard (χωρίς εργαλεία)**
1. Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → **Upload assets**.
2. Δώστε όνομα project (π.χ. `anka-consulting`).
3. Σύρετε τον φάκελο **`site`** (όχι ολόκληρο το zip) και πατήστε **Deploy**.
4. Στο **Custom domains** προσθέστε το domain σας.

**Β. Με Wrangler (από terminal)**
```
npx wrangler pages deploy site --project-name anka-consulting
```

**Γ. Από GitHub:** ανεβάστε το repo και στο Pages ορίστε *Build command*: κενό, *Build output directory*: `site`.

## Τι πρέπει να συμπληρώσετε πριν το live

Αναζητήστε στα `site/index.html` και `site/en/index.html`:

| Placeholder | Τι βάζετε |
|---|---|
| `[EMAIL]` (2 φορές ανά σελίδα: κείμενο και `mailto:`) | το email της εταιρείας |
| `[ΤΗΛΕΦΩΝΟ]` / `[PHONE]` | τηλέφωνο |
| `[ΔΙΕΥΘΥΝΣΗ]` / `[ADDRESS]` | διεύθυνση |
| `[ΗΜΕΡΟΜΗΝΙΑ]` / `[DATE]` | ημερομηνίες άρθρων Insights (ή αφαιρέστε τις κάρτες μέχρι να υπάρχουν άρθρα) |
| `https://formspree.io/f/YOUR_FORM_ID` | endpoint της φόρμας επικοινωνίας (βλ. παρακάτω) |

**Φόρμα επικοινωνίας:** ένα στατικό site δεν μπορεί να στείλει email μόνο του. Η φόρμα στέλνει POST σε υπηρεσία φορμών· δημιουργήστε δωρεάν φόρμα σε Formspree (ή αντίστοιχη υπηρεσία) και βάλτε το δικό σας URL στο `action` της φόρμας, και στις δύο σελίδες.

## Εικόνες

Οι εικόνες στο `assets/img/` είναι αφηρημένες εικονογραφήσεις στα χρώματα του brand. Για να τις αλλάξετε με φωτογραφίες, κρατήστε το ίδιο όνομα αρχείου (π.χ. `healthcare.webp` **και** `healthcare.jpg`), περίπου 1200×900 px· για το `healthcare-tall` 900×1200 px.

## Προαιρετικά, μετά τη σύνδεση domain

- Στα `<link rel="alternate" hreflang=…>` και `og:image` βάλτε πλήρη URLs (π.χ. `https://www.your-domain.gr/en/`) — βοηθά τη Google και τα social previews.
- Προσθέστε `sitemap.xml` με τις δύο σελίδες.
- Οι γραμματοσειρές φορτώνουν από Google Fonts· αν θέλετε μηδενικά third-party requests (GDPR), κατεβάστε τες τοπικά.

## Προσβασιμότητα (WCAG 2.1 AA)

Έλεγχος με axe-core (κανόνες WCAG 2.0/2.1 A & AA): 0 παραβιάσεις και στις δύο σελίδες. Skip link, landmarks, ορατό focus, ετικέτες φόρμας, αντίθεση ≥ 4.5:1, στόχοι ≥ 44px, και όλα τα animations σβήνουν όταν ο χρήστης έχει ενεργοποιήσει «μείωση κίνησης». Ο αυτόματος έλεγχος δεν καλύπτει τα πάντα — ένας έλεγχος με screen reader πριν το live συνιστάται.
