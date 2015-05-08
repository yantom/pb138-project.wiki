# Popis aplikace

Komunikace s aplikací bude probíhat přes jednoduchý GUI formulář. Uživatel vybere, zda chce konvertovat soubory odpovídající litevskému, slovenskému nebo arabskému wordnetu, zadá cestu ke vstupnímu souboru a cestu, kde se má uložit výstupní soubor.

### arabská větev programu
Nejprve proběhne validace vstupního XML dokumentu, pomocí XSD šablony. Pokud je vstupní soubor validní, tak si vytvořím několik kolekcí udržujících si informace načtené ze vstupního dokumentu (item, word, ...). Poté pro každý item (synset) najdu všechna slova do něj patřící a vygeneruji dočasný soubor ve formátu VisDic XML. Ten poté pomocí XSL tranformace převedu na soubor ve formátu DEBVisDic XML.

### litevská větev programu
Z vstupního souboru budou načítávány data po řádcích. Jednotlivé řádky budou prohnány regulárním výrazem, který bude sestaven podle formátu [slovenského](http://korpus.sk/WordNet.html) resp. [litevského](http://korpus.sk/ltskwn.html) wordnetu. Z vytažených dat bude rovnou konstruován a zapisován XML blok. Z každho řádku se budou do paměti 
### slovenská větev programu