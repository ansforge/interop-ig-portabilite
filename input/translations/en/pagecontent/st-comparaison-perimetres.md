| Criterion | <a href="https://profiles.ihe.net/ITI/TF/Volume2/ITI-32.html#3.32">IHE XDM (ITI-32)</a> | <a href="https://esante.gouv.fr/volet-echange-de-documents-de-sante">EDS profile (CI-SIS)</a> | LGC Portability profile |
| ----- | ----- | ----- | ----- |
| **Patient scope** | 1 to n patient(s) per ZIP archive.<br> 1 single patient per submission set | 1 patient per ZIP archive | Multi-patient collection (1 XDM ZIP archive per patient) + transverse data (dedicated ZIP archive) |
| **Archive structure** | `INDEX.HTM` + `README.TXT`+ `IHE_XDM/` directory containing 1 to n `SUBSETnn/`.<br> Each `SUBSETnn/` directory stores 1 `METADATA.XML` + documents| Compliant with IHE_XDM.<br>Mandatory encapsulation of the XDM structure in an `IHE_XDM.ZIP` archive.<br>Limited to a single `SUBSET01/` | Umbrella archive `PAAAAAMMJJThhmmss.ZIP` (outside the IHE_XDM profile) encapsulating 1 `MANIFEST.XML`, 1 `README.TXT`, Patient XDM archives, one transverse data archive and a documentation directory|
| **Global control file** | Not provided | Not provided | `MANIFEST.XML` at the root of the Portability archive|
| **Document metadata** | `METADATA.XML` per `SUBSET` | `METADATA.XML` per `SUBSET` | `METADATA.XML` per `SUBSET` for Patient data |
| **Transverse data** | Allowed but not covered by the profile | Not provided | Dedicated `TRANSVERSE` archive (calendar, traces, management, etc.) included in the portability archive. |
| **Transport mode** | CD-R, USB, ZIP by messaging | ZIP by secure health messaging (MSSanté) only | Secure download, HDS platform, encrypted physical medium |
| **Initiating actor** | Portable Media Creator | Portable Media Creator | Sending system |
| **Receiving actor** | Portable Media Importer | Portable Media Importer | Receiving provider or natural person in the case of direct consultation (healthcare professional, patient, etc.) |
| **Application response** | Optional (messaging only) | Optional | Not covered by this profile |
| **Digital signature** | Optional | Required for assignment to the DMP | Required to attest to the accountability of the archive |
