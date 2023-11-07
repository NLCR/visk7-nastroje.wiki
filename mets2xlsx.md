# Obecné

Skript je určený k vypsání bibliografických metadat z hlavního metadatového souboru METS nacházejícího se v NDK balíčku do tabulky ve formátu XLSX (Excel). Ve vstupním adresáři, který uživatel zadává v argumentu `-s`, skript automaticky vyhledá všechny soubory `mets_*.xml` a následně vytvoří soubor xlsx, jehož adresa a název jsou definovány v argumentu `-o`.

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

## Možné hodnoty pro monografie:

| hodnota | popis |
| ------- | ----- |
| `multi_title` | titul vícesvazku |
| `multi_uuid` | uuid vícesvazku |
| `volume_title` | titul svazku |
| `volume_uuid` | uuid svazku |
| `volume_no` | číslo svazku |
| `volume_year` | datum vydání svazku |
| `ccnb` | číslo České národní bibliografie |
| `isbn` | identifikátor isbn |
| `urnnbn` | identifikátor urn:nbn |
| `record_source` | sigla zdrojového katalogizačního záznamu (uváděno na titulové úrovni v `//recordInfo/recordContentSource`) |
| `record_id` | identifikátor zdrojového katalogizačního záznamu (uváděno na titulové úrovni v `//recordInfo/recordIdentifier`) |
| `base_lvl` | základní úroveň (dle Definic metadatových formátů očekáváno `MODS_VOLUME`, skript pracuje i s `MODS_SUPPL`) |

# Interpretace datumů

Pokud uživatel při spuštění skriptu zadá přepínač `-d`, vytvoří se třetí list "Periodika datumy". V tomto listu jsou hodnoty napevno definovány a přebírají se pouze z periodik. Specifikem tohoto listu je interpretace hodnoty v elementu dateIssued na základní úrovni dokumentu, která se do excelové tabulky zapíše ve formátu datumu. Podporovanými formáty datumů jsou vzorce uvedené v Pravidlech pro popis periodik v. 8.5, s. 17:

- DD.MM.RRRR - pokud známe den (např. 27.01.1998)
- MM.RRRR - pokud známe pouze měsíc (např. 01.1998)
- RRRR - pokud známe pouze rok (např. 1998)
- RRRR-RRRR – vydání pro více roků (např. 1998-1999)
- MM.-MM.RRRR - vydání pro více měsíců (např. 01.-02.1998)
- MM.RRRR-MM.RRRR – vydání pro více měsíců (např. 12.1998-01.1999)
- DD.MM.-DD.MM.RRRR - vydání pro více dní (např. 31.01.-01.02.1998)
- DD.MM.RRRR-DD.MM.RRRR – vydání pro více dní (např. 31.12.1998-01.01.1999)
- DD.-DD.MM.RRRR – vydání pro více dní (např. 02.-03.02.1998)

Hodnoty, v nichž jsou rozsahy datumů (uvedené pomlčkou mezi), jsou rozděleny na START a KONEC.

Záměrem této funkčnosti skriptu je možnost řadit periodika od nejstaršího čísla k nejnovějšímu. Díky tomu je možné kontrolovat správnost bibliografických údajů na základě číselné posloupnosti jednotlivých čísel. Tímto způsobem je možné odhalit překlepy v `dateIssued`, `partNumber`, ale i pomíchání více titulů s vlastními číselnými řadami pod jeden titul.

## Příklad využití pro kontrolu, zda číselná řada postupuje po jedné:

1. Předpokládejme, že ve sloupci E máme hodnoty "dateIssued start" a ve sloupci G máme partNumber čísla
2. Seřadíme si tabulku. 1. prioritu řazení definujeme dle titulu, 2. prioritu řazení dle "dateIssued start"
3. V buňce H3 si vytvoříme funkci `=KDYŽ(G3-G2=1;1;0)` a roztáhneme ji dolů na zbytek sloupce.
4. Ve sloupci H zapneme podmíněné formátování pro hodnotu "0" pro pohodlnější kontrolu
5. Dokumenty, u nichž bude uvedena "0", nepostupují v řadě po jedné a vyžadují si pozornost. Může se sice jednat o přelom ročníku nebo chybějící číslo, ale také o překlepovou chybu, kterou je nutné opravit.
	
Ad 3. bod: Pokud chceme eliminovat nuly u chybějících čísel, můžeme vytvořit funkci `=KDYŽ(AND(G3>G2;G3<G4);1;0)`, která kontroluje, zda je předchozí číslo nižší a následující číslo vyšší.

## Limity:

- při kontrole je nutné odfiltrovat nežádoucí nálezy, tj. přelomy ročníků, chybějící čísla a datumy uvedené v partNumber
- kontrolu nelze provést, pokud je na jeden rok (RRRR) nebo na jeden měsíc (MM.RRRR) uvedeno více čísel
- současná verze skriptu neumí pro Microsoft Excel interpretovat datumy před rokem 1900. Dočasným řešením je použití Libreoffice Calc namísto Excelu.