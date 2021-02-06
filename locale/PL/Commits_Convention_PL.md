> Na tej stronie znajdziesz informacje o tym, jak nazywamy wprowadzone zmiany. Używamy do tego [Conventional Commits](https://www.conventionalcommits.org)
> i odsyłamy na ich stronę, w celu zagłębienia się. To jest tylko nasza skrytka, której używamy w ramach szybkiego przypomnienia.

## Jak tworzyć commity w konwencji _"Conventional Commits"_

```
<typ>(<zakres>)<!>: #<numerZadania> - wiadomość
```
* typ — oznacza jakiej wagi zmiany wprowadzamy do repozytorium. [Tutaj](https://github.com/kurczaczkowe-rzeczy/randomizator/wiki/Commits_Convention_PL#używane-typy-zatwierdzania-zmian)
* zakres — oznacza strefę, w której wprowadzamy zmiany. Wprowadzamy tutaj np. nawę komponentu, ekranu, 
  strony, w której wprowadzane są zmiany. Wprowadzanie zakresu jest opcjonalne.
* ! — oznacza, że zmiany są bardzo znaczące i mogą być niekompatybilne z poprzednią wersją.
* numerZadania — numer issue, w ramach którego zostały wprowadzone zmainy.
* wiadomość — mówi innym współtwórcom, co zostało wdrożone w zmianach.

### Przykłady
Dodamy nowy komponent ze wpisem do storybook'a, który dodatkowo będzie posiadał zmiany niekompatybilne
z poprzednią wersją:
```
feat(NewComponent)!: #12 - add component with stories
```

Gdy dodajemy w wielu miejscach zmiany, wtedy nasz przykładowy commit będzie wyglądał następująco:
```
fix(AwesomeComponent, OtherComponent): #34 - remove buttons
```
Jeśli zmiany występują w wielu miejscach, ale na jednym ekranie to wtedy zapisujemy tak:
```
feat(AwesomeScreen): #108 - add dropdown menu
```

## Używane typy zatwierdzania zmian

* feat – zmiany wprowadzają nową funkcjonalność;
* fix – zmiany wprowadzają poprawki do istniejących funkcjonalności;
* docs – zmiany wprowadzane w dokumentacji;
* chore – zmiany niemające wpływu na bazę kodu takie jak aktualizacja paczek;
* refactor – zmiany niewprowadzające ani nowych funkcjonalności, ani poprawek;
* tests – zmiany wprowadzające w testy, tj. dodawanie nowych, poprawki istniejących itd.;
* perf – zmiany wprowadzające usprawnienie wydajności aplikacji;
* styles – zmiany wprowadzające brakujące formatowanie kodu takie jak dodanie brakujących średników,
  przecinków, usunięcie nadmiarowych pustych liń itd.;
* ci – zmiany wprowadzające konfiguracje oraz skrypty CI;
* build – zmiany wpływające na proces budowania aplikacji;
* revert – odwołanie zmian;

