# Země EU podle kvality života, stárnutí a výdajů na zdravotní péči (2024)

## O projektu
Státy Evropské unie procházejí výraznou demografickou proměnou: prodlužuje se délka života a populace stárne. Tento trend se týká celé EU, jednotlivé státy na něj ale nejsou stejně připravené. Výrazně se liší tím, kolik dávají do zdravotnictví, i tím, jak dobře se žije jejich seniorům. Projekt se snaží zjistit, které státy jsou si v těchto ohledech podobné a čím se od sebe skupiny zemí nejvíc liší.

## Cíle projektu
* **Rozdělit státy EU podle zvolených ukazatelů:** vytvořit shluky zemí podle ukazatelů v oblasti stárnutí, kvality života a výdajů na zdravotní péči.
* **Porovnat profily zemí:** zjistit, které země mají podobný profil a ve kterých ukazatelích se nejvíc liší.
* **Ověřit souvislost s ekonomickou vyspělostí:** zjistit, zda bohaté ekonomiky s vyššími výdaji na zdravotnictví mají zdravější a lépe zabezpečené obyvatelstvo v důchodovém věku.

## Data a metodika
* **Zdroj dat:** Eurostat, rok 2024 (27 členských států EU)

---

* **Ukazatele:**
    * Naděje dožití při narození – průměrný počet let, kterých se novorozenec dožije
    * Roky zdravého života při narození – počet let prožitých bez zdravotního omezení
    * Riziko chudoby nebo sociálního vyloučení 65+ – podíl osob ve věku 65+ ohrožených chudobou nebo sociálním vyloučením (%)
    * Index stáří – poměr počtu seniorů k počtu dětí
    * Index ekonomické závislosti seniorů – počet osob 65+ na 100 osob v produktivním věku
    * Výdaje na zdravotní péči – výdaje na zdravotnictví (% HDP)

---

* **Dostupnost dat:**
    * Pro některé ukazatele nebyla data dostupná za všechny země:
        * Lucembursko: roky zdravého života při narození
        * Malta: výdaje na zdravotní péči
        * Finsko: výdaje na zdravotní péči
    * Chybějící hodnoty byly nahrazeny hodnotou z nejbližšího dostupného roku.

---

* **Metody:**
    * Hierarchická shluková analýza (Wardova metoda, eukleidovská vzdálenost)
    * Nehierarchická shluková analýza k-means

---

* **Postup:**
    * Nejprve jsme pomocí korelační matice zkontrolovali korelace mezi proměnnými.
    * Vyřadili jsme proměnnou index stáří, protože silně korelovala s indexem ekonomické závislosti seniorů (r = 0,82). Dál jsme pracovali s 5 proměnnými.
    * Proměnné mají různé jednotky, proto jsme je před shlukovou analýzou standardizovali pomocí z-skóre.
    * Provedli jsme hierarchické shlukování a podle dendrogramu zvolili počet shluků (řez ve výšce 5 dává 4 shluky).
    * Pro jednotlivé shluky jsme vypočítali průměry ukazatelů.
    * Pro volbu počtu shluků u metody k-means jsme vykreslili sutinový graf. Křivka se láme mezi 3 a 4 shluky, zvolili jsme 4.
    * Provedli jsme shlukovou analýzu k-means a pro jednotlivé shluky vypočítali průměry ukazatelů.

---

* **Kód:**
    * Celá analýza je zpracovaná v kódu, který jde postupně spustit od načtení dat až po výsledné grafy a tabulky. Kód vychází ze skriptu z platformy Kaggle, který jsme upravili pro naše data a ukazatele.
    * Co kód dělá:
        * **Načtení dat:** načte data stažená z Eurostatu přes odkaz z GitHub.
        * **Popisná statistika:** vypíše popisné statistiky pro všechny ukazatele.
        * **Korelační analýza:** spočítá a vykreslí korelační matici, podle které je vyřazen index stáří.
        * **Standardizace:** převede proměnné na z-skóre.
        * **Hierarchické shlukování:** provede shlukování Wardovou metodou s eukleidovskou vzdáleností a vykreslí dendrogram.
        * **K-means:** vykreslí sutinový graf pro volbu počtu shluků a provede shlukování metodou k-means.
        * **Vyhodnocení:** spočítá průměry ukazatelů ve shlucích a vykreslí graf shluků.

---

* **Výstupy:**
    * tabulka popisných statistik
    * korelační matice
    * dendrogram
    * sutinový graf (metoda lokte)
    * graf shluků k-means
    * tabulky průměrů ukazatelů a seznamy zemí v jednotlivých shlucích

## Výsledky
* **Shluky:** obě metody rozdělily státy do 4 skupin:
    * **Západ a sever:** Belgie, Česko, Dánsko, Německo, Francie, Nizozemsko, Rakousko, Polsko, Slovensko, Finsko, Švédsko
    * **Východ:** Bulharsko, Estonsko, Chorvatsko, Lotyšsko, Litva, Maďarsko, Rumunsko
    * **Jih:** Řecko, Španělsko, Itálie, Portugalsko, Slovinsko
    * **Malé státy:** Irsko, Kypr, Lucembursko, Malta
* **Porovnání metod:** Wardova metoda a k-means vyšly téměř stejně. Jediný rozdíl je Švédsko, které k-means zařadila k jižním státům.

---

* **Průměry ukazatelů ve shlucích (Wardova metoda):**

| Skupina | Naděje dožití | Roky zdravého života | Riziko chudoby 65+ (%) | Ekonomická závislost seniorů | Výdaje na zdravotní péči (% HDP) |
| --- | --- | --- | --- | --- | --- |
| Západ a sever | 81,42 | 61,93 | 14,21 | 32,62 | 10,19 |
| Východ | 77,33 | 62,27 | 35,26 | 33,60 | 7,52 |
| Malé státy | 83,20 | 65,40 | 23,28 | 24,58 | 7,22 |
| Jih | 82,84 | 68,84 | 22,26 | 35,70 | 9,12 |

## Závěr
* Státy EU se rozdělily do 4 skupin: východ, jih, malé státy (IE, CY, LU, MT) a západ a sever.
* Nejhůř vycházejí pobaltské a balkánské státy, které mají nízkou naději dožití a vysoké riziko chudoby seniorů.
* Západní a severní Evropa má nejvyšší výdaje na zdravotnictví a nejmenší chudobu seniorů.
* Česko patří do skupiny se západní Evropou. Spolu s Polskem a Slovenskem ale leží na hranici mezi východem a západem.
* Vyšší výdaje na zdravotnictví souvisejí hlavně s nižší chudobou seniorů. Jižní a malé státy mají vyšší naději dožití i při nižších výdajích.

## Zdroje
* Eurostat:
    * Naděje dožití při narození: https://ec.europa.eu/eurostat/databrowser/view/demo_mlexpec/default/table?lang=en
    * Roky zdravého života při narození: https://ec.europa.eu/eurostat/databrowser/view/hlth_hlye/default/table?lang=en
    * Riziko chudoby nebo sociálního vyloučení 65+: https://ec.europa.eu/eurostat/databrowser/view/ilc_peps01n/default/table?lang=en
    * Index stáří a index ekonomické závislosti seniorů: https://ec.europa.eu/eurostat/databrowser/view/demo_pjanind/default/table?lang=en
    * Výdaje na zdravotní péči: https://ec.europa.eu/eurostat/databrowser/view/hlth_sha11_hf/default/table?lang=en
* Odkaz na projekt na GitHubu: https://github.com/tanaber12/Python-projekt.git
* Při zpracování projektu byla využita umělá inteligence Claude a skript ze stránky Kaggle.
