# HIMERA — motyw Shopify + podgląd na Vercel

To repozytorium to gotowy motyw Shopify (Online Store 2.0). Ten sam kod buduje też statyczny podgląd na Vercel z przykładowymi produktami, żeby klient mógł zobaczyć stronę przed wgraniem do sklepu.

```
layout/      theme.liquid, password.liquid
sections/    intro HIMERA, wejście do sklepu, „Stań się częścią HIMERY” (auto + 3 CTA), ostatni odcinek, FAQ, showroom produktów, produkt, koszyk…
snippets/    karta produktu, cena, ikona
templates/   *.json (strona główna, kolekcja, produkt, koszyk, 404, strona, szukaj, blog, hasło)
assets/      theme.css, theme.js, zdjęcia (auto, koła, portret, logo)
config/      ustawienia motywu (logo, kolory, linki IG/YT, smaczki)
locales/     teksty PL
preview/     przykładowe dane i zdjęcia produktów TYLKO do podglądu (nie trafiają do Shopify)
scripts/     budowanie podglądu i paczki ZIP
```

## Podgląd na Vercel

Jedyny adres podglądu: **https://himera-store.vercel.app**. Projekt Vercel jest połączony z tym repo, gałąź `main`: każdy push na `main` sam się wdraża. Inne projekty Vercel podpięte pod to repo (np. `himera-store-obo8`) należy usunąć.

Ustawień nie trzeba zmieniać: `vercel.json` sam uruchamia `npm run build` i publikuje folder `dist`. Pliki CSS i JS mają w adresie wersję (`?v=…`), więc po każdym wdrożeniu przeglądarka pobiera aktualny wygląd.

Repo ma jedną gałąź: `main`.

