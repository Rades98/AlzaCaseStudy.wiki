# Objednávky
* Id
* OrderCode = kód použitelný jako var. symbol
* Total - celková cena
* UserId - Id uživatele
* OrderStatusId - stav objednávky

## Endpointy

| HTTP Verb  | Cesta | Popis |
| ------------- | ------------- | ------------- |
| GET  | orders{userId} | Dotažení všech objednávek pro uživatele |
| POST  | orders{userId}  | Vytvoření nové objednávky |
| PATCH | orders{Id, OrderStatusId} | Změna stavu objednávky |
| DELETE | orders{Id} | Zrušení objednávky |

## Vytvoření objednávky
Vytvoření objednávky neblokuje žádné zboží, jen se musí vygenerovat číslo objednávky podle toho, jaké je poslední. formát je 5 písmen a 5 čísel.

### Vytvoření čísla objednávky
Z db se načte poslední číslo objednávky a inkrementuje se jeho hodnota, pokud se dojde do stavu, kdy se vyčerpá všech 5 číselných pozic, zvýší se poslední písmeno... A -> B a čísla se se nastaví na 0000. Tak samo se postupuje u písmen. Je necelých 31 x 10^12 volných kódů.

## Status objednávky
| Název EN | CZ | Vysvětlení |
| ------------- | ------------- | ------------- |
| Delivered | Doručeno | Objednávka byla doručena a je považována za vyřízenou. V DB drží kvůli případné reklamaci. |
| WaitingForPayment | Čeká se na platbu | Objednávka byla zaplacena, sklad už se mohl pohnout |
| Created | Vytvořeno | Objednávka byla vytvořena, čeká se na zadání adresy atp |
| InExpedition | V expedici | Objednávka byla vyexpedována |
| Canceled | Zrušeno | Objednávka byla zrušena - čas uvolnit zboží, jenž bylo rezervováno pro objednávku |
| New | Nová | Nová objednávka, kdy se ještě může přidat další zboží |



# Produkty
.... todo popis
## Endpointy

[GET] products{categoryId}

# Produktové kategorie
.... todo popis
## Endpointy

[GET] productCategories

# Uživatelé
..todo popis

## Endpointy

