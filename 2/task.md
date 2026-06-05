1. Format zadania:
Zadanie należy wykonać w formie interaktywnego notatnika Jupyter Notebook (.ipynb), edytując udostępniony plik bazowy. Kod powinien być napisany w języku Python. Notatnik musi być uruchomiony przed zapisaniem (tak, by było widać wszystkie wyniki działania kodu, a w szczególności osiągniętą dokładność modelu po treningu i po testowaniu).

2. Struktura nagłówka:
Pierwsza komórka notatnika musi być komórką typu Markdown i zawierać następujące informacje (wyśrodkowane):
- Tytuł dokumentu: "Rozpoznawanie obrazów: [Wpisz nazwę przedmiotu, np. Sieci Neuronowe / Deep Learning]"
- Imię i nazwisko studenta
- Kod grupy
- Numer albumu
- Nazwa przedmiotu

3. Baza kodu i zbiór danych:
Do wykonania zadania należy wykorzystać udostępniony przez wykładowcę notatnik bazowy, który pobiera zbiór CIFAR-10, przygotowuje dane wejściowe, tworzy prostą sieć konwolucyjną oraz zawiera przykładowy proces treningu i testowania modelu klasyfikującego obrazy do 10 klas.

W drugiej komórce notatnika (Markdown) należy umieścić:
- Krótki opis (w punktach), jakie główne modyfikacje zostały przez Ciebie wprowadzone w kodzie względem wersji początkowej, aby osiągnąć cel zadania.

TREŚĆ ZADANIA:
Notatnik jest już wstępnie podzielony na sekcje. Twoim zadaniem jest zmodyfikowanie istniejącego kodu w taki sposób, aby osiągnąć jak najwyższą skuteczność klasyfikacji obrazów na zbiorze testowym CIFAR-10. Każdą większą zmianę opatrz krótkim komentarzem wyjaśniającym, dlaczego została wprowadzona.

CZĘŚĆ 1: ZROZUMIENIE I WSTĘPNA ANALIZA MODELU
Cel: Zapoznanie się z bazową architekturą udostępnionego rozwiązania.

Kroki do wykonania:
1. Analiza danych: Przeanalizuj, w jaki sposób ładowany jest zbiór CIFAR-10, jakie transformacje są stosowane do obrazów oraz jak działa DataLoader. Zwróć uwagę na rozmiar batcha, wymiary danych wejściowych oraz liczbę klas.
2. Analiza modelu: Zidentyfikuj obecną architekturę modelu MyFirstCNN, liczbę warstw, liczbę filtrów konwolucyjnych, sposób użycia warstwy pooling, warstwy liniowe na końcu oraz funkcję kosztu CrossEntropyLoss i optymalizator Adam.
3. Analiza wyniku bazowego: Uruchom bazową wersję notatnika i sprawdź, jaką dokładność osiąga model bez Twoich modyfikacji.

CZĘŚĆ 2: OPTYMALIZACJA MODELU CNN
Cel: Zmodyfikowanie sieci, jej parametrów lub procesu treningowego tak, aby poprawić skuteczność rozpoznawania obrazów.

Kroki do wykonania:
1. Eksperymenty i strojenie (Hyperparameter tuning): Zmodyfikuj dowolne elementy struktury i uczenia omawiane na zajęciach. Możesz m.in.:
- Zmienić liczbę warstw konwolucyjnych.
- Zmienić liczbę filtrów w warstwach Conv2d.
- Dodać kolejne warstwy pooling lub warstwy liniowe.
- Zmodyfikować funkcje aktywacji.
- Zmienić learning rate w optymalizatorze Adam.
- Zmienić batch_size.
- Zwiększyć liczbę epok trenowania.
- Dodać inne elementy poprawiające jakość modelu, jeśli były omawiane na zajęciach.
2. Trening: Wytrenuj swój nowy model.
3. Wymóg zaliczeniowy: Wyjście komórki testującej musi jednoznacznie pokazywać, że model osiągnął co najmniej 50% dokładności na zbiorze testowym. Upewnij się, że ten wynik został zapisany w pliku .ipynb przed jego wysłaniem.
4. Pamiętaj, że ocenianie będzie zależne od uzyskanej dokładności modelu:
- od 50% – ocena 3.0
- od 60% – ocena 3.5
- od 70% – ocena 4.0
- od 80% – ocena 4.5
- od 90% i więcej – ocena 5.0
5. Uzyskanie wyniku powyżej 90% jest trudne i będzie wymagało bardzo dobrego dostrojenia modelu oraz procesu treningowego. Ocena końcowa z tego zadania będzie następnie uśredniona z oceną uzyskaną za poprzednie zadanie z modelem do mnożenia dwóch liczb.

CZĘŚĆ 3: EWALUACJA I WIZUALIZACJA
Cel: Potwierdzenie i przetestowanie skuteczności ulepszonego modelu.

Kroki do wykonania:
1. Wykres błędu: Wygeneruj wykres błędu uczenia się w czasie, potwierdzając, że funkcja kosztu maleje wraz z kolejnymi epokami.
2. Testowanie: Uruchom komórkę ewaluacyjną z danymi testowymi i upewnij się, że końcowa dokładność modelu jest wyraźnie pokazana w wynikach notatnika.
3. Analiza predykcji: Uruchom kod losujący obraz ze zbioru testowego i porównujący przewidywaną klasę z prawdziwą etykietą. W nowej komórce Markdown krótko skomentuj, czy model zwykle trafia poprawnie oraz w jakich przypadkach może się mylić.
4. Przykładowe testy: Uruchom końcową komórkę kilka razy, aby sprawdzić zachowanie modelu na różnych losowych obrazach. Krótko opisz swoje obserwacje.

Uwagi końcowe:
- Notatnik powinien być czytelny, uporządkowany i podzielony logicznie na sekcje.
- Każda większa zmiana względem wersji początkowej powinna zostać krótko opisana.
- Nie usuwaj kluczowych elementów notatnika, takich jak sekcje treningu, testowania, wizualizacji i zapisu modelu.
- Ocenie podlega nie tylko końcowy wynik, ale również sposób przygotowania notatnika, czytelność zmian i poprawność wykonania całego zadania.