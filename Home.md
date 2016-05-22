## Zasięg 

- $parent

## Binding

 - {{::nazwa_pola_modelu}} -jeżeli chcemy aby dane były na stałe zapisane i nie były odświeżane przy zmianie modelu

## DI

$inject

## Kontrolery

 - wstrzykiwanie $scope lub nie (this -> Controller as)

 - zasięg zmiennej w funkcji - dotyczy konkretnego kontrolera

## Dyrektywy

### Podstawowe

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

 - <form> - dodaj flage 'novalidate' - nie walidowane dane przez przeglądarkę
 - ng-model
 - ng-focus,ng-blur - pojawianie się komunikatu w zależnosci czy wybierzemy pole
 - ng-change, np. dla pola input checkbox(z ng-model, bez tego nie zadziala) - zmieniamy wartosc jakiegos pola w modelu (np. automatyczne dodawanie adresu email)
 - ng-disabled/ ng-readonly: blokowanie edytowalności pól na formularzu (np. na wartosc modelu boolean dla checkbox'a)

 - ng-options (tylko dla <select>, musi być ng-model): np. "zmienna.name group by zmienna.type for zmienna as tablica_wartosci_modelu"  -z grupowaniem typow  obiektow

 - ng-repeat

 - grupa checkboxów: ng-change i metoda filtrujaca po wybranych checkboxach (z uzycie filtra )

 - grupa radiobox: ng-model, ng-value

 - ng-submit: 
## Style

### div
 - container
 - well
 - row
 - alert alert-success
 - text-center
 - col-xs-4
 - checkbox, radio

### form
 - form-horizontal

 - div form-group
 - div col-sm-x, input form-control

### select
 - form-control

### ul
- list-group

### li
- list-group-item


 
