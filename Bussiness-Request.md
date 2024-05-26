Název aplikace: Suplier Register

Vize:
Aplikace vytvářená k vyhledání a ověření údajů o právnických a fyzických osobách. K ověření a vyhledání dat bude použitý API ares.gov. Vyhledaná data bude možné uložit do vlastní databáze a z databáze ji poté i vymazat.

Product:
Problem
•	Uživatel potřebuje soubor informací pro ověření právnické nebo fyzické osoby k následnému uložení do vlastní databáze
Solution
•	Aplikace Suplier register umožňuje vyhledání subjektu dle IČO
•	Aplikace Suplier register umožňuje vyhledání subjektu pomocí fultextového vyhledávání
•	Aplikace Suplier Register umožňuje ukládání údajů o právnických nebo fyzických osobách dle vyhledaných informací v registru ARES
•	Aplikace Suplier Register umožňuje mazání informací o uloženém subjektu
Advantages
•	Přenositelnost
•	Práce pouze s aktuálně ověřenými daty
•	Možnost dalšího rozvoje funkcionalit 
Zákazníci
•	Prodej jako funkcionalita v rámci větších softwarových celků






Vložení IČO
Why we need this User Story
Bez této funkcionality nelze zadat IČO subjektu do formuláře
User Story goal
Cílem této funkcionality je zadat IČO subjektu pro vyhledávání do formuláře
User story context
Uživatel zadá do vstupního pole pro zadání IČO identifikační číslo organizace. Aplikace nato validuje vstupní údaje vložené uživatelem k vyhledávání, a to v souladu s formátem čísla IČO. (8 číslic)

Vyhledávání subjektu podle IČO
Why we need this User Story
Bez této funkcinality nelze vyhledat informace o subjektu
User Story goal
Vyhledat informace o zadaném subjektu v interní databázi, respektive skrz externí API ARES
User story context
Uživatel zadá do vstupního pole pro zadání IČO identifikační číslo organizace. Aplikace nato validuje vstupní údaje vložené uživatelem k vyhledávání, a to v souladu s formátem čísla IČO. (8 číslic). Aplikace provede kontrolu v interní databázi. Pokud není záznam v interní databázi nalezen, zašle dotaz na externí API ARES.

Zobrazení výsledků vyhledávání
Why we need this User Story
Chci vidět detaily o subjektu dle zadaného IČO
User Story goal
Vidím získané informace o zadaném subjektu
User story context
Aplikace zobrazí informace o subjektu
Zobrazené informace o subjektu:
•	Název subjektu
•	Adresa
•	Datum vzniku
•	Datum zániku

Ukládání informací o subjektu do interní databáze
Why we need this User Story
Bez této funkcionality nelze uložit zobrazené údaje do interní databáze
User Story goal
Uložení požadovaných informací do interní databáze
User story context
•	Aplikace uloží vyhledané informace o subjektech do interní databáze


Výmaz informací o subjektu z interní databáze
Why we need this User Story
Bez této funkcionality nelze vymazat uložené údaje z interní databáze
User Story goal
Výmaz uložených informací z interní databáze
User story context
•	Aplikace vymaže uložené informace o subjektu z databáze pro interní použití

Integrace s ARES API
Why we need this User Story
Bez této funkcionality nelze integrovat data s ARES API
User Story goal
Aplikace integruje externí API pro získání aktualních dat o subjektech
User story context
Aplikace odesílá dotaz na ARES API se zadaným a ověřeným IČO. Zpracovává a ukládá získané informace z externího API

