The `PATNNNNN.ZIP` archive contains the `IHE_XDM/` and `PDF/` directories as well as the `INDEX.HTM` and `README.TXT` files.

The logical model associated with this archive can be viewed <a href="StructureDefinition-pdlgc-archive-patient.html">here</a>

<br>

#### `INDEX.HTM` of the Patient XDM archive

The `INDEX.HTM` file is required by the IHE_XDM profile at the root of an XDM archive. It contains editorial information and complies with the XHTML specifications and [Health Document Exchange](https://esante.gouv.fr/annexe-sources-des-donnees-personnes-et-structures).

It contains: 

- the mandatory identification of the sending system that created the media: StructIdNat (healthcare structure identifier) and StructNom (structure name); 
- the optional warning from this institution regarding security and confidentiality; 
- a link to the `README.TXT` file.

**Logical model**

The logical model associated with the `INDEX.HTM` file can be viewed <a href="StructureDefinition-pdlgc-index.html">here</a>


**Example of an `INDEX.HTM` file**: 

```html
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html>
    Emetteur : LGC Exemple (3859645252)
    Voir le fichier <a href="README.TXT">ReadMe</a>
</html>
```
<br>

#### `README.TXT` of the Patient XDM archive

This `README.TXT` follows the same outline as the `README.TXT` of the portability archive and the Patient archives. See section <a href="specs-main-structure-archive.html#readme">README.TXT of the portability archive</a>.
This file is required by the IHE_XDM profile and describes the structure specific to each XDM archive (different from the portability archive).

**Logical model**

The logical model associated with the `README.TXT` file can be viewed <a href="StructureDefinition-pdlgc-readme.html">here</a>

**Example of a `README.TXT` of a Patient archive**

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
     INDEX.HTM
     + IHE_XDM
        + SUBSET01
        + README.TXT
            METADATA.XML
            DOC10001.XML
            DOC10002.XML

```
<br>

#### `IHE_XDM/` directory 

This `IHE_XDM` directory contains a `SUBSET01` subdirectory containing all the transmitted documents: 

- the patient's administrative and medical data document(s);
- the mandatory `METADATA.XML` document, containing the XDS metadata, logical representations of the document set.

<br>

#### `PDF/` directory of the Patient XDM archive

The `PDF/` directory, located at the root of the XDM archive, is an extension to the IHE_XDM profile. It gathers a PDF/A-1 version of the structured documents contained in the `IHE_XDM/` directory, intended exclusively for human consultation. These files are not intended to be used by an information system and in no way replace the structured documents, which remain the reference source for automated processing.

The naming of the PDF files must make it possible to unambiguously establish the correspondence with the structured document to which they relate.

<br>

#### `METADATA.XML` of the Patient XDM archive

In accordance with the IHE XDM profile, each Patient XDM archive contains, in its `SUBSET01` subdirectory, a `METADATA.XML` file structured according to the XDS-like metadata model (submission set, entries and associations). Certain constraints are applied to this file to fit the LGC portability context.

The construction of this file is detailed in the <a href="https://esante.gouv.fr/volet-echange-de-documents-de-sante">Health Document Exchange</a> specifications.

**Logical model**

The logical model associated with the `METADATA.XML` file can be viewed <a href="StructureDefinition-pdlgc-metadata.html">here</a>

**Example of a `METADATA.XML` of an XDM archive**

Many examples of `METADATA.XML` files are available on the ANS GitHub repository <a href="https://github.com/ansforge/interop-exemples-xdm">interop-exemples-xdm</a>.
