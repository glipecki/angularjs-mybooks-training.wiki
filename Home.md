## Praca z projektem
### Wymagania
* dostępny Maven >= 3.x.x
* dostępny nodejs >= 0.10.0 (opcjonalne, dla pracy z live reload)
* dostępna Java >= 1.8
    * wystarczy wersja rozpakowana, nie musi być instalowana na poziomie systemu ;)
* IDE własnego wyboru (polecam Eclipse, IntelliJ)
    * dla IntelliJ wersja Community jest ok
* edytor kodu, może być IDE, polecam coś lżejszego typu Atom, Sublime Text
    * https://atom.io/
    * https://www.sublimetext.com/3

### Uruchomienie bez IDE

#### Uruchomienie gotowej aplikacji
Zbudowaną aplikację można uruchomić, np. do testów:
* po zbudowaniu _mvn clean package_ można uruchomić z lini poleceń: _java -jar target/mybooks-0.1.0-SNAPSHOT.jar_

#### Praca nad aplikacją bez IDE
Nad aplikacją można też pracować nie uruchamiająć IDE, należy zbudować serwer REST i wskazać alternatywne niż jar źródło zasobów statycznych:
* istnieje możliwość uruchomienia z linii poleceń ze wskazaniem folderu zasobów statycznych, wtedy serwer REST będzie chodził z wersji zbudowanej, a pliki web będzie można zmieniać i odświeżać w przeglądarce:
_java -jar target/mybooks-0.1.0-SNAPSHOT.jar --spring.resources.static.locations="file:`pwd`/src/main/resources/static/"_

### Uruchomienie projektu z IDE
* z dowolonego IDE wspierającego Maven uruchamiamy jako Java Application na metodzie: _net.lipecki.training.mybooks.MyBooksApplication#main_
* wszystkie kody części webowej są dla uproszczenia w _src/main/resources/static/_
* ważne urle:
    * aplikacja REST i Web pod adresem _http://localhost:8080_
    * swagger ui (wykonywalna dokumentacja REST) pod adresem _http://localhost:8080/swagger-ui.html_ (gdyby nie załadowała się od razu lista usług, robimy refresh ;))
    * strona uruchamiająca testy pod adresem _http://localhost:8080/test/SpecRunner.html_

### Live reload
Mając node'a można włączyć tryb livereload, gdzie wszystkie zmiany w plikach spowodują automatyczne odświeżenie przeglądarki. Szczególnie przydatne przy dużej powierzchni roboczej, na której zmieszczą się oba okna (z kodem i przeglądarki) równocześnie widoczne ;)
* potrzebny node
* jednorazowo uruchamiamy _./init.sh_
* uruchamiamy do pracy _./grunt_
* wszystkie adresy na porcie _9000_, przykładowo aplikacja pod adresem _http://localhost:9000_

## Wymagania funkcjonalne
| Wymaganie        | Obowiązkowość    |
| ---------------- | ---------------- |
| Przeglądanie listy książek | wymagane |
| Filtrowanie listy książek | wymagane |
| Podgląd istniejącej książki | wymagane |
| Dodawanie nowej książki | wymagane |
| Edytowanie książki | wymagane |
| Możliwość dodania nowego autora podczas dodawania/edytowania książki | wymagane |
| Możliwość określenia opcjonalnej serii wydawniczej podczas dodawania/edytowania książki | wymagane |
| Możliwość określenia opcjonalnej jednej kategorii podczas dodawania/edytowania książki | wymagane |
| Możliwość określenia wielu kategorii podczas dodawania/edytowania książki | dodatkowe |
| Zarządzanie listą kategorii (dodawanie, edytowanie, lista) | wymagane |
| Zarządzanie listą serii wydawniczych (dodawanie, edytowanie, lista) | dodatkowe |
| Menu nawigacyjne z podświetlaniem aktualnie wyświetlonej podstrony | wymagane |
| Kręcioł podczas ładowania danych/przejść pomiędzy ekranami | dodatkowe |
| Testy serwisu sprawdzające poprawność korzystania z REST API | wymagane |
| Testy kontrolera sprawdzające poprawność przygotowywanych danych oraz obsługi interakcji użytkownika na poziomie kontolera | wymagane |
| Walidacja formularzy dodawania/edytowania (blokowanie wprowadzania niepoprawnych danych) | wymagane |
| Walidacja formularzy dodawania/edytowania (graficzne wspomaganie użytkownika, komunikaty, stylizacja) | wymagane |
| Zastosowanie dodatkowych elementów walidacji, np. format wprowadzanych danych dla ISBN | dodatkowe |
| Przygotowanie własnego walidatora formularza | ekstra |
| Stworzenie i zastosowanie własnego komponentu (dyrektywy) | dodatkowe |
| Testy stworzonej dyrektywy | ekstra |
| Wyświetlanie wiadomości typu toast (tj. np po dodaniu książki robimy przekierowanie na listę książek i na liście wyświetlamy zielony komunikat że książka została dodana) | ekstra |
| Propozycja logowania zdarzeń w aplikacji | dodatkowe |
| Wprowadzenie animacji wspartej przez framework (ngAnimate) np. podczas filtrowania wyników na liście książek | ekstra |
| Wprowadzenie tłumaczeń dla stałych etykiet w szablonach (angular-translate) | ekstra |
| Zaskocz mnie ;) | ekstra |

## Ocena

### Podstawa oceny
* **za datę oddania zadania będzie brana data wygenerowania pull request do repozytorium**
* spełnienie wymagań funkcjonalnych wymaganych
* stosowanie wzorców i dobrych praktyk, tj. separacja odpowiedzialności
* wykorzystanie platformowych mechanizmów framework'a

### Dodatki do oceny
* wymagania dodatkowe i ekstra mogą znacznie wpłynąć na ocenę dodając dodatkowe punkty
* dodatkowe punkty można otrzymać za jakość i styl kodowania

## Materiały pomocnicze
* http://slides.com/gregorry/angularjs-training
* https://code.angularjs.org/1.4.8/docs/guide
* https://angular-translate.github.io/
* https://docs.angularjs.org/guide/animations
* http://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/
* https://guides.github.com/activities/hello-world/