The `TRANSVERSE.ZIP` archive is dedicated to the transverse data associated with the practice or the practitioner, and not belonging to an individual patient record. 

<br>

#### `README.TXT` of the `TRANSVERSE.ZIP` archive

This `README.TXT` follows the same layout as the `README.TXT` of the portability archive and of the Patient archives. See section <a href="specs-main-structure-archive.html#readme">README.TXT of the portability archive</a>

**Logical model**

The logical model associated with the README.TXT file can be consulted <a href="StructureDefinition-pdlgc-readme.html">here</a>

**Example of `README.TXT` of a transverse archive**

```txt
Fournisseur Sortant :
=============
    . IdNatStruct : 175259803546
    . raisonSociale : Editeur Exemple de LGC
    . Contact de Portabilité : service Portabilité
        . email : portabilite@editeur.fr
        . Téléphone : +33100000000

Application de l'éditeur émetteur :
=========================
    . Modèle : LGC modèle
    . Nom : LGC example
    . Version : 1.2
    . Identifiant : 175259803546/2789345815

Instructions :
=============
. Consultez les fichiers de documentation accessibles dans le répertoire DOCUMENTATION\ pour interpréter les données

Arborescence :
============
     README.TXT
     + TRANSVERSE
        AGENDA.ICS
│       COMPTA.txt
│       LOGS.CSV

```

<br>

#### `TRANSVERSE` sub-directory

This sub-directory gathers the data specific to the exported practice or practitioner: calendar, management data, traces, activity logs, etc. 
The list of files actually present depends on the scope of the export (refer to the **Security, interoperability and ethics reference document on LGC data portability**) and on the data available in the source software.
