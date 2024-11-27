Poradové číslo stretnutia: 12.

Dátum a čas: 23.11.2024 13:15

Účastníci: Veronika Bojda, Samuel Dubný, Johanka Jakubove, Martin Vitan.

## Plán stretnutia ##

Dokončenie návrhu.

## Výsledky stretnutia ##

Tím kompletne premyslel a prerobil dátový model. Zmeny nastali vo všetkých tabuľkách a zaviedla sa nová konvencia podla ktorej sa každý člen tímu bude vedieť orientovať v dátovom modeli:
* cudzie klúče majú predponu fk_,
* tabluľky majú predponu t_,
* číselníkové tabuľky začínajú predponou c_.

Tím navrhol aj component diagram.

Počas konzultovania dátového modelu sa zistilo, že treba urobiť následujúce zmeny vo vizuálnom návrhu:
* Do všetkých input okien na zadávanie osôb sa bude dať zadať iba osoba, ktorá už je evidovaná v systéme;
* V prípade, že osoba ešte nebola zaevidovaná v systéme, administrátor ju pridá kliknutím na tlačidlo "pridať osobu" a vyplnením formuláru 3.1.3 ktorý sa otvorí v novom okne;
* Do všetkých input okien na zadávanie zložky / zamestnania / zaradenia sa bude dať zadať iba to čo je už evidované v systéme;
* V prípade, že zložka / zamestnanie / zaradenie v systéme nie je, administrátor ju pridá vyplnením input okna "iné", čím sa aktualizujú príslušné tabuľky v databáze;
* Administrátor pridá nové miesto vyplnením input okna "iné";

Odteraz tím vedie a pravidelne rozširuje používatelskú príručku.


## Rozdelenie úloh na ďalší týždeň ##
* Samuel: testovacie scenáre (prvých 50 % z katalógu)
* Martin: prvotná Django aplikácia, v nej potrebné moduly a prázdne page
* Veronika: testovacie scenáre (druhých 50 % z katalógu)
* Johanka: naprogramuje jednoduchý návrh navigácie


### Plán nasledujúceho stretnutia: ###
Prípraví sa možnosť prihlasovania pre administrátorov. Vytvorí sa skušobné admin konto na testovanie. Vytvoria sa tlačítka a input na možnosť prihlásenia a pribudnú potrebné časti stránky pre administrátorov.