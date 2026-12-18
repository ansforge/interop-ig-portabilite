This profile continues the work of the Health Document Exchange profile (EDS, Échanges de Documents de Santé), building on transaction ITI-32 and the XDM archive structure defined by IHE. It does, however, extend the usages on two essential points to meet the constraints of LGC data portability.

**A Portability umbrella archive and the introduction of Transverse data**

Unlike the Health Document Exchange profile, which handles the record of a single patient in a single ZIP file, LGC portability requires transporting the records of several patients in a single operation. To this end, this profile defines a Portability umbrella archive, outside the XDM profile, which encapsulates a collection of archives:

- one XDM archive per exported patient, compliant with the IHE XDM profile and able to be integrated in isolation by the receiving system without dependency on the other archives of the collection;
- one transverse data archive, grouping the data that do not belong to an individual patient record (calendar, activity traces, management data, etc.).

The umbrella archive carries at its root a `MANIFEST.XML`, distinct from the `METADATA.XML` files present in each patient XDM archive. The `MANIFEST.XML` describes the collection as a whole (number of records, volume, overall integrity) and is the entry point for automated processing of the archive by the receiving system.

**An unconstrained transport mode**

Unlike the EDS profile, this profile does not restrict the transport mode of the umbrella archive. Several modalities are allowed, at the discretion of the actors and in compliance with the security requirements of the reference document (encryption, traceability, HDS hosting):

- availability through an encrypted download interface;
- transfer via a secure file exchange platform;
- encrypted physical medium, on an exceptional and derogatory basis (volume greater than 500 GB).

The choice of transport mode does not modify the structure of the Portability umbrella archive, nor the content of the patient XDM archives. The specifications defined in this profile apply independently of the channel chosen.
