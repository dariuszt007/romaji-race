# ローマ字レース / Wyścig romaji

Wyścig pisania romaji dla maksymalnie 40 uczniów jednocześnie.
Strona działa na GitHub Pages, a pozycje uczniów synchronizuje
Firebase Realtime Database.

- Nauczyciel tworzy wyścig i dostaje 6-znakowy kod.
- Uczeń wpisuje kod i własny nickname (maks. 12 znaków);
  miejsce z puli nauczyciela przydziela się automatycznie.
- Wszyscy dostają te same pytania, startują po odliczaniu,
  a samochody przesuwają się na torach na żywo.
- Na końcu jest podium, tabela wyników i pobieranie CSV.
- Poziomy: 1 łatwy (52 słowa), 2 średni (52 słowa),
  3 trudny (30 zdań). Liczba pytań: 5 / 10 / 15 / 20.
- Nauczyciel może też utworzyć własne zestawy pytań
  (kana + romaji, maks. 20 pytań w zestawie, wiele zestawów,
  zapis w przeglądarce).
  W edytorze pytań można też pobrać przykładowy plik CSV
  (dwie kolumny: かな | ローマ字, z przykładowymi pytaniami;
  gdy zestaw ma już pytania, plik zawiera te pytania) i wczytać
  pytania z pliku CSV — wiersz nagłówka jest pomijany,
  wczytuje się maksymalnie 20 pytań jako nowy zestaw.
  Pytania nauczyciela trafiają do pokoju wyścigu, więc uczniowie
  dostają dokładnie ten zestaw.
- Język strony wybiera się automatycznie z ustawień przeglądarki:
  polska przeglądarka → interfejs polski, japońska → japoński,
  inna → japoński. Przycisk w rogu zmienia język tylko na tę wizytę.
- Nauczyciel wybiera liczbę uczestników wyścigu: **2–40**
  (domyślnie 40). Wybór zapisuje się w przeglądarce nauczyciela
  i wraca przy kolejnej wizycie — tak samo liczba pytań
  i kolejność (po kolei/losowo). Uczniowie zajmują miejsca z tej puli,
  a w poczekalni widać puste tory tych, którzy jeszcze nie dołączyli.
  Liczbę można zmienić w pokoju przed startem, ale nie poniżej
  liczby dołączonych uczestników.
- Kolejność pytań do wyboru przez nauczyciela: **po kolei**
  (w kolejności ustawionej w edytorze) albo **losowo**
  (ta sama losowa kolejność dla wszystkich uczniów w wyścigu;
  przy kolejnym wyścigu losowanie jest nowe).
- Przyjmowane są różne poprawne zapisy romaji, np.
  し = `shi`/`si`, ち = `chi`/`ti`, つ = `tsu`/`tu`,
  ふ = `fu`/`hu`, じ = `ji`/`zi`, しゃ = `sha`/`sya`,
  `gakkou`/`gakkoo`, `sensei`/`sensee`, `kanji`/`kannji`,
  `shinbun`/`shimbun`, `puuru`/`pu-ru`.

## Konfiguracja Firebase (jednorazowo, ok. 10 minut)

1. Wejdź na https://console.firebase.google.com i zaloguj się
   kontem Google.
2. **Add project** → nazwa np. `romaji-race` → Google Analytics
   możesz wyłączyć → **Create project**.
3. Po lewej: **Build → Realtime Database → Create database**.
   - Lokalizacja: `asia-southeast1` (Singapur, najbliżej Japonii).
   - Start in **locked mode** → **Enable**.
4. Zakładka **Rules** w Realtime Database: usuń całą zawartość,
   wklej zawartość pliku `database.rules.json` i kliknij **Publish**.
