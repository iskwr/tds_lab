# Laboratorium 2

Repozytorium — https://github.com/iskwr/tds_lab.git
Aplikacja — Codex na Windows
Model i poziom rozumowania — GTP-6.2 Sol Średni

## 1. Cel i zakres. Co prototyp otrzymuje, co zwraca i do czego ma służyć?
Prototyp ma przyjmować temat i treść wiadomości oraz zwracać etykietę spam albo ham wraz z oszacowaniem prawdopodobieństwa spamu. Ma działać lokalnie, bez dostępu do skrzynki i bez usuwania wiadomości. W ramach laboratorium sprawdziłam z użyciem agenta dane i przy jego pomocy przygotowałam plan uczenia oraz oceny.
## 2. Wybrane podejście i uzasadnienie. Opisz potrzebne przygotowanie danych, metodę reprezentacji tekstu i rodzaj modelu. Wyjaśnij, dlaczego wybrano to podejście. Porównaj wybrany model z jedną alternatywą. Przy najważniejszych wyborach wskaż obserwację danych, informację z dokumentacji lub porównanie, które przemówiło za decyzją.
train.csv zawiera 180 wiadomości (120 ham, 60 spam), a validation.csv — 60 (40 ham, 20 spam). Nie znaleziono braków ani identycznych wiadomości. Zachowamy oba pliki i ich podział. Użyjemy TF-IDF, bo nadaje mniejszą wagę słowom częstym w wielu wiadomościach. Zachowuje informację o wystąpieniach słów, pomija ich kolejność. Wybieramy regresję logistyczną z L2, która ogranicza wpływ pojedynczych słów przy małej próbie. Porównamy ją z Naive Bayes, który może przeceniać współwystępujące słowa, np. „oferta” i „rabat”.

## 3. Kroki planu i ich zależności. Prześledź drogę od dostarczonych wiadomości do oceny odpowiedzi modelu. Wskaż kolejność czynności, potrzebne dane i wyniki, które trzeba zachować. Wyjaśnij, co powstaje w każdym kroku i do czego jest potrzebne dalej.
 - Wczytać dane treningowe. Użyć parsera CSV z kodowaniem UTF-8, ponieważ wiadomości mogą zawierać przecinki i nowe linie.
 - Dopasować reprezentację tekstu. Na danych treningowych ustalić słownik i wagi TF-IDF, a następnie zamienić wiadomości na wektory.
 - Wytrenować oba modele. Podać im wektory i etykiety. Wybór ustawień i progu oznaczania spamu oprzeć na porównaniach wewnątrz zbioru treningowego. Zapisać dopasowaną reprezentację tekstu, parametry modelu i próg.
 - Sklasyfikować nową wiadomość. Zamienić jej tekst na wektor za pomocą zapisanego TF-IDF, obliczyć prawdopodobieństwo spamu i zastosować ustalony próg. Do przewidywania wystarcza tekst wiadomości. Słownik i parametry modelu pozostają stałe.
## 4. Planowana ocena. Wskaż dane do oceny, sposób porównania przewidywań z etykietami oraz wybrane miary. Wyjaśnij, co miary pokażą o przeoczonym spamie i prawidłowych wiadomościach uznanych za spam.
Na 60 wiadomościach walidacyjnych porównamy przewidywania obu modeli z etykietami. Macierz pomyłek pokaże przepuszczony spam i fałszywe alarmy. Większą wagę dajemy fałszywym alarmom, bo oznaczenie prawidłowej wiadomości jako spam może sprawić, że użytkownik ją przeoczy. Podamy ich liczbę i odsetek wśród prawidłowej poczty. Precision pokaże trafność oznaczeń spamu, recall odsetek wykrytego spamu, F1 podsumuje obie miary, a accuracy poda odsetek wszystkich poprawnych decyzji.
## 5.Niewiadome i możliwe korekty. Wskaż, które założenia wymagają jeszcze sprawdzenia. Opisz, jak je sprawdzisz i co należałoby zmienić w planie, gdyby okazały się błędne.
 - Podobne wiadomości. Wykryto trzy pary podobnego spamu wewnątrz treningu i cztery między zbiorami, m.in. „Low Price Smokes” i „Discount Smokes”. Przy dzieleniu danych treningowych podobne wiadomości umieścimy w tej samej części. Wynik na pełnej walidacji porównamy z wynikiem po pominięciu czterech podobnych wiadomości. Jeśli przewaga modelu zniknie, wybór uznamy za wstępny.
 - Przygotowanie i wybór modelu. Sprawdzimy, czy maskowanie znaczników takich jak [Spambayes] ogranicza fałszywe alarmy i czy TF-IDF wypada lepiej niż zwykłe zliczenia. Rozważymy zmianę reprezentacji lub modelu, jeśli alternatywa daje mniej fałszywych alarmów przy podobnym wykrywaniu spamu na kilku podziałach treningu.
 - Mały, historyczny zbiór. Jedna wiadomość zmienia recall o 5 punktów procentowych, więc obok procentów podamy liczby pomyłek. 
