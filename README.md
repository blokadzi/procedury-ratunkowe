# PCM — powtórka z procedur ratunkowych

Aplikacja do powtórki przed kolokwium z procedur ratunkowych (zajęcia 14 i 15 listopada oraz 5 grudnia 2026), w 19 działach:
SAMPLE, AVPU i GCS (z kalkulatorem), ABCDE, badanie neurologiczne (z kalkulatorem GCS-P, udarem, drgawkami i urazem głowy), badanie fizykalne klatki piersiowej i brzucha, EKG (krzywa z zaznaczanymi załamkami, depolaryzacja i repolaryzacja krok po kroku, rozmieszczenie elektrod), kapnografia, parametry życiowe, tlenoterapia (z kalkulatorem butli), wentylacja BVM, leki i dawki (kalkulatory bolusa i pompy), iniekcje (ID, SC, IM, IV, IO), dostępy naczyniowe, pobieranie krwi i posiewy, zgłębnik NG i cewnik moczowy, pozycje, aseptyka, zasady pracy i zaliczenia oraz przypadki do symulacji z opatrunkiem i kompetencjami.

Działy można przeglądać według tematu albo według zajęć: Zajęcia 1 (sobota 14.11), Zajęcia 2 (niedziela 15.11), Zajęcia 3 (sobota 5.12) i Zajęcia 4 (niedziela 6.12). W działach omawianych na kilku zajęciach (GCS, EKG, leki, iniekcje, dostępy) każdy panel ma oznaczenie, z których zajęć pochodzi, a fiszki da się przerabiać osobno dla każdych zajęć.

Do tego słowniczek 346 pojęć (w tekście podkreślone kropkami, objaśnienie w dymku) i 211 fiszek, w tym pewniaki zapowiedziane przez prowadzącego.

**Otwórz:** https://blokadzi.github.io/procedury-ratunkowe/

Na iPhonie: otwórz link w Safari → Udostępnij → „Dodaj do ekranu początkowego”. Aplikacja zapisze się jako „PCM” z własną ikoną. Na Androidzie: menu Chrome → „Dodaj do ekranu głównego”.

Cała aplikacja to jeden plik `index.html`, działa też otwarta prosto z dysku. Postęp (powtórzone działy i fiszki oznaczone „Umiem”) zapisuje się w przeglądarce, a po zalogowaniu także na koncie.

To materiał do nauki zebrany z notatek z zajęć, nie protokół. Obowiązują aktualne wytyczne i procedury prowadzącego.

## Konta

Logowanie nickiem i hasłem (bez adresu e-mail) synchronizuje między urządzeniami powtórzone działy i fiszki oznaczone „Umiem”. To te same konta co w kursie [Leki ratownika](https://blokadzi.github.io/leki-ratownika/): baza Supabase, schemat i funkcje w repozytorium `leki-ratownika` (plik `supabase.sql`). Postęp PCM zapisuje się w sekcji `umiem` z kluczami `pcm:…`, więc nie miesza się z postępem kursu, a zmiana bazy nie była potrzebna.

Logowanie działa w wersji z GitHuba i w pliku otwartym z dysku, gdy jest internet. Kopia na stronie Claude go nie ma, bo ta strona blokuje połączenia z zewnętrznymi serwerami; pokazuje za to link do wersji z GitHuba.