5. Po lewej: **Build → Authentication → Get started →
   Sign-in method → Anonymous → Enable → Save**.
   (Uczniowie nie zakładają kont — logowanie anonimowe służy tylko
   temu, żeby każdy mógł zmieniać wyłącznie własny tor.)
   Nauczyciele logują się kontem Microsoft szkoły (przycisk
   „Zaloguj kontem Microsoft" w panelu nauczyciela) — wtedy ich
   zestawy pytań zapisują się w Firebase na ich koncie
   (`teachers/{uid}/questionSets`) i są dostępne z każdego komputera.
   Bez logowania zestawy zostają tylko w przeglądarce.
   Żeby logowanie Microsoft działało, trzeba dodatkowo:
   - w **Authentication → Sign-in method** włączyć dostawcę
     **Microsoft** — wymaga rejestracji aplikacji w Microsoft Entra ID
     (portal Azure): Application (client) ID i client secret,
     a jako Redirect URI podać
     `https://NAZWA-PROJEKTU.firebaseapp.com/__/auth/handler`;
   - w **Authentication → Settings → Authorized domains** dodać
     `dariuszt007.github.io`.
   Aplikacja nie wysyła żadnego kodu potwierdzającego — nauczyciel
   loguje się na stronie Microsoft hasłem szkolnego konta.
   Każdy zestaw pytań jest prywatny (🔒, widzi go tylko autor)
   albo wspólny (🌐) — przełącznik w edytorze pytań
   („Udostępnij we wspólnej bibliotece" / „Przenieś do mojej
   biblioteki") przenosi zestaw między bibliotekami bez
   przepisywania pytań. Wspólne zestawy zapisują się w Firebase
   (`sharedSets`) i po zalogowaniu widzą je wszyscy nauczyciele;
   używać ich może każdy nauczyciel, edytować tylko autor.
   (Jeśli szkoła wymusza weryfikację dwuetapową MFA, Microsoft może
   o nią poprosić — to ustawienie szkoły, nie aplikacji.)
6. Koło zębate (Project settings) → **Your apps** → ikona `</>` (Web)
   → nazwa np. `romaji-race` → **Register app**.
   Firebase pokaże obiekt `firebaseConfig`.
7. W pliku `index.html`, na górze skryptu, wklej ten obiekt
   w miejsce pustego `firebaseConfig`. Ważne: pole `databaseURL`
   nie może być puste — jeśli go brakuje, utwórz najpierw bazę
   z kroku 3 i odśwież stronę ustawień aplikacji.

`firebaseConfig` nie jest hasłem — to publiczne dane identyfikujące
projekt i normalnie znajdują się w kodzie strony. Dostęp do bazy
pilnują reguły z kroku 4. Nigdy nie wklejaj do strony klucza
service account ani hasła do konta Google.

Alternatywnie: prześlij `firebaseConfig` do Zorro, a wstawi go
do pliku i przetestuje połączenie.

## Publikacja na GitHub Pages

1. Utwórz nowe repozytorium, np. `romaji-race` (publiczne).
2. Wgraj do niego `index.html` (opcjonalnie też `README.md`
   i `database.rules.json` — nie są potrzebne do działania strony).
3. **Settings → Pages → Build and deployment**:
   Source: `Deploy from a branch`, Branch: `main`, folder `/ (root)`
   → **Save**.
4. Po chwili strona będzie pod adresem
   `https://dariuszt007.github.io/romaji-race/`.

## Użycie na lekcji

1. Nauczyciel otwiera stronę → **先生 / Nauczyciel** →
   wybiera gotowy poziom albo własne pytania
   (przycisk **✏️ もんだいを つくる** otwiera edytor zestawów),
   kolejność **po kolei / losowo** i liczbę pytań →
   **レースを つくる**.
   Pokazuje się kod wyścigu, np. `K7PX2A`.
   Przycisk „リンクを コピー" kopiuje link z kodem dla uczniów.
2. Uczeń otwiera stronę (lub link) → **児童 / Uczeń** →
   wpisuje kod i własny nickname → **はいる**.
   Miejsce z puli przydziela się automatycznie; nauczyciel widzi
   nickname przy każdym torze i puste miejsca tych, którzy jeszcze
   nie dołączyli (licznik np. 7 / 20). Ten sam nickname na drugim
   urządzeniu zostanie odrzucony; nauczyciel może usunąć uczestnika
   przyciskiem „参加者を けす", podając jego nickname.
3. Gdy wszyscy są w poczekalni, nauczyciel naciska
   **レース スタート！** — odliczanie 4 sekundy i wyścig rusza
   dla wszystkich jednocześnie, z tymi samymi pytaniami.
4. Po wyścigu: podium i wyniki. Nauczyciel może pobrać **CSV**,
   zmienić poziom, liczbę pytań, zestaw własnych pytań
   i kolejność (po kolei/losowo), a potem nacisnąć **もういちど**
   (nowy wyścig w tym samym pokoju, uczniowie nie muszą
   dołączać od nowa) albo **おわる**, żeby zakończyć wcześniej.
5. Jeśli nauczyciel odświeży stronę, wróci do swojego pokoju
   automatycznie (ten sam komputer i przeglądarka).

W bazie zapisywane są tylko nickname, postęp, błędy i czasy —
żadnych nazwisk ani danych osobowych uczniów.

## Limity darmowego planu Firebase

Plan Spark pozwala na 100 jednoczesnych połączeń, więc klasa
40 uczniów + nauczyciel mieści się z zapasem. Dane wyścigu są
bardzo małe, więc limity transferu też nie będą problemem.

## Problemy

- **„Firebase nie jest skonfigurowany"** — pusty `firebaseConfig`
  albo puste `databaseURL` w `index.html`.
- **Błąd logowania anonimowego** — nie włączono Anonymous
  w Authentication (krok 5).
- **PERMISSION_DENIED** — reguły z `database.rules.json`
  nie zostały opublikowane (krok 4).
- **„Ten nickname jest już zajęty"** — uczeń dołączył wcześniej
  z innego urządzenia; nauczyciel usuwa uczestnika przyciskiem
  „参加者を けす", podając jego nickname.
