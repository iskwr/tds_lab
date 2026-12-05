# Laboratorium 1
Repozytorium — https://github.com/iskwr/tds_lab.git
Aplikacja — Codex na Windows
Model i poziom rozumowania — GTP-6.2 Sol Średni

## Jaki wynik zlecono, jakie zmiany były dozwolone i o jakie informacje do odbioru poproszono agenta?
Zleciłam przygotowanie results/exercise-summary.json na podstawie data/exercise.csv. W pierwszym etapie kod, dane i testy miały pozostać bez zmian. W drugim zezwoliłam zmianę jednej etykiety, a ponowne wygenerowanie raportu zleciłam osobno. Poprosiłam o pokazanie poleceń, wyników ich wykonania, treści raportu, wyniku testu i ewentualnych problemów.
## Jak powstał raport? Wskaż wejście, polecenie, narzędzie, środowisko wykonania i wynik procesu. Dodaj link do końcowego raportu i wyjaśnij jego liczebności.
Codex użył narzędzia exec_command, aby uruchomić poniższe polecenie w lokalnym PowerShellu, w katalogu project: python describe_data.py --data data/exercise.csv --out results/exercise-summary.json. Skrypt wykonał się w Pythonie 3.11.8. Proces zakończył się kodem 0 i podał ścieżkę zapisu. Sprawdziłam z agentem, że input_file wskazywał właściwy CSV. Końcowy raport zawiera 8 wiadomości, w tym 4 ham i 4 spam. Skrypt bierze etykiety z CSV, a łączną liczbę wiadomości oblicza jako sumę obu liczników.
## Który fragment dokumentacji lub kodu wyjaśniłeś? Podaj plik i miejsce, własne wyjaśnienie oraz mały przypadek: przewidywanie, sposób sprawdzenia i wniosek.
W funkcji describe() w pliku describe_data.py linia counts[row["label"]] += 1 zwiększa licznik etykiety zapisanej w bieżącym rekordzie.
W przykładzie z etykietami ham, spam, ham, ham zmieniliśmy w opisie drugą etykietę na ham. Przewidziałam, że total_messages wyniesie 4. Przechodząc po rekordach zgodnie z kodem, ustaliliśmy, że label_counts zawiera dwa osobne wyniki: ham: 4 i spam: 0.
## Jak uruchomiono gotowy test, jaki był wynik i czego dotyczyło sprawdzenie?
python -B -m unittest discover -s tests -v
Wynik to Ran 1 test, OK i kod wyjścia 0. Test uruchomił skrypt na trzech syntetycznych wiadomościach z tests/fixtures/messages.csv. Sprawdził, czy program zakończył się poprawnie, zapisał czytelny JSON, wskazał właściwe wejście i podał oczekiwane liczebności: 3 wiadomości, w tym 2 ham i 1 spam.
## Jaką etykietę zmieniono w etapie 2? Jakiej zmiany liczebności oczekiwałeś, jakie operacje wybrałeś i dlaczego? Porównaj wynik przed zmianą i po nowym wykonaniu.
W data/exercise.csv zmieniłam z pomocą agenta etykietę wiadomości exercise-001 z ham na spam. Przewidziałam, że licznik ham spadnie o jeden, licznik spam wzrośnie o jeden, a łączna liczba wiadomości się nie zmieni.
Zleciłam ponowne uruchomienie skryptu, ponieważ poprzedni raport opisywał dane sprzed zmiany. Odczytałam nowy raport i porównałam go z przewidywaniem.
Suma SHA-256 w nowym raporcie różniła się od poprzedniej i zgadzała się z sumą obliczoną dla aktualnego CSV.
