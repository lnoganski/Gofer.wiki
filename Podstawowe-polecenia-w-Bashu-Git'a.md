# Komendy Git

**pwd** - wyświetlenie ścieżki w której się znajduję
 

**cd <nazwa katalogu>** - wejście w odpowiedni katalog
**ls** - wyświetlenie listy plików i folderów w bieżącym katalogu
 
### Tworzenie repozytorium
**git init** - zainicjowanie stworzenie nowego repozytrium Gita
 
Mamy teraz informacje, że bazujemy na branchu master oraz w katalogu „repo” stworzył się katalog „.git” z repozytorium

**git status** - informacje o naszym repozytorium oraz pokazuje pliki które mogą być załadowane do brancha i które można skomitować.
Wynik:
 
Po wgraniu jakichś plików np. Aplikacje.txt i Wymagania.txt do katalogu „repo” możemy wyświetlić ich status.
 
Na czerwono wyświetlane są pliki nieśledzone, które nie są gotowe do wypuszczenia..


###  Dodawanie plików do indexu
**git add <nazwa pliku>** - spowoduje że plik zostanie dodany jako śledzony i będzie gotowy do zapisu. 
 Po ponownym odpytaniu git status ten plik będzie oznaczony kolorem zielonym.
 

**Git rm –cached** Aplikacje.txt – cofnięcie pliku Aplikacje.txt z poziomu śledzenia.
**Git add .** – dodanie wszystkich plików jako gotowych do zapisu.


### Zapisywanie plików w repozytorium
Git commit -m ”Treść jaką ma być okraszona informacja dotycząca plików, np. co zostało w nich wprowadzone ”


### Historia commitów
Git log – informacja o wcześniejszych commitach
 
**git config --global user.name** "Łukasz Nogański" – zmiana w polu Author osoby która tworzy commit
**git config --global user.email** "lnoganski" – zmiana w polu adres email osoby która tworzy commit

Weryfikacja i podgląd zmian w pliku
Git diff Aplikacja.txt – wyświetla zmiany jakie zostały wprowadzone w pliku Aplikacja.txt


Zapisywanie plików nieprzygotowanych lub nieśledzonych plików
Git commit -a -m „Nazwa commita” – dodanie commita i jednocześnie załadowanie plików do zapisu

Wycofywanie niezapisanych zmian
Git restore ./Wymagania.txt – cofa wcześniej wprowadzone zmiany w pliku.
Git restore –staged <nazwa pliku> - drugi sposób

Wycofywanie zmian z wybranego commita
Git revert <nr commita>
Zamknięcie okna – wpisz wq!


Przywracanie stanu repozytorium do wybranego commita
Git reset <nr commita> - cofa zmiany do pierwszego commita, ale po wybraniu git status lub git diff <nazwa pliku> widzimy że mamy dalej widzimy zmiany które były przedmiotem usuniętych commitów. Możemy je dalej scommitować albo uruchomić komendę git restore <nazwa pliku>.


Ignorowanie plików lub folderów
Touch .gitignore – powstanie plik z którego git będzie sczytywał pliki które ma ignorować.


Stworzenie gałęzi/branch
Git branch <nazwa brancha> - stworzenie nowego brancha
Git branch – wyświetla listę branchy
Git checkout <nazwa brancha> - przełączenie się do podanego brancha

Łączenie zmian między branchami
Git merge <nazwa brancha z którego kopiujemy pliki>


Zapisywanie zmian do schowka
Git stash – zapisanie zmian do schowka. Po tej komendzie pliki gotowe do zapisu w repozytorium są zapisywane w schowku więc nie ma ich widocznych po komendzie git status.
Możemy teraz przełączyć się na inny branch i tam dokonywać zmian.
Git stash apply - Przywrócenie zmian ze schowka



GITHUB
Dodanie w Git naszego zdalnego repozytorium
Git remote add origin https://github.com/lnoganski/testgita.git

Synchronizacja lokalnego repozytorium ze zdalnym
git push -u origin <nazwa brancha> - wypchnięcie naszego lokalnego repozytorium do repozytorium zdalnego na github do brancha który podamy.
Git push –all – wysłanie wszystkich branchy z lokalnego na zdalny

Pobranie zdalnego repozytorium
Git fetch origin <nazwa brancha> – zaciągnięcie/pobranie informacji o zdalnym repozytorium z brancha <nazwa brancha>
Git merge – dodanie zmian z repo zdalnego na nasz aktualny repo lokalny (tam gdzie się aktualnie znajdujemy)
Git pull origin <nazwa brancha> - pobranie informacji o zdalnym repo z podanego brancha i od razu dodanie zmian do naszego lokalnego brancha
Git pull –all – pobranie wszystkich branchy ze zdalnego repo
Git clone https://github.com/lnoganski/testgita.git - pobranie całego repozytorium do katalogu w którym się obecnie znajdujemy
