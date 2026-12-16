# Země EU podle kvality života, stárnutí a výdajů na zdravotní péči (2024)​

# Demografické stárnutí a kvalita života seniorů v zemích EU (Shluková analýza)

## O projektu
Státy Evropské unie procházejí výraznou demografickou proměnou – prodlužuje se délka života a dochází ke stárnutí populace. Přestože tento trend postihuje celou EU, jednotlivé státy na něj nejsou stejně připravené a výrazně se liší financováním zdravotnictví i životní úrovní seniorů.

## Cíle projektu
* **Rozdělit státy EU podle zvolených ukazatelů:** Vytvořit shluky podle zvolených ukazatelů v oblasti stárnutí, kvality života a výdajů na zdravotní péči.
* **Porovnání profilů zemí:** Zjistit, které země mají podobný profil a ve kterých ukazatelích se země nejvíc liší.
* **Ověření souvislosti s ekonomickou vyspělostí:** Zjistit, zda bohaté ekonomiky s vyššími výdají na zdravotnictví mají zdravější a lépe zabezpečené obyvatelstvo v důchodovém věku​.

## Data a metodika
* **Zdroj dat:** Eurostat (27 členských států EU)
* data pro některé ukazatele nebyla dostupná pro všechny země
#
* **Ukazatele:**
    *   Naděje dožití při narození​
    *   Roky zdravého života při narození ​
    *   Riziko chudoby nebo sociálního vyloučení 65+ ​
    *   Index stáří ​
    *   Index ekonomické závislosti seniorů ​
    *   Výdaje na zdravotní péči
#
* **Dostupnost dat:**
    *   Data nebyla dostupná pro některé ukazatelé pro všechny země
        *  Lucembursko: roky zdravého života při narození
        *  Malta: výdaje na zdravotní péči
        *  Finsko: výdaje na zdravotní péči
    *   Chybějicí hodnoty byly nahrazeny hodnotou z nejbližšího dostupného roku
#
* **Metody:**
    *   Hiearchická shluková analýza (Wardova metoda, euklidovská vzdálenost)
    *   Nehierarchická shluková analýza k-means
#  
* **Postup:**
    *   Nejprve bylo potřeba zkontrolovat korelace mezi proměnnými pomoci korelační matice
    *   Byla vyřazena proměnná Index stáří,jelikož silně korelovala s indexem ekonomické závislosti
    *   Před samotnou shlukovou analýzou bylo nutné data standardizovat pomocí Z-score, jelikož proměnné měly různé jednotky
    *   Následně bylo provedeno hierarchické shlukování a na základě dendrogramu zvolen počet shluků
    *   Poté byly vypočitané průměry ukazatelů pro jednotlivé shluky
    *   Pro zvolení vhodného počtu shluku pro metodu k-means byl vykreslen sutinový graf
    *   následně byla provedena k-means shluková analýza a pro jednotlivé shluky byly vypočitané průměry
#
* **Zdroje:**
    *   https://ec.europa.eu/eurostat/databrowser/view/demo_mlexpec/default/table?lang=en​
    *   https://ec.europa.eu/eurostat/databrowser/view/hlth_hlye/default/table?lang=en​
    *   https://ec.europa.eu/eurostat/databrowser/view/ilc_peps01n/default/table?lang=en​
    *   https://ec.europa.eu/eurostat/databrowser/view/demo_pjanind/default/table?lang=en​
    *   https://ec.europa.eu/eurostat/databrowser/view/demo_pjanind/default/table?lang=en​
    *   https://ec.europa.eu/eurostat/databrowser/view/hlth_sha11_hf/default/table?lang=en​
