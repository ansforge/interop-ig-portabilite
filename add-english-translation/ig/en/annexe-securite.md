# Sécurité - Portabilité des Données LGC v0.1.0-ballot

## Sécurité

 
This page includes translations from the original source language in which the guide was authored. Information on these translations and instructions on how to provide feedback on the translations can be found [here](translationinfo.md). 

This chapter presents the security provisions local to this profile that can help meet the security requirements of a health information system implementing this profile.

The provisions presented in this section correspond to the interoperability dimension of broader security provisions aimed at meeting the security requirements of a target system.

They may be adapted if all or part of the following justifies it:

* The applicable regulations: GDPR, Cyber Resilience Act, PGSSI-S, NIS2, etc.;
* The risk analysis carried out on the target system.

Systems must also comply with the security requirements detailed in the **Security, Interoperability and Ethics Framework for LGC Data Portability**.

### Confidentiality

The data conveyed under this profile is personal data containing, in particular, sensitive medical data that must be protected.

Accordingly, the exported data must:

* Be stored before transfer in a secure environment compliant with the HDS framework;
* Be encrypted using state-of-the-art protocols and algorithms *;
* Be made accessible only to the persons concerned through the implementation of strong authentication.

* ANSSI provides the General Security Framework (RGS) and the guide to cryptographic mechanisms, which specify the framework to follow (secure encryption protocols and algorithms).

### Accountability and Integrity

Accountability for the deposit of the documents is achieved through an electronic signature of the XAdES type using a signing certificate issued by the IGC Santé operated by the Agence du Numérique en Santé, in accordance with the ANS "Probative value of health documents" framework. This signature is contained in the `SIGN.XML` document at the root of the portability archive.

The signature covers the list of the Patient and Transverse archives included in the portability archive. The signed elements are all the hashes of the archives, referenced by their identifier, associated with the identifier of the `MANIFEST.XML` of the portability archive.

During the "Portability Archive Export" transaction, the target system verifies the signature and validates that the certificate used for the signature is a certificate issued by the IGC Santé. This certificate must correspond to the vendor, as presented in the "author" data of the manifest of the portability archive.

The document containing the signature of the submission set is an XML document with which metadata enabling its indexing are associated.

Implementation note: the IGC Santé is not currently on the ANSSI trusted list established under Regulation (EU) No 910/2014. The signatures thus produced are recognized and enforceable within the French digital health ecosystem; however, general-public verification tools (PDF readers, browsers, office suites) may, by default, not recognize the signing certificate. Target systems implementing this profile shall integrate verification of this signature into their chain of trust or inform users accordingly.

The integrity check can be provided by the same mechanism as the one used for accountability (electronic signature of the XAdES type using a signing certificate issued by the IGC Santé, in accordance with the ANS "Probative value of health documents" framework.

### Traceability

The target system must be able to provide, for each execution of the "Portability Archive Export" transaction, a trace attesting to the course of the operation. This trace includes at least: the date and time of the export request, the identity of the requester (professional or system), the identifier of the exported archive, and the outcome of the export (success or incident). In case of an incident, the trace specifies the nature of the anomaly encountered (signature failure, archive access error, transmission interruption, etc.).

This trace is retained in accordance with the logging policy of the target system and may be produced in support of any subsequent verification.

