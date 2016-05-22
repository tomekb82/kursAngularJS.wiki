$parent

### Binding

{{::nazwa_pola_modelu}} -jeżeli chcemy aby dane były na stałe zapisane i nie były odświeżane przy zmianie modelu

### DI

$inject

### Kontrolery

 - wstrzykiwanie $scope lub nie (this -> Controller as)

 - zasięg zmiennej w funkcji - dotyczy konkretnego kontrolera

### Dyrektywy

 - ng-init - zmienne o globalnym zakresie

 - ng-bind

 - ng-bind-template

 - **ng-bind-html**: wyświetlanie HTML'a (np. w zmiennej kontrolera), naleleży pobrać moduł **angular-sanitize**  (.min.js) oraz dodać w zależnościach [ngSanitize]

 - **ng-include**: dołączanie szablonów HTML do strony

 - ng-src: w <img> zamiast src

 - ng-class: jako parametr przyjmuje obiekt, np. ng-class="{first: $first, last: $last, middle: $middle, strong: $odd, underscore: $even}"
 
