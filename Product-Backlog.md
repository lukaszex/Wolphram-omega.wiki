## Backlog produktu- wersja pierwotna
Wymagania dotyczące programu do obliczeń matematycznych Omega

1. Nasz produkt  z założenia ma być prosty w obsłudze, wprowadzanie danych przez użytkownika musi odbywać się w sposób intuicyjny.
2. Program może w wersji testowej działać w oparciu o interfejs konsoli.
3. Operacje, które ma wykonywać program
Działania na macierzach, tj. suma, różnica, iloczyn macierzy, wyznaczanie macierzy odwrotnej (o sprawdzanie, czy jest to możliwe)
Rysowanie wykresów funkcji (w oparciu o prostą bibliotekę graficzną)
Operacje na wielomianach, tj.: suma, iloczyn, różnica, iloraz, znajdowanie miejsc zerowych
Funkcja prostego kalkulatora (również w oparciu o prosty interfejs graficzny)
Kalkulator dla liczb zespolonych (suma, różnica, iloczyn, moduł, iloraz)
4. Program, musi działać niezawodnie, bez względu na złożoność obliczeń, nawet kosztem zwiększenia zużycia pamięci obliczeniowej.
5. Produkt musi posiadać mechanizm do znajdowania błędów, wprowadzonych przez użytkownika i chronić swoje działanie poprzez zastosowanie odpowiednich algorytmów, pozwalających na wychwycenie błędu.
6. Produkt ma być lekką i darmową alternatywą dla oprogramowania konkurencji.
7. Produkt nie powinien korzystać z dokonań konkurencji.
8. Wykorzystujemy wszystkie możliwości i udogodnienia języka C++, skupiamy się na programowaniu obiektowym.
    















Zmiany, które należy uczynić po analizie pierwszego sprintu
Kwestie do poprawy, stan na 04.05.2017 
    Dostrzec można duże problemy podczas  podziału obowiązków pomiędzy członkami Zespołu Deweloperskiego. Należy poprawić frekwencję na codziennych zebraniach scrumowych
    W kwestii organizacji pracy konieczne jest wprowadzenie narzędzia, które pozwoli monitorować czas pracy każdego członka Zespołu. Dane te są konieczne do badania pracochłonności zadania, odgrywają rolę w sprawozdawczości projektu, nad którym pracujemy. Serwis github.com nie udostępnia takiego narzędzia bezpośrednio, więc zadaniem, które należy opracować jest wdrożenie monitoringu za pomocą innych dostępnych (najlepiej bezpłatnie) narzędzi.
    Do przeprowadzenia pozostaje: analiza rynkowa. Jako Zespół Deweloperski nie znamy swojej pozycji na rynku, musimy poznać mocne i słabe strony konkurencji. Analiza będzie przydatna także w określeniu funkcji, które program będzie miał za zadanie spełniać. Bez analizy tej niemożliwa jest do napisania specyfikacja programu. Problem pozostaje kwestią otwartą, należy wybrać 1 osobę, która opracuje powyższy problem i zestawi go w przejrzysty sposób.
    Kwestia wyboru środowiska programistycznego: spośród wielu dostępnych narzędzi należy jednogłośnie wybrać najbardziej odpowiednie w naszej pracy, jednocześnie mając na uwadze ograniczony budżet. Zadanie to należy powierzyć maksymalnie jednej osobie, która po wybraniu środowiska sporządzi stosowny raport oraz przedstawi reszcie zespołu obsługę, podstawowe narzędzia i funkcjonalności w jak najszybszy możliwy sposób.
    Bliski termin zakończenia projektu zmusza nas do rozpoczęcia prac nad kodem źródłowym programu. Właściciel wymaga,  aby uczynić jak najszybszy postęp w tym kierunku. Jeden z członków zespołu musi zająć się pisaniem pierwszej wersji testowej programu. Program nie musi początkowo wykonywać skomplikowanych operacji matematycznych, ważne jest utworzenie bazy, z której będziemy mogli później wszyscy korzystać.











Możliwe problemy, które będzie trzeba rozwiązać w czasie pisania kodu
Problem z programowaniem obiektowym, ponieważ jest to temat świeży, który będzie dopiero wdrażany w projekcie. Zespół (jak wynika ze sprawozdań) posiada już pewną wiedzę z tego zakresu, jest ona jednak nieco ograniczona i nie była jeszcze wykorzystywana w praktyce.
Wybór zakresu operacji, które będzie realizować nasz program. Cały zespół musi podjąć decyzję, czy wszystkie funkcjonalności będą rozwijane oddzielnie, czy też skupiamy się na jednym, ale zaawansowanym problemie matematycznym, tak aby stać się najlepszym produktem na rynku oferującym tę funkcjonalność.
Problem z operacjami matematycznymi. Dużym problemem może stać się dostosowanie składni i możliwości języka C++ do skomplikowanych problemów matematycznych. Należy problem dokładnie przedyskutować i podjąć decyzję, czy zmierzamy w kierunku upraszczania programu i rezygnacji z niektórych operacji, które mogą okazać się czasochłonne.
Problem z powielaniem rozwiazań konkurencji. Jako narzędzie, które dopiero pojawia się na rynku, nie możemy w żaden sposób korzystać z gotowych rozwiązań, algorytmów i funkcji, które oferuje nasza konkurencja. Działanie to będzie wymagało ogromnego wysiłku umysłowego, jednak w ostateczności może stanowić przewagę, która pozwoli na zdobycie dobrej pozycji na rynku programów do obsługi operacji matematycznych.

## Aktualizacja po drugim sprincie
Drugi sprint przyniósł pozytywne korzyści w kwestii organizacji naszej pracy. Wprowadzony został dodatkowy system, który pozwoli na monitorowanie czasu pracy każdego pracownika. Wszyscy członkowie Zespołu Deweloperskiego zostali poinformowani o wprowadzonych zmianach.
Dokonano również wyboru środowiska do pisania kodu. Demokratyczna większość zdecydowała za wyborem środowiska CodeBlocks, co uważamy za trafny wybór, który pomoże nam w realizacji naszego zadania.
Przygotowano analizę rynkową, dotyczącą dostępnych produktów na rynku, co pozwoliło na sformułowanie głównych zadań, jakie program będzie miał za zadanie spełniać. Pozwala to na określenie założeń kolejnego sprintu. W związku ze zbliżającymi się terminami, na oddanie gotowego projektu zespół musi przyspieszyć swoje działania i przejść do tworzenia gotowego kodu źródłowego programu.
