## Generativní AI

Generativní AI je část umělé inteligence zaměřená na vytváření nového obsahu, jako jsou texty, obrázky, zvuky a videa, prostřednictvím učení se z existujících dat. Na rozdíl od tradiční AI, která analyzuje a interpretuje data, generativní AI aktivně generuje nové výstupy, často s originálními a kreativními výsledky.

Jedním z nejpoužívanějších nástrojů postavených na generativní AI je ChatGPT. Vedle něj existuje řada dalších (Claude, Google Gemini, Meta Llama atd.). Nástroje fungují na principu konverzace, tj. uchovává si informace, které byly řečeny v předchozích zprávách (postupně ale informace zapomíná). Ideální je vložení příkladu. Prompty je možné zadávat v různých jazycích. Jazyk promptu nemusí být shodný s jazykem výstupu.

Platí dvě obecná pravidla:

* Generativní AI může poskytovat nepravdivé nebo zavádějící informace (ačkoli se jeho výstupy zdají velmi důvěrychodné).
* Pokud do generativní AI něco vložíme, může to zobrazit někomu jinému nebo to obecně využít k trénování svého modelu (existuje *Temporary chat*, která dotazy do trénovacích dat nevkládá).

Do AI můžeme vložit reálná data, uměle vytvořená data (např. náhodně vygenerovaná) nebo mu pouze vysvětlíme strukturu našich dat.

### Příklady použití

#### Napsání kódu

AI můžeme požádat o napsání kódu pro řešení nějaké konkrétní úlohy. Můžeme ho požádat i o vysvětlení, zeptat se na alternativní způsob řešení atd.

Pozor na následující:

* kód může obsahovat chyby, může být zbytečně složitý nebo obsahovat věci, které neznáme,
* abychom se posunuli svými znalostmi dál, je potřeba kódu porozumět.

Můžeme požádat i o vylepšení kódu, který jsme vytvořili, protože v něm vidíme určité nedostatky.

Příklad zadání:

> Mám datový soubor o tučňácích uložený v pandas tabulce penguins. Tabulka má následující sloupce: species, island, bill_length_mm, bill_depth_mm, flipper_length_mm, body_mass_g, sex, year Řeším otázku: "Který druh tučňáka má v datasetu zastoupení pouze na ostrově Dream?" Mám tento kód, chci po tobě, abys ho vylepšil. Snaž se využívat pouze věci, které znají začátečníci v Pythonu a pandas.
>
> ```py
> penguins_vyber = penguins[penguins["species"] == "Adelie"]
> print(penguins_vyber["island"].unique())
> penguins_vyber = penguins[penguins["species"] == "Gentoo"]
> print(penguins_vyber["island"].unique())
> penguins_vyber = penguins[penguins["species"] == "Chinstrap"]
> print(penguins_vyber["island"].unique())
> ```

Můžeme požádat i o přepis kódu do jiného jazyka, který známe lépe, např. do SQL.

> Mám datový soubor o tučňácích uložený v pandas tabulce penguins. Tabulka má následující sloupce: species, island, bill_length_mm, bill_depth_mm, flipper_length_mm, body_mass_g, sex, year
>
> Mám tento kód:
>
> ```py
> filtered_penguins = penguins[(penguins['body_mass_g'] < 3500) & (penguins['flipper_length_mm'] > 200)]
> ```
>
> Přepiš ho do jazyka SQL.

#### Vysvětlení a oprava kódu a doplnění komentářů

Často se stává, že dlouho editujeme nějaký kód a nevidíme v něm chybu, která by byla někomu jinému jasné. AI nástroj může posloužit jako "druhý pár očí", který nám může pomoci odhalit chybu.

> Mám datový soubor o tučňácích uložený v pandas tabulce penguins. Tabulka má následující sloupce: species, island, bill_length_mm, bill_depth_mm, flipper_length_mm, body_mass_g, sex, year
>
> Dále mám tabulku islands se sloupci island a archipelago
>
> Chci obě tabulky propojit, abych měl v nové tabulce data o všech tučňácích kompletní. Proč je tento příkaz špatně?
>
> ```py
> penguins_merge = pd.merge(penguins, islands, on="left", how="island")
> ```

Pokud máme nějaký kód (např. najdeme ho na internetu, ve firemním projektu atd.), kterému nerozumíme, můžeme požádat AI o jeho vysvětlení. AI umí doplnit do kódu komentáře (obvykle dopíše vysvětlení ke každému řádku) nebo vypíše souvislý text, který vysvětluje, co kód dělá.

Pozor na následující:

* pokud do AI vložíme nějaký kód, AI ho vloží do trénovacích dat a může ho zobrazit někomu jinému,
* pokud je kód součástí nějakého rozsáhlého projektu, nemusí ho AI interpretovat správně (např. může používat knihovny, které nejsou veřejně dostupné).

#### Nápady na analýzu

> Mám datový soubor o tučňácích uložený v pandas tabulce penguins. Tabulka má následující sloupce: species, island, bill_length_mm, bill_depth_mm, flipper_length_mm, body_mass_g, sex, year
>
> Vytvoř 5 zadání pro analytické zpracování těchto dat. Zadání by měla být zaměřená na práci s knihovnou pandas. 2 zadání budou zaměřená na vizualizace pomocí seaborn.

### Cvičení

::exc[excs/speedating-1]
::exc[excs/speedating-2]

### Příklady na doma

Níže najdeš tři úlohy, které můžeš vyřešit s využitím AI nástrojů.

::exc[excs/index-svobody]
::exc[excs/zeny-ict]
::exc[excs/nabytek]
