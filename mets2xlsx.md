# Obecné

Skript je určený k vypsání bibliografických metadat z hlavního metadatového souboru METS nacházejícího se v NDK balíčku do tabulky ve formátu XLSX (Excel). Ve vstupním adresáři, který uživatel zadává v argumentu '-s', skript automaticky vyhledá všechny soubory mets_*.xml a následně vytvoří soubor xlsx, jehož adresa a název jsou definovány v argumentu '-o'.

Skript vytřídí monografie a periodika a v excelovém souboru založí pro každý typ dokumentu vlastní list. Ve výchozím nastavení se tedy zakládají dva listy: 'Monografie' a 'Periodika'. 

Aktuální verze skriptu (0.1) byla vyvíjena a testována na základě dosud nejpoužívanějších verzích Definic metadatových formátů, tj. DMF pro periodika v. 1.8 a DMF pro monografie v. 1.4.

# Příklad spuštění v příkazové řádce Windows

`c:\temp>mets2xlsx_windows_v-0-1.exe -p title title_uuid urnnbn -m volume_title volume_uuid ccnb urnnbn -s c:\temp\data -o c:\temp\test.xlsx -d`

Ke spuštění nápovědy:

`c:\temp>mets2xlsx_windows_v-0-1.exe -h`

# Výchozí nastavení
Při neuvedení argumentů `-p` a `-m` skript aplikuje výchozí nastavení vypisovaných hodnot.

Vypisované hodnoty pro monografie

- `multi_title`
- `multi_uuid`
- `volume_title`
- `volume_uuid`
- `ccnb`
- `isbn`
- `urnnbn`

Vypisované hodnoty pro periodika

- `title`
- `title_uuid`
- `ccnb`
- `issn`
- `volume_uuid`
- `volume_year`
- `volume_no`
- `urnnbn`
- `base_uuid`
- `base_year`
- `base_no`
- `base_lvl`

# Vlastní nastavení vypisovaných údajů

Vypisované hodnoty je možné modifikovat pomocí argumentů '-p' pro periodika a '-m' pro monografie. Hodnoty se oddělují mezerou. Pořadí, v jakém se hodnoty zadávají, je zohledněno při uspořádání sloupců v generované tabulce.

## Možné hodnoty pro periodika:

| hodnota | popis |
| ------- | ----- |
| `title` | titul titulové úrovně |
| `title_uuid` | uuid titulové úrovně |
| `ccnb` | číslo České národní bibliografie (uváděno na titulové úrovni) |
| `issn` | identifikátor issn (uváděno na titulové úrovni) |
| `record_source` | sigla zdrojového katalogizačního záznamu (uváděno na titulové úrovni v `//recordInfo/recordContentSource`) |
| `record_id` | identifikátor zdrojového katalogizačního záznamu (uváděno na titulové úrovni v `//recordInfo/recordIdentifier`) |
| `volume_no` | číslo ročníku |
| `volume_year` | rok ročníku
| `volume_uuid` | uuid ročníku
| `urnnbn` | identifikátor urn:nbn (uváděno na základní úrovni, tj. na úrovni čísla nebo přílohy) |
| `base_no` | číslo základní úrovně (tj. čísla nebo přílohy) |
| `base_year` | datum vydání základní úrovně (tj. čísla nebo přílohy) |
| `base_uuid` | uuid základní úrovně (tj. čísla nebo přílohy) |
| `base_lvl` | základní úroveň (tj. `MODS_SUPPL` nebo `MODS_ISSUE`) |