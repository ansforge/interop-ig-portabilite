**File encoding format**

The file encoding format must be `UTF-8`.

**Naming format for files and directories of submission sets (`SUBSET`) in XDM archives**

The names of directories and files included in the Patient XDM archive must comply with the ISO 9660 level 1 standard, as defined in the IHE_XDM profile: 

- **8.3 format**: 8 characters maximum for file and directory names, 3 characters for file extensions;
- **restricted characters**: uppercase letters, digits and the underscore character (typographic sign "_").

To comply with this format, the names of files and directories of multi-file documents may differ from their original names. For example, `CR_SER01.XML` would have as original name `Compte-rendu de sérologie du 10 mai 2013.xml`. The sending system must then ensure the transcoding and traceability between the original name of the directories and files and their ISO 9660 level 1 compliant name, when they are copied into IHE_XDM. 
This traceability is achieved by using the XDS metadata `typeCodeDisplayName` to record the original name.

<br>

**Naming format for files in the `PDF` directory of XDM archives**

As the PDF documents in this directory are intended for human reading, they MUST comply with the following naming convention, in order to facilitate the identification of health documents: `<date de l’acte>_<type document>_<NOM>_<prenom>_<numéro de dossier>.pdf`
All fields are mandatory except the `<numéro de dossier>` field, which is optional.

Where: 

- `<date de l’acte>`: date on which the act was performed (YYYYMMDD). Corresponds to the XDS metadata `serviceStartTime` of the equivalent structured document; 
- `<type document>`: XDS metadata `typeCodeDisplayName` of the equivalent structured document. For better readability of the PDF name, this label must be truncated to 40 characters if its length exceeds that;
- `<NOM>`: the user's birth name in uppercase, if available. Otherwise, use the usual name;  
- `<prenom>`: the user's first name;
- `<numéro de dossier>`: identification number specific to the sender and shared with the recipient. For laboratory test reports, it corresponds to the registration number of the initial prescription received by the main laboratory;
- "_": underscore character (ASCII - decimal 95).


**Naming format for files and directories of the portability archive, outside XDM archives**

Outside the directories and files of the Patient XDM archive, the names of directories and files are not subject to the 8.3 format.

<br>

**Naming conventions**

The name of the portability archive must comply with the format `<PA><AAAAMMJJThhmmss>.ZIP`, where: 

- PA = prefix "Portabilité Archive";
- AAAAMMJJThhmmss = timestamp, with AAAA = year, MM = month, JJ = day, T = "T" (date and time separator), hh = hour, mm = minutes, ss = seconds.

The names of directories and ZIP sub-archives must comply with the following format: 

- `DOCUMENTATION/`: export documentation allowing the receiving vendor to interpret and integrate the data;
- `TRANSVERSE.ZIP`: archive containing the transverse data (logs, accounting, calendar, etc.);
- `TRANSVERSE/`: directory containing the transverse data (logs, accounting, calendar, etc.);
- `PATNNNNN.ZIP`: contains the data of one patient and complies with the IHE_XDM profile, where "NNNNN" is incremented starting from 00001. Example: `PAT00183.ZIP`;
- `PDF`: sub-directory of the patient archive containing the PDF/A-1 documents intended for human consultation;
- `IHE_XDM` and `SUBSET01`: sub-directories of the XDM archive containing the documents of one patient.
