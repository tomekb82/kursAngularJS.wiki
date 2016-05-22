### Zasięg 

- $parent

### Binding

 - {{::nazwa_pola_modelu}} -jeżeli chcemy aby dane były na stałe zapisane i nie były odświeżane przy zmianie modelu

### DI

$inject

### Kontrolery

 - wstrzykiwanie $scope lub nie (this -> Controller as)

 - zasięg zmiennej w funkcji - dotyczy konkretnego kontrolera

### Dyrektywy

#### Podstawowe

 - ng-model

 - ng-init - zmienne o globalnym zakresie

 - ng-bind

 - ng-bind-template

 - **ng-bind-html**: wyświetlanie HTML'a (np. w zmiennej kontrolera), naleleży pobrać moduł **angular-sanitize**  (.min.js) oraz dodać w zależnościach [ngSanitize]

 - **ng-include**: dołączanie szablonów HTML do strony

 - ng-src: w <img> zamiast src

 - ng-class: jako parametr przyjmuje obiekt, np. ng-class="{first: $first, last: $last, middle: $middle, strong: $odd, underscore: $even}"

 - ng-class-even: jako parametr podajemy wyrażenia, np.np-class-even="'underscore'"

 - ng-if: np. w obiektach <ul> jeżeli lista pusta, np. ng-if="users.length"

 - ng-style: propgramowe ustawianie styli CSS

 - ng-switch on = "nazwa_zmiennej"/ ng-switch-default / ng-switch-when="nazwa_wybranej_opcji" 

### Zarządzanie formularzami

## Style

### div
 - container
 - row
 - text-center
 - col-xs-4

### select
 - form-control

### ul
- list-group

### li
- list-group-item


 
