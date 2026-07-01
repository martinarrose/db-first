# table name: concessionario_di_auto_usate

- marca: VARCHAR(100)
- modello: VARCHAR(100)
- anno_immatricolazione: YEAR
- colore: VARCHAR(100)
- carburante: SMALLINT //0 diesel, 1 benzina, 3 automatico ecc...
- cilindrata: SMALLINT
- stato: SMALLINT // 0 distrutta, ecc... 10 ottimo stato
- kilometri_percorsi: MEDIUMINT
- cambio: SMALLINT //0=manuale ad H, 1 manuale sequenziale, 2 autimatico ecc...
- numero porte: TINYINT
- descrizione auto: TEXT
- prezzo: MEDIUMINT
- peso in kg: SMALLINT
- sinistro stradale: BOOLEAN ( 🐥)
- descrizione sinistro stradale: TEXT
- ruota di scorta: BOOLEAN