Lokalnie: `npm install`, potem `npm run dev` (http://localhost:4321).

## Wgranie do Shopify

Opcja A, bez narzędzi: `npm run theme:zip`, potem w Shopify **Sklep online → Motywy → Dodaj motyw → Prześlij plik ZIP** i wybierz `himera-theme.zip`.

Opcja B, z GitHuba: **Sklep online → Motywy → Dodaj motyw → Połącz z GitHub** → repo `kub8vs/himera-store`, gałąź `main`. Plik `.shopifyignore` pomija podgląd i skrypty.

Motyw najpierw wgrywamy jako nieopublikowany i sprawdzamy w „Podglądzie”. Publikacja dopiero po akceptacji klienta.

### Zdjęcia z sesji w motywie

Zdjęcia z sesji (wycięte produkty do showroomu, 3 zdjęcia pod produktem, galeria) są w motywie jako `assets/hm-*.webp`, więc sklep wygląda dobrze od razu, bez wgrywania zdjęć do produktów. Snippet `hm-media` dobiera zestaw po nazwie produktu (koszulka, kominiarka, flaga, naklejka napis / logo czarna / logo biała). Wyłącza się to w **Ustawienia motywu → Marka → Zdjęcia z sesji z motywu**; wtedy motyw bierze zdjęcia z produktów w Shopify.

Szablony wskazują prawdziwe produkty sklepu himeradrop.com: `wkrotce-dostepne` (kominiarka), `naklejka-na-samochod-logo-himery-1` (czarna), `naklejka-na-samochod-logo-himery` (biała), `naklejka` (napis), `flaga-himery`, `koszulka-himery` (pojawi się, gdy koszulka zostanie dodana).

### Po wgraniu (raz)

1. **Ustawienia → Dane niestandardowe → Produkty**, dodaj pola:
   - `custom.showcase_image` (Plik, obraz): zdjęcie produktu na przezroczystym tle do showroomu z pierścieniem. Bez niego używane jest zdjęcie główne.
   - `custom.code` (Tekst jednowierszowy): kod produktu, np. `HMR-01`.
   - `custom.short_title` (Tekst jednowierszowy): krótka nazwa do dużego napisu w showroomie, np. `Kominiarka`.
   - `custom.material` i `custom.size` (Tekst jednowierszowy): „Materiał” i „Rozmiar” w szczegółach produktu.
   Kominiarka i naklejka z logo mają opcję **Kolor** z wariantami **Czarna** i **Biała**, a każdy wariant własne zdjęcie (najlepiej na przezroczystym tle). Koszulka i flaga są **tylko czarne** (jeden wariant „Czarna”, bez białego). Pierwszy wariant (Czarna) jest wybrany na start.
   Zdjęcia z sesji (pionowe) dodaj do produktu w kolejności z folderu: pierwsze trzy pokazują się w trzech wierszach pod wybranym produktem i wypełniają cały kafel.
   Galeria: pod trzema wierszami każdego produktu (przed „Dołącz do Himery”) są dwa przesuwające się paski ze wszystkimi pionowymi zdjęciami produktu (górny w prawo, dolny w lewo). Tytuł galerii zmienia się w sekcji showroomu.
   Zdjęcia w kolorach: jeśli nazwa pliku albo tekst alternatywny zdjęcia zawiera „czarna” albo „biala/biała”, wiersze pokazują zdjęcia wybranego koloru (np. `kominiarka-czarna-1.jpg`, `kominiarka-biala-1.jpg`). Po kliknięciu „Biała” pod produktem są zdjęcia białej kominiarki, po „Czarna” czarnej.
2. **Sklep online → Strony**: dodaj stronę „O Himerze” (szablon `page.o-himerze`, adres `o-himerze`) i „FAQ” (szablon `page.faq`, adres `faq`). Odpowiedzi w FAQ (dostawa, zwroty) potwierdza Bruno i edytuje w „Dostosuj”.
3. **Nawigacja**: menu `main-menu` (Strona główna, Produkty), menu `main-menu-right` (O Himerze, FAQ) i `footer`. Logo w nagłówku jest pośrodku, lewe menu po lewej, prawe po prawej.
4. **Ustawienia → Konta klientów**: włącz konta, żeby w prawym górnym rogu działało logowanie (ikonka obok koszyka).
5. **Dostosuj motyw → Ustawienia motywu**: linki Instagram i YouTube, logo (opcjonalnie), kolory.
6. **Produkty → Kolekcje**: kolekcja „Latające na wejściu” (uchwyt `latajace`, sortowanie ręczne): flaga, naklejka z logo, naklejka z napisem, koszulka. To produkty latające wokół Himery na wejściu; koszulka jest po prawej. Bez tej kolekcji lecą wszystkie produkty.
7. **Rabaty**: kody rabatowe robi się w panelu Shopify (**Rabaty → Utwórz rabat**). Motyw ma w koszyku pole „Masz kod rabatowy?”, kod przechodzi do kasy Shopify i tam się nalicza; w kasie też jest pole na kod.
8. Strona główna, sekcja „Wejście do sklepu”: wybierz trzy produkty nad przyciskiem (kominiarka, koszulka na środku, naklejka). Strona „Produkty” (kolekcja): w sekcji showroomu wybierz koszulkę (pierwsza), kominiarkę, naklejkę i flagę oraz duże napisy (np. „Naklejki na auto”). Sekcja „Ostatni odcinek” (film https://www.youtube.com/watch?v=BZEsjGBhaOE) jest w motywie, ale nie ma jej teraz na głównej. Teksty trzech kart CTA zmienia się w sekcji „Stań się częścią HIMERY”.

## Strona główna

1. Intro: wielki napis HIMERA na cały ekran, zdjęcie Himery w kominiarce, latające produkty i dym. „Przewiń” prowadzi do produktów.
2. Produkty: „Stań się częścią Himery. Wybierz swój produkt”, mały podgląd showroomu (pierścień światła i trzy unoszące się produkty) z przyciskiem z efektem rozmytej szyby, jak menu na górze. Prowadzi na stronę Produkty.
3. Znak rozpoznawczy: duże logo z czerwoną poświatą i gdzie je widać (auto, flaga, kominiarka).
4. Jesteś w Himerze: wjeżdżające BMW i trzy karty (O Himerze, Produkty, Instagram).
5. Dołącz do Himery: zapis na listę, stopka.

Sekcje „Przewijany napis”, „Ostatni odcinek” i „Top produkty” zostały w motywie i można je dodać z powrotem w „Dostosuj”.

## Strona O Himerze

Pierwszy ekran: tytuł i tekst strony (z **Sklep online → Strony → O Himerze**) po lewej, wjeżdżające BMW po prawej, przewijany napis „Jesteśmy ruchem · a ty jego częścią” na dole ekranu. Niżej trzy punkty i „Dołącz do Himery”.

## Strona Produkty (showroom)

Odwzorowanie filmu referencyjnego (0–10 s): ciemnoczerwony pokój z narożnikami, u góry chromowany pierścień z czerwonymi LED-ami i snopem światła, szklane panele z produktami w łuku, duży chromowany napis, który przy zmianie produktu zapada się w podest, a nowy z niego wyjeżdża. Licznik `HMR-01 01 / 03`, strzałki, przeciąganie i swipe, mała szklana podpowiedź z pulsującą kropką „Kliknij produkt”. Kliknięcie produktu (albo podpowiedzi) go wybiera: panel jedzie w lewo pod światło, z prawej wchodzą szczegóły (cena, opis, kolor, materiał, rozmiar, „Dodaj do koszyka”, „Kup teraz”). Gdy produkt jest wybrany, scroll przesuwa tylko jego opis (reszta strony jest wtedy ukryta, więc nie da się nim wyjść ani przejść do innego produktu); produkt zmieniają tylko strzałki, a przycisk „Zobacz więcej produktów”, zawsze widoczny, wraca do showroomu. Po wybraniu reszta produktów jest ukryta, a strzałki podmieniają produkt płynnym wejściem. Wybór „Biała” zmienia światło pierścienia na białe, „Czarna” na czerwone; tło zostaje ciemne. W szczegółach są trzy najważniejsze rzeczy o produkcie (ustawienie „Trzy najważniejsze rzeczy” w bloku produktu, oddzielone `|`). Niżej, po przewinięciu, są trzy sekcje hasło + tekst + zdjęcie, na zmianę po lewej i prawej (ustawienia „1–3. Hasło / Tekst / Zdjęcie” w bloku produktu; bez zdjęcia brane są zdjęcia produktu), a na końcu „Dołącz do Himery”. Każda strona produktu (`/products/...`, np. z linku w koszyku albo z Instagrama) otwiera showroom od razu z tym produktem wybranym, adres ma wtedy postać `/collections/all?p=uchwyt-produktu` i można go udostępniać. Zwykła strona produktu jest pod `?classic=1` i pokazuje się sama, jeśli produktu nie ma w showroomie. Produkty w showroomie i na głównej to same zdjęcia bez paneli, więc zdjęcia do showroomu muszą mieć przezroczyste tło.

## Konto i koszyk

- **Koszyk** (`/cart`) jest częścią motywu i od razu działa w Shopify: produkty z kolorem, suma, „Przejdź do kasy”.
- **Kasa** (płatność, dostawa) to zawsze strona Shopify. Wygląd ustawia się w **Ustawienia → Kasa → Dostosuj** (logo, kolory, czcionka).
- **Konto klienta** ma dwa tryby (**Ustawienia → Konta klientów**):
  - *Nowe konta klientów*: logowanie kodem z e-maila na stronie Shopify, bez haseł. Motyw tylko linkuje ikonką w nagłówku; wygląd tej strony ustawia się tak jak kasę.
  - *Klasyczne konta*: używają stron z motywu, które są już gotowe w stylu Himery: `customers/login` (logowanie + przypomnienie hasła), `customers/register` (zakładanie konta, zgoda na info o dropie), `customers/account` (zamówienia i adres). Podgląd: `/account/login`, `/account/register`, `/account`.

## Telefony

Intro zawsze zajmuje dokładnie wysokość i szerokość ekranu: napis HIMERA i zdjęcie układają się pod wysokość telefonu (od iPhone SE po Pro Max), w poziomie układ jak na komputerze. Showroom produktów wypełnia cały ekran. Zdjęcia produktów w kartach są dopasowane w całości, bez przycinania.

## Smaczki (ukryte detale)

- Wejście: napis HIMERA zaczyna jako zgaszone neonowe rurki, litery zapalają się po kolei, a na koniec całość raz glitchuje.
- Co kilka sekund napis HIMERA na ułamek sekundy „glitchuje” na czerwony i biały kanał.
- Zostaw myszkę w spokoju na 6 s, a neon HIMERA raz zamruga.
- Zegar w rogu intro; po 22:00 dopisuje „NOC” i czerwona poświata robi się mocniejsza.
- W odtwarzaczu odcinka biegnie licznik REC jak w kamerze.
- Karty CTA przechylają się za kursorem.
- Ściana za autem ma ledwo widoczny napis „JESTEŚMY RUCHEM A TY JEGO CZĘŚCIĄ”.
- Tylne światło auta co ~25 s mruga alfabetem Morse'a „HMR”.
- Oczy w logo w nagłówku co ~40 s łapią czerwony błysk; po najechaniu kursorem świecą.
- Wpisanie na klawiaturze „himera” wywołuje czerwony błysk „RUCH” na cały ekran.
- Po przełączeniu karty tytuł zmienia się na „Wróć do ruchu.”.
- Gdy patrzysz na logo w sekcji z zapisem na listę przez 3 s, budzi się i świeci na czerwono.
- W konsoli przeglądarki: logo HMR i zaproszenie dla ciekawskich.
- W stopce podpis „.... -- .-.” to „HMR” Morse'em.
- Kod produktu odbija się w świetle na podłodze showroomu.
- Zaznaczony tekst świeci na czerwono, po pierścieniu nad produktem krąży punkt skanera.

Wszystko można wyłączyć w Ustawieniach motywu → Smaczki.

Motyw: The Domain.
