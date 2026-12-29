# IFCc (IFC Central File)

**Version number:** 1.0

**Extension:** ifcc

**MIME/Media Type:** application/vnd.ifcc+zip, named in the specification. IANA registration applied for on 29 December 2026, not yet confirmed.

**Format type:** Aggregate

**Description**

IFCc is an open, ZIP-based container format for a federated building information model (BIM) project. Version 1.0 of the specification was published in December 2026.

A file can hold the IFC models of each discipline, the IDS and clash tests they were checked against, the results in JSON, issues in BCF, and reports as PDF, XLSX or CSV. ifcc.json lists the contents with the size and SHA-256 of each file. README.txt explains the file in plain text. A file without its IFC models is valid: ifcc.json then identifies them by SHA-256.

A password-locked variant with the same extension is a ZIP holding one AES-256 encrypted entry, project.ifcc. It does not match the signature below.

IFCc is not a buildingSMART standard.

**Vendor:** Madars Siksna, IFC Checker, https://ifcchecker.com

**Signature**

BOF, offset 0:

`504B0304{26}6D696D65747970656170706C69636174696F6E2F766E642E696663632B7A6970`

Container signature (ZIP): the file `mimetype` holds `application/vnd.ifcc+zip` from offset 0.

**Links:** https://github.com/madsik/ifcc/blob/main/SPEC.md

**Credit:** Madars Siksna, IFC Checker
