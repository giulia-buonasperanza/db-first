# Concessionaria

## Schema Tabella `marche`
| Nome Colonna | Tipo | Abbrituti | Index | 
|---|---|---|---|
| id | UNSIGNED INT | NOT NULL, AUTO_INCREMENT | PRIMARY KEY |
| marca | VARCHAR(25) | NOT NULL, UNIQUE | INDEX |


## Schema Tabella `modelli`
| Nome Colonna | Tipo | Abbrituti | Index | 
|---|---|---|---|
| id | UNSIGNED INT | NOT NULL, AUTO_INCREMENT | PRIMARY KEY |
| modello| VARCHAR(50) | NOT NULL, UNIQUE | INDEX | 
| marca_id | UNSIGNED INT | NOT NULL | FOREIGN KEY(marche) |

## Schema Tabella `carburanti`
| Nome Colonna | Tipo | Abbrituti | Index | 
|---|---|---|---|
| id | UNSIGNED INT | NOT NULL, AUTO_INCREMENT | PRIMARY KEY |
| carburante | VARCHAR(25) | NOT NULL | INDEX


## Schema Tabella `tipologie`
| Nome Colonna | Tipo | Abbrituti | Index | 
|---|---|---|---|
| id | UNSIGNED INT | NOT NULL, AUTO_INCREMENT | PRIMARY KEY |
| tipologia | VARCHAR(50) | NOT NULL | INDEX |

## Schema Tabella `immagini`
| Nome Colonna | Tipo | Abbrituti | Index | 
|---|---|---|---| 
| id | UNSIGNED INT | NOT NULL, AUTO_INCREMENT | PRIMARY KEY 
| img | VARCHAR(255) | NOT NULL | |
| automobile_id | UNSIGNED INT | NOT NULL | FOREIGN KEY(automobili) |

## Schema Tabella `automobili`
| Nome Colonna | Tipo | Abbrituti | Index | 
|---|---|---|---|
| id | UNSIGNED INT | NOT NULL, AUTO_INCREMENT | PRIMARY KEY 
| modello_id | UNSIGNED INT | NOT NULL | FOREIGN KEY(modelli) |
| cambio | VARCHAR(20) | NOT NULL | INDEX |
| carburante_id | UNSIGNED INT | NOT NULL | FOREIGN KEY(carburanti) |
| km | INT | NOT NULL | INDEX
| anno_immatricolazione| YEAR | NOT NULL | INDEX |
| prezzo | DECIMAL | NOT NULL | INDEX | 
| porte | TINYINT | NOT NULL | INDEX |
| tipologia_id | UNSIGNED INT | NOT NULL | FOREIGN KEY(tipologie) |
| colore | VARCHAR(20) | NOT NULL | INDEX |
| cilindrata | INT | NOT NULL | INDEX | 






