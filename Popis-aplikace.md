# Popis aplikace

Komunikace s aplikací bude probíhat přes jednoduchý GUI formulář. Uživatel vybere, zda chce konvertovat soubory odpovídající litevskému, slovenskému nebo arabskému wordnetu, zadá cestu ke vstupnímu souboru a cestu, kde se má uložit výstupní soubor. V případě chyby za běhu programu bude vypsána vhodná chybová hláška a výsledný XML soubor nebude uložen.

### arabská větev programu
Nejprve proběhne validace vstupního XML dokumentu, pomocí XSD šablony. Pokud je vstupní soubor validní, tak si vytvořím několik kolekcí udržujících si informace načtené ze vstupního dokumentu (item, word, ...). Poté pro každý item (synset) najdu všechna slova do něj patřící a vygeneruji dočasný soubor ve formátu VisDic XML. Ten poté pomocí XSL tranformace převedu na soubor ve formátu DEBVisDic XML.

### litevská a slovenská větev programu
Z vstupního souboru budou načítávány data po řádcích. Jednotlivé řádky budou zkontrolovány regulárním výrazem, který bude vhodně sestaven podle formátu [slovenského](http://korpus.sk/WordNet.html) resp. [litevského](http://korpus.sk/ltskwn.html) wordnetu. Ze získaných dat bude rovnou konstruován XML blok v DEBVisDic formátu, který bude posléze zapsán do výstupního souboru.  
V paměti zůstene uložená pouze mapa, jejíž klíčem bude slovo a hodnotou číslo, které určuje, kolikrát se již dané slovo objevilo ve wordnetu. Při parsování pro každé slovo aktualizuju mapu. Inkrementovanou hodnotu poté použiju jako hodnotu atributu 'sense' v XML tagu příslušícímu danému slovu v daném synsetu.
