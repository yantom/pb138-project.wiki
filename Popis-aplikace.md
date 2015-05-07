# Popis aplikace

Komunikace s aplikací bude probíhat přes jednoduchý GUI formulář. Uživatel vybere, zda chce konvertovat soubory odpovídající litevskému, slovenskému nebo arabskému wordnetu, zadá cestu ke vstupnímu souboru a cestu, kde se má uložit výstupní soubor.

### arabská větev programu
Nejprve proběhne validace vstupního XML dokumentu, pomocí XSD šablony. Pokud je vstupní soubor validní, tak si vytvořím několik kolekcí udržujících si informace načtené ze vstupního dokumentu (item, word, ...). Poté pro každý item (synset) najdu všechna slova do něj patřící a vygeneruji dočasný soubor ve formátu VisDic XML. Ten poté pomocí XSL tranformace převedu na soubor ve formátu DEBVisDic XML.

### litevská větev programu

### slovenská větev programu