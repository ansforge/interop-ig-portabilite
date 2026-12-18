The collaborative process "Portability Archive Export" covers all situations in which a healthcare professional or a patient exercises the right to data portability with an LGC software vendor.

Whatever the use case, the process relies on a single flow for producing and making available a portability archive. The type of export (single, targeted or mass) does not change the nature of this transaction; it only determines the scope of the data included in the produced archive and certain additional constraints (refer to the requirements of the **Security, Interoperability and Ethics Framework for LGC Data Portability** for more information).

##### Pre-conditions

The healthcare professional, as the requester of the export, must beforehand:

- Be authorized to initiate the request, in compliance with the access rights management rules specific to the software;
- Be able to specify the desired scope of the export (an identified patient record, a set of patients according to a selection criterion, or the entire patient base);
- Have, where applicable, the contact details of the recipient vendor or system.

The sending system, as the producer of the archive, must beforehand:

- Have a mechanism to receive and timestamp the request;
- Have the technical means to generate the archive in accordance with the structure of the portability archive defined in this guide;
- Have an identified and reachable Portability Contact.

##### Description of actions

The diagram below illustrates the functional context of the `ExportArchivePortabilite` transaction. 
<br>

<style>
  figure svg {
    max-width: 100%;
    height: auto !important;
  }
</style>

<figure style="text-align:center;">
{% include sf-activity-pdlgc-export-archive-portabilite.svg %}
    <figcaption> 
        Activity diagram of the collaborative process "Portability Archive Export"
    </figcaption>
</figure>

<br>

Note that the ways of using the archive (import into a system or direct consultation) are presented for context only and are outside the scope of these specifications. Only the transaction for producing and making available the portability archive is specified by this implementation guide.

<br>

| Action                                       | Description                                                                                                                                                                                                              |
|:---------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Initiate the export request                  | The healthcare professional makes a data export request, specifying the desired scope (single, targeted or mass). This request is made either on their own initiative or at the patient's initiative. |
| Produce the archive                          | The sending LGC generates the portability archive compliant with this profile.                                                                                                                                           |
| Make the archive available                   | The sending LGC makes the archive available to the requester or to the receiving LGC in a secure manner (encrypted link, HDS transfer platform or, failing that, physical media).                                        |
| Verify completeness and integrity            | The recipient of the archive ensures that all the expected data has been correctly transmitted.                                                                                                                          |
| Integrate the data / open the archive        | If the recipient is a system, it uses the received data by integrating it. If the recipient is a person, they download/open the archive.                                                                                 |
| Make the data available / view the data      | If the recipient is a system, it makes the data available to the software user. If the recipient is a person, they directly view the data.                                                                               |

<br>

##### Constraints

The detailed rules governing export operations (scope of mandatory data, delivery deadlines, conditions of free-of-charge provision, handling of special cases, etc.) are defined in the **Security, Interoperability and Ethics Framework for LGC Data Portability**, enforceable by order of the Minister responsible for Health.

This implementation guide does not repeat these constraints and refers to the framework for any question relating to the obligations of result incumbent on the sending vendor and the receiving vendor. The specifications of this guide deal exclusively with the technical aspects of interoperability: structure of the portability archive, interchange formats, metadata and integrity mechanisms.
