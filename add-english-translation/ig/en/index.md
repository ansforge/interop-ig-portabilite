# Accueil - Portabilité des Données LGC v0.1.0-ballot

## Accueil

 
This page includes translations from the original source language in which the guide was authored. Information on these translations and instructions on how to provide feedback on the translations can be found [here](translationinfo.md). 

 **PDLGC Implementation Guide - Data portability for Practice Management Software**
 This guide defines the functional and technical specifications for the portability of health data between practice management software vendors, in accordance with Article L.1470-5-1 of the French Public Health Code. 

### Introduction

Data portability for practice management software (LGC) ensures that changing software vendor is no longer an obstacle to professional practice or to continuity of care. It is based on the obligation to transfer health data between digital service vendors, as introduced by Article L.1470-5-1 of the French Public Health Code ([Article 55 of Law No. 2026-403 of 26 May 2026 on the simplification of economic life](https://www.legifrance.gouv.fr/jorf/article_jo/JORFARTI000054131648)).

This implementation guide translates into functional and technical specifications the requirements of the **Security, Interoperability and Ethics Framework for the Portability of LGC Data**, drawn up by the ANS and approved by order of the minister responsible for health.

### Structure of the implementation guide

**Business context**
 The business context, defined on this page, presents the [use cases](#contexte-metier-cas-usage), the [definitions](#contexte-metier-definitions), the [legal framework](#contexte-metier-cadre-juridique) and the [organization of collaborative processes](#contexte-metier-orga-processus). 

**Specifications**
 This section presents the functional and technical specifications associated with each collaborative process.
 The [functional study](specs-main-flux-export-archive-portabilite.md#etude-fonctionnelle) presents in particular the actors, a definition of the collaborative process and a model of the portability archive.
 The [technical specifications](specs-main-flux-export-archive-portabilite.md#specs-techniques) describe the portability archive export flow and its positioning relative to other profiles, as well as the formats of the exchanged documents.
 The [structure of the portability archive](specs-main-structure-archive.md) describes the folder tree, the writing conventions, and the content of the various archive management files 

**Conformance resources**
 The [Conformance resources](artifacts.md) section lists the various artifacts supporting the functional and technical specifications 

**Annexes**
 This section links to the annexes on security, downloads, and any other documentation useful to this profile 

### Scenarios and use cases

Cette section décrit trois scénarios et plusieurs cas d'usage (non exclusifs) d'utilisation de la Portabilité extraits du **Référentiel de sécurité, d'interopérabilité et d'éthique relatif à la portabilité des données des LGC**.

| | | |
| :--- | :--- | :--- |
| Export massif | Intégralité de la patientèle | Changement de LGC, départ à la retraite, etc. |
| Export ciblé | Sous-ensemble de la patientèle | Départ d'un praticien, réquisition judiciaire ciblée, etc. |
| Export unitaire | Dossier d'un patient | Droit du patient, transfert à un confrère, etc. |

#### Scénario 1 : Export massif

Dans ce contexte, l'intégralité de la patientèle est transférée d'un LGC émetteur vers un LGC destinataire.

**Cas d'usage 1.1 - Changement de LGC** : Un médecin généraliste exerçant en cabinet libéral décide de changer de logiciel de gestion de cabinet. Son contrat avec l'éditeur émetteur prend fin et il souhaite migrer l'intégralité de sa patientèle vers le nouveau logiciel.

**Cas d'usage 1.2 - Départ à la retraite** : Un médecin part à la retraite. Il doit transmettre les dossiers de ses patients à un confrère repreneur qui n'utilise pas le même LGC.

**Cas d'usage 1.3 - Fusion ou réorganisation de structures** : Deux structures de soins, utilisant deux LGC différents, fusionnent ou mutualisent leur activité. L'ensemble des données des patients doit être géré dans un unique système d'information.

**Cas d'usage 1.4 - Export d'archivage** : Un professionnel ou une structure cesse l'utilisation d'un LGC sans migration immédiate vers un autre logiciel. Les données sont exportées afin d'assurer leur conservation et leur disponibilité pour répondre aux obligations réglementaires ou aux besoins ultérieurs de continuité des soins.

#### Scénario 2 : Export ciblé

Dans ce contexte, une sélection de la patientièle est transférée d'un LGC émetteur vers un LGC destinataire. La sélection peut correspondre à un filtre par professionnel de santé ou par période.

**Cas d'usage 2.1 - Scission d'une structure collective** : Un praticien quitte une maison de santé pluriprofessionnelle (MSP) pour s'installer en cabinet individuel. Il souhaite récupérer les dossiers de ses patients.

**Cas d'usage 2.2 - Cessation d'activité d'une structure** : Un centre de santé ou un cabinet de groupe cesse son activité. Les dossiers des patients doivent être transférés vers plusieurs professionnels ou structures assurant la continuité des soins.

**Cas d'usage 2.3 - Réorganisation interne d'une structure** : Une structure répartit son activité entre plusieurs sites ou plusieurs équipes médicales. Une partie des dossiers doit être transférée vers un autre LGC.

**Cas d'usage 2.4 - Réquisition judiciaire ciblée** : Dans le cadre d'une procédure judiciaire ou d'une expertise, une autorité compétente demande la communication d'un ensemble déterminé de dossiers répondant à des critères précis (patients, période, activité, etc.). Le professionnel de santé doit pouvoir réaliser un export sélectif des données concernées, dans le respect des exigences de sécurité, de traçabilité et de confidentialité.

#### Scénario 3 : Export unitaire

Dans ce contexte, seul un dossier patient est transféré d'un LGC émetteur vers un LGC destinataire.

**Cas d'usage 3.1 - Exercice du droit du patient** : Un patient demande la communication ou la portabilité de son dossier médical. Le professionnel de santé doit être en mesure de produire un export individuel des données le concernant dans un format exploitable et lisible.

**Cas d'usage 3.2 - Transfert à un confrère** : Un patient change de médecin traitant ou est orienté vers un autre professionnel de santé. Le dossier patient est transmis afin d'assurer la continuité des soins.

**Cas d'usage 3.3 - Demande d'un ayant droit ou d'un représentant légal** : Lorsqu'un ayant droit, un tuteur ou un représentant légal exerce les droits prévus par les dispositions légales applicables, le dossier du patient concerné peut faire l'objet d'un export unitaire.

**Cas d'usage 3.4 - Réquisition judiciaire** : Dans le cadre d'une procédure judiciaire, une autorité habilitée ou un expert désigné demande la transmission du dossier médical d'un patient. Le professionnel de santé doit pouvoir réaliser un export des données concernées, dans le respect des exigences de sécurité, de traçabilité et de confidentialité.

### Legal framework

The regulatory framework applicable to LGC data portability is detailed in the **Security, Interoperability and Ethics Framework for the Portability of LGC Data**. This implementation guide does not reproduce these elements and refers to the framework for any question relating to legal obligations and the responsibilities of the actors.

### Definitions

**Périmètre pivot** : Ensemble minimal, obligatoire et structuré de données de santé (administratives et médicales) dont le médecin est responsable de traitement et dont le transfert est encadré par le **Référentiel de sécurité, d'interopérabilité et d'éthique relatif à la portabilité des données des LGC** et les textes d’application de **l’article L.1470-5-1 du code de la santé publique**.

**Format opposable** : format imposé pour certaines données du périmètre pivot à la date d’entrée en vigueur.

**Donnée Structurée** : Donnée codifiée et organisée selon une syntaxe et une sémantique normalisées, garantissant une interprétation identique par l'émetteur et le récepteur.

**Données négatives et données non renseignées** : Une **donnée négative** est une donnée saisie explicitement pour attester de l'absence d'un élément clinique (ex. : absence confirmée d'allergie). Elle se distingue d'une **donnée non renseignée**, qui traduit l'absence de saisie dans le logiciel, sans qu'aucune conclusion clinique ne puisse en être tirée. Cette distinction doit être préservée dans l'export et explicitée dans la documentation d'export.

**Données transverses** : données produites ou gérées par le LGC qui ne sont pas rattachées à un dossier patient déterminé, mais qui sont associées à l'activité du professionnel de santé, du cabinet ou de la structure de soins. Elles contribuent au fonctionnement et à l'organisation de l'activité sans constituer des données médicales propres à un patient. Les données transverses peuvent être incluses ou exclues du périmètre d'export selon le contexte d'usage, conformément aux règles définies par le **Référentiel de sécurité, d'interopérabilité et d'éthique relatif à la portabilité des données des LGC**.

### Organization of collaborative processes

Le domaine "Export de données de santé" comprend les différents volets permettant un échange de données de santé s'appuyant sur le profil IHE_XDM.

Organisation des processus collaboratifs d'export de données de santé


Le processus collaboratif d'**échanges de document de Santé via MS Santé** est relatif à l'échange d'un ou plusieurs documents de santé concernant un même patient entre un système initiateur et un système cible. Les documents sont transmis sous la forme d'une archive XDM, accompagnés de leurs métadonnées, au moyen d'une messagerie sécurisée de santé (MS Santé). Ce processus fait l'objet de spécifications dédiées.

Le périmètre du présent guide d'implémentation couvre le processus collaboratif d'**export d'archive de Portabilité**.

### Dependencies







### Intellectual property

This publication includes IP covered under the following statements.

* ISO maintains the copyright on the country codes, and controls its use carefully. For further details see the ISO 3166 web page: [https://www.iso.org/iso-3166-country-codes.html](https://www.iso.org/iso-3166-country-codes.html)

* [ISO 3166-1 Codes for the representation of names of countries and their subdivisions — Part 1: Country code](http://terminology.hl7.org/6.4.0/CodeSystem-ISO3166Part1.html): [CS_PDLGC_ArchiveType](CodeSystem-cs-pdlgc-archive-type.md), [CS_PDLGC_ExportStatus](CodeSystem-cs-pdlgc-export-status.md)... Show 46 more, [CS_PDLGC_ExportType](CodeSystem-cs-pdlgc-export-type.md), [CS_PDLGC_TelecomType](CodeSystem-cs-pdlgc-telecom-type.md), [CS_XDM_AssociationType](CodeSystem-cs-xdm-association-type.md), [JDVTypeCodeEtenduPortabilite](ValueSet-JDV-TypeCode-Etendu-Portabilite.md), [PDLGC](index.md), [PDLGCArchivePatient](StructureDefinition-pdlgcArchivePatient.md), [PDLGCArchivePortabilite](StructureDefinition-pdlgcArchivePortabilite.md), [PDLGCArchiveTransverse](StructureDefinition-pdlgcArchiveTransverse.md), [PDLGCAuthor](StructureDefinition-pdlgcAuthor.md), [PDLGCContactPortabilite](StructureDefinition-pdlgcContactPortabilite.md), [PDLGCDocumentation](StructureDefinition-pdlgcDocumentation.md), [PDLGCIndex](StructureDefinition-pdlgcIndex.md), [PDLGCManifest](StructureDefinition-pdlgcManifest.md), [PDLGCMetadata](StructureDefinition-pdlgcMetadata.md), [PDLGCReadme](StructureDefinition-pdlgcReadme.md), [PDLGCSoftwareVendor](StructureDefinition-pdlgcSoftwareVendor.md), [PDLGC_Demandeur](ActorDefinition-PDLGC-Demandeur.md), [PDLGC_Destinataire](ActorDefinition-PDLGC-Destinataire.md), [PDLGC_SystemeEmetteur](ActorDefinition-PDLGC-Systeme-Emetteur.md), [PDLGC_Systeme_Destinataire](ActorDefinition-PDLGC-Systeme-Destinataire.md), [PSIdNat](StructureDefinition-psIdNat.md), [PatId](StructureDefinition-patId.md), [StructIdNat](StructureDefinition-structIdNat.md), [SystIdNat](StructureDefinition-systIdNat.md), [VS_PDLGC_ArchiveType](ValueSet-vs-pdlgc-archive-type.md), [VS_PDLGC_ExportStatus](ValueSet-vs-pdlgc-export-status.md), [VS_PDLGC_ExportType](ValueSet-vs-pdlgc-export-type.md), [VS_PDLGC_TelecomType](ValueSet-vs-pdlgc-telecom-type.md), [VS_XDM_AssociationType](ValueSet-vs-association-type.md), [XDMActorPS](StructureDefinition-xdmActorPs.md), [XDMActorPatient](StructureDefinition-xdmActorPatient.md), [XDMActorSystem](StructureDefinition-xdmActorSystem.md), [XDMActorXDSCore](StructureDefinition-xdmActorXdsCore.md), [XDMArchive](StructureDefinition-xdmArchive.md), [XDMAssociation](StructureDefinition-xdmAssociation.md), [XDMAuthor](StructureDefinition-xdmAuthor.md), [XDMAuthorDocumentEntry](StructureDefinition-xdmAuthorDocumentEntry.md), [XDMAuthorInstitution](StructureDefinition-xdmAuthorInstitution.md), [XDMAuthorSubmissionSet](StructureDefinition-xdmAuthorSubmissionSet.md), [XDMCode](StructureDefinition-xdmCode.md), [XDMDocumentEntry](StructureDefinition-xdmDocumentEntry.md), [XDMPatientId](StructureDefinition-xdmPatientId.md), [XDMReferenceId](StructureDefinition-xdmreferenceId.md), [XDMSourcePatientId](StructureDefinition-xdmSourcePatientId.md), [XDMSourcePatientInfo](StructureDefinition-xdmSourcePatientInfo.md) and [XDMSubmissionSet](StructureDefinition-xdmSubmissionSet.md)


