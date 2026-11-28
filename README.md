# Asphalt Horizon

Arkadowa wyścigówka 3D w przeglądarce, w klimacie letniego festiwalu motoryzacyjnego w otwartym świecie.

![logo](logo.webp)

## Co jest w grze
- **Festiwal na wybrzeżu** jako tło menu: morze o złotej godzinie, plaża z palmami, góry, diabelski młyn, namioty, scena i Twoje auto na nadmorskiej drodze.
- **10 wydarzeń w miastach**: San Francisco, Rio de Janeiro, Barcelona, Nowy Jork, Warszawa, Mediolan, Rzym, Moskwa, Egipt (Kair i Giza), Paryż. Każde ma swoje zabytki (np. Głowa Cukru i Chrystus, Sagrada Família, Duomo, Kreml i Sobór Wasyla, piramidy). Z każdym miastem rośnie liczba okrążeń (2–5), tempo rywali i ruch. Podium (miejsca 1–3) odblokowuje następne.
- **Mapa regionu** z wydarzeniami, garaż pod gołym niebem z obracaniem auta, sklep boostów.
- **Auta**: sześć modeli 3D w hierarchii od najsłabszego i najtańszego: IKCO Samand X7 (start), Mustang ’65 Cabrio, BMW M4 CSL, McLaren 720S Spider, LaFerrari, Mercedes-AMG ONE. Ulepszenia i lakier w garażu. Ruch uliczny to Samandy w lokalnych kolorach.
- **Zadania i poziomy**: zawsze trzy zadania (ponad 30 rodzajów: monety, drift, mijanki, skoki, prowadzenie, prędkość, boosty, podium w danym mieście…). Postęp jest widoczny w małym, zwijanym panelu w prawym górnym rogu w trakcie jazdy. Zadania rozliczają się po wyścigu, więc jeden wyścig zalicza najwyżej trzy. Trzy wykonane zadania podnoszą poziom kierowcy i dają premię punktową.
- **Nitro**: diamenty na trasie napełniają nitro do pełna; pasek ładuje się też sam, w driftach, w powietrzu i przy mijankach.
- **Boosty**: zamrożenie rywali, lot przez 2 s, nitro max. Sterowanie WASD lub strzałki, obsługa dotyku.
- **Online (opcjonalnie)**: logowanie Google lub e-mail i hasło oraz party ze znajomymi na 6-znakowy kod (Supabase). Bez konfiguracji gra działa jako gość.

## Uruchomienie
Gra to statyczne pliki, bez budowania. Wystarczy dowolny serwer HTTP, na przykład:

```bash
python3 -m http.server 8080
# potem otwórz http://localhost:8080
```

Hosting: GitHub Pages, Vercel, Netlify albo dowolny serwer statyczny. Plik `index.html` musi leżeć w głównym katalogu.

## Konta i gra online
Instrukcja jest w [ONLINE.md](ONLINE.md): jak założyć projekt Supabase, uruchomić migrację `supabase/migrations/` (RLS, walidacja po stronie serwera, limity) i wpisać adres oraz klucz publiczny do `config.js`.

## Struktura
| Plik | Rola |
| --- | --- |
| `index.html` | ekrany, style, HUD |
| `game.js` | menu, garaż, wyścig, HUD, dźwięk, logowanie, party |
| `festival.js` | świat festiwalu w tle menu |
| `art.js` | ilustracje wydarzeń i mapa regionu (SVG) |
| `world.js` | miasta: drogi, budynki, zabytki |
| `cars.js` | auta proceduralne i wczytywanie modeli glTF |
| `data.js` | auta, miasta, ulepszenia, zapis postępu |
| `quests.js` | zadania i poziomy kierowcy |
| `net.js`, `config.js` | Supabase: konta, postęp, party |
| `cars/*.json` | modele 3D (glTF z osadzonymi danymi) |

## Licencje modeli
Modele aut udostępniono na licencji CC BY 4.0, szczegóły w [cars/CREDITS.md](cars/CREDITS.md). Nazwy i marki aut należą do ich właścicieli. To niekomercyjny projekt fanowski.
