Poradové číslo stretnutia: 11.

Dátum a čas: 17.11.2024 13:15

Účastníci: Veronika Bojda, Samuel Dubný, Johanka Jakubove, Martin Vitan.

## Plán stretnutia ##

Úprava vizuálnych návrhov podľa spätnej väzby od zadávateľky.

## Výsledky stretnutia ##

Tím upravil vizuálny návrh budúcej webovej aplikácie. Zmeny nastali predovšetkým v návrhovh Formulár pre predstavenia a Zobrazenie predstavenia. V týchto a ďalších formulároch bolo potrebné prerobiť dizajn, veľkosť písma a rozloženie jendotlivých polí, na žiadosť zadvatelľky. Odprezentované návrhy boli následne použité, ako vzor pre stránky týkajúce sa iných objektov.

Ďalšou dôležitou časťou stretuntia, bola konzultácia Entitno relačného diagramu a návrhu databázy. Riešili sa napríklad následovné otázky:

* Budú predstavenia rozdelené v tabuľkách podľa zánru, alebo budú v jednej spoločnej tabuľke?
   * Vzhľadom na očakávaný počet dát, budú všetky v jednej tabuľke, kde bude žáner len atribútom.

* Bude inscenačný tím samostatatná tabuľka?
   * Áno bude, napriek malej rozdielnosti medzi jednotlivými žánrami, bude jednoduhšie nechať určité množstvo polí nevyplnené, v prípade potreby. Pre prehľadnosť nebude priamo zahrnutý v atribútoch Divadelnej hry.

* Súčasťou konkrétneho predstavenia (reprízy) bude aj obsadenie, bude to predstavovať samostatnú tabuľku?
   * Nedospeli sme k lepšiemu riešeniu, keďže predstavenie má vždy iný, neobmedzený počet postáv. Každé predstavenie bude mať vlastnú tabuľku s názvom postavy a menom umelca.

* Ako budeme narábať s obrázkami a dokumentami?
   * Budú mať v databáze samostatnú tabuľku, budú priradené buď k predstaveniu, podujatiu alebo osobe. Budeme k nim mať uložený formát a cestu, keďže ich plánujeme po nahratí administrátorom do systému ukladať na server.

Poslednou témou stretnutia bola úvaha nad Django Administrátorským rozhraním. Do akej miery ho využijeme na úpravu databázy. Napirek jeho širokým možnostiam, rozhodli sme sa túto možnosť nechať naďalej otvorenú. Budeme plánovať robiť úpravu databázy cez nami vztvorený front-end a Django Admin Site využijeme v prvom rade na úpravu administrátorských účtov.



## Rozdelenie úloh na ďalší týždeň ##
* Samuel: dokončí posledné potrebné vizuálne návrhy
* Martin: začne pracovať a vymýšľať návrhu tried systému (Class diagram)
* Veronika: tvorba Dátového modelu
* Johanka: zhotovenie Entitno - relačného diagramu

## Podrobnejšie informácie o nasledujúcich stretnutiach ##
Ďalšie stretnutie plánujeme: 23.11.2024 online

### Plán nasledujúceho stretnutia: ###
Dokončovanie a refaktorizácia diagramov, konštrukcia návrhu systému.