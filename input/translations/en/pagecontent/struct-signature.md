The `SIGN.XML` file, located at the root of the portability archive, contains the electronic signature of the archive in XAdES format. It guarantees the integrity of all the files making up the archive and makes it possible to verify the identity of the signatory as well as the accountability for the production of the archive. Files intended for documentation purposes (README, technical documentation, schemas, examples, etc.) are not covered by the electronic signature.

The file is intended to be processed automatically by the recipient system when the archive is imported.

The `SIGN.XML` notably contains:

- the references to the signed files;
- the cryptographic hashes of the referenced files;
- the signature value;
- the electronic certificate used for the signature;
- the XAdES properties required to validate the signature.

Any modification of the archive content after it has been signed causes the electronic signature verification to fail.