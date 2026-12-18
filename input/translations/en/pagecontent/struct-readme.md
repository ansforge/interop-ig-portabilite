The `README.TXT` file is independent of the clinical content of the archive. It contains editorial information that is mandatory for the sending system, in accordance with volume 2b of the ITI technical framework: 

- contact point of the sending vendor that created the archive; 
- name and version of the software that created the archive; 
- general information on the structure of the archive (this information is not intended to be specific to the content stored in the archive);
- instructions for viewing the attached documents, if a viewer is provided (e.g. viewing 
health documents stored with their stylesheet in the same directory).
 
The content of `README.TXT` is encoded in 7-bit ASCII with the carriage return encoded as CRLF.

Two levels of `README.TXT` coexist in the portability archive: 

- one file at the root of the portability umbrella archive. This document complements the `MANIFEST.XML` and provides recipients with general information on the content of the portability archive, how to access the documents and, where applicable, useful information for consulting them;
- one README.TXT at the level of each Patient XDM archive and of the transverse data archive.

**Logical model**

The logical model associated with the `README.TXT` file can be consulted <a href="StructureDefinition-pdlgc-readme.html">here</a>

**Example of `README.TXT` of the portability archive**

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
     MANIFEST.XML
     + DOCUMENTATION
        DICO001.XML
        DICOOO2.XML
        VALUESET.JSON
        MAPPING.JSON
        ECH001.ZIP     
     + TRANSVERSE.ZIP
     + PAT00001.ZIP
     + PAT00002.ZIP
```
