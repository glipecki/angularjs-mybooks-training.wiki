## Praca z projektem
### Wymagania
* dostępny Maven >= 3.x.x
* dostępny nodejs >= 0.10.0 (opcjonalne)
* dostępna Java >= 1.8
** wystarczy wersja rozpakowana, nie musi być instalowana na poziomie systemu ;)
* IDE własnego wyboru (polecam Eclipse, IntelliJ)
** dla IntelliJ wersja Community jest ok
* edytor kodu, może być IDE, polecam coś lżejszego typu Atom, Sublime Text
** https://atom.io/
** https://www.sublimetext.com/3

### Uruchomienie bez IDE

#### Uruchomienie gotowej aplikacji
Zbudowaną aplikację można uruchomić, np. do testów:
* po zbudowaniu _mvn clean package_ można uruchomić z lini poleceń: _java -jar target/mybooks-0.1.0-SNAPSHOT.jar_

#### Praca nad aplikacją bez IDE
Nad aplikacją można też pracować nie uruchamiająć IDE, należy zbudować serwer REST i wskazać alternatywne niż jar źródło zasobów statycznych:
* istnieje możliwość uruchomienia z linii poleceń ze wskazaniem folderu zasobów statycznych, wtedy serwer REST będzie chodził z wersji zbudowanej a pliki web będzie można zmieniać i odświeżać w przeglądarce:
_java -jar target/mybooks-0.1.0-SNAPSHOT.jar --spring.resources.static.locations="file:`pwd`/src/main/resources/static/"_

### Uruchomienie projektu z IDE
* z dowolonego IDE wspierającego Maven uruchamiamy jako Java Application na metodzie: _net.lipecki.training.mybooks.MyBooksApplication#main_
* wszystkie kody części webowej są dla uproszczenia w _src/main/resources/static/_
* ważne urle:
** aplikacja REST i Web pod adresem _http://localhost:8080_
** swagger ui (wykonywalna dokumentacja REST) pod adresem _http://localhost:8080/swagger-ui.html_ (gdyby nie załadowała się od razu lista usług, robimy refresh ;))
** strona uruchamiająca testy pod adresem _http://localhost:8080/test/SpecRunner.html_

### Live reload
Mając node'a można włączyć tryb liverload, gdzie wszystkie zmiany w plikach spowodują automatyczne odświeżenie przeglądarki. Szczególnie przydatne powierzchni roboczej na której zmieszczą się oba okna (z kodem i przeglądarki) równocześnie widoczne ;)
* potrzebny node
* jednorazowo uruchamiamy _./init.sh_
* uruchamiamy do pracy _./grunt_
* wszystkie adresy na porcie _9000_, przykładowo aplikacja pod adresem _http://localhost:9000_

## Wymagania funkcjonalne
| Wymaganie        | Obowiązkowość    |
| ---------------- | ---------------- |
| Przeglądanie listy książek | xxx |
| Filtrowanie listy książek | xxx |
| xxx | xxx |
| xxx | xxx |