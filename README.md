# Kancelaria Radców Prawnych Glamowski & Porażyński — Website

Strona internetowa Kancelarii Radców Prawnych Rafał Glamowski, Michał Porażyński z siedzibą w Bydgoszczy.

---

## Technical Requirements (aktualne na luty 2026)

### Technologie podstawowe

| Technologia | Wersja | Opis |
|---|---|---|
| **HTML** | 5.x (Living Standard) | Struktura stron, semantyczne znaczniki |
| **CSS** | 3 (CSS Modules Level 3+) | Stylowanie, responsive design, animacje, CSS Custom Properties (zmienne) |
| **JavaScript** | ES2024+ (ECMAScript 2024) | Interaktywność, DOM manipulation, Intersection Observer, localStorage |

### Zewnętrzne zależności (CDN)

| Biblioteka | Wersja | CDN | Opis |
|---|---|---|---|
| **Font Awesome** | 6.7.2 | cdnjs.cloudflare.com | Ikony (solid, regular, brands) |
| **Google Fonts — Inter** | 4.1 (variable) | fonts.googleapis.com/css2 | Font bezszeryfowy do treści i UI |
| **Google Fonts — Playfair Display** | 2.x (variable) | fonts.googleapis.com/css2 | Font szeryfowy do nagłówków |

### Google Fonts API

Projekt korzysta z **Google Fonts CSS2 API** z pełną obsługą czcionek zmiennych (variable fonts):

```
Inter:ital,wght@0,100..900;1,100..900
Playfair Display:ital,wght@0,400..900;1,400..900
```

Zamiast ładowania pojedynczych gramatur (np. `wght@300;400;500;600;700`), używamy ciągłych zakresów (`wght@0,100..900`), co daje:
- Mniejszy rozmiar pliku (1 plik zamiast wielu)
- Dostęp do wszystkich gramatur bez dodatkowych zapytań
- Płynne przejścia wagi czcionki w animacjach CSS

### SEO & Meta Tags

Każda strona zawiera:
- `<meta name="description">` — unikalne opisy dla każdej strony
- `<meta name="theme-color" content="#1a365d">` — kolor motywu dla przeglądarek mobilnych
- `<meta name="robots" content="index, follow">` — indeksowanie przez wyszukiwarki
- **Open Graph** (`og:type`, `og:title`, `og:description`, `og:locale`) — podglądy w mediach społecznościowych

### Funkcjonalności CSS

| Funkcja | Wsparcie przeglądarek |
|---|---|
| CSS Custom Properties (zmienne) | Wszystkie nowoczesne (Chrome 49+, Firefox 31+, Safari 9.1+) |
| CSS Grid Layout | Wszystkie nowoczesne (Chrome 57+, Firefox 52+, Safari 10.1+) |
| CSS Flexbox | Wszystkie nowoczesne (Chrome 29+, Firefox 22+, Safari 9+) |
| `scroll-behavior: smooth` | Chrome 61+, Firefox 36+, Safari 15.4+ |
| `position: sticky` | Wszystkie nowoczesne (Chrome 56+, Firefox 32+, Safari 13+) |
| Media Queries (responsive) | Wszystkie nowoczesne |
| CSS Transitions & Animations | Wszystkie nowoczesne |

### Funkcjonalności JavaScript

| Funkcja | Standard | Wsparcie |
|---|---|---|
| `addEventListener` | DOM Level 2+ | Wszystkie nowoczesne |
| `classList` | DOM Level 4 | Wszystkie nowoczesne |
| `IntersectionObserver` (scroll animations) | Web API | Chrome 58+, Firefox 55+, Safari 12.1+ |
| `localStorage` | Web Storage API | Wszystkie nowoczesne |
| `requestAnimationFrame` | HTML5 | Wszystkie nowoczesne |
| `querySelectorAll` | Selectors API | Wszystkie nowoczesne |
| Template literals | ES2015+ | Wszystkie nowoczesne |
| Arrow functions | ES2015+ | Wszystkie nowoczesne |

---

## Struktura projektu

```
PRAWNIK/
├── index.html                 # Strona główna
├── obsluga-firm.html          # Obsługa prawna firm
├── kontakt.html               # Kontakt
├── prawo-karne.html           # Prawo karne
├── prawo-cywilne.html         # Prawo cywilne
├── prawo-rodzinne.html        # Prawo rodzinne
├── prawo-pracy.html           # Prawo pracy
├── prawo-handlowe.html        # Prawo handlowe
├── prawo-administracyjne.html # Prawo administracyjne
├── css/
│   └── style.css              # Główny arkusz stylów
├── js/
│   └── main.js                # Główny skrypt JavaScript
├── img/                       # Obrazy (do uzupełnienia)
└── README.md                  # Dokumentacja projektu
```

## Responsywność

Strona obsługuje 4 breakpointy:

| Breakpoint | Rozdzielczość | Urządzenie |
|---|---|---|
| Desktop | > 1024px | Komputery, laptopy |
| Tablet | 769px – 1024px | Tablety, małe laptopy |
| Mobile | 481px – 768px | Telefony w orientacji poziomej |
| Small Mobile | ≤ 480px | Telefony w orientacji pionowej |

## Minimalne wymagania przeglądarek

| Przeglądarka | Minimalna wersja |
|---|---|
| Google Chrome | 80+ |
| Mozilla Firefox | 78+ |
| Apple Safari | 14+ |
| Microsoft Edge | 80+ (Chromium) |
| Samsung Internet | 14+ |

## Uruchomienie lokalne

```bash
# Python 3
python3 -m http.server 8080

# Node.js (npx)
npx serve -p 8080

# PHP
php -S localhost:8080
```

Strona będzie dostępna pod adresem: `http://localhost:8080`

## Dane kontaktowe (strona)

- **Nazwa:** Kancelaria Radców Prawnych Rafał Glamowski, Michał Porażyński
- **Adres:** ul. Królowej Jadwigi 18, 85-231 Bydgoszcz
- **Telefon:** +48 604 521 248
- **E-mail:** kancelaria@glamowski-porazynski.pl
