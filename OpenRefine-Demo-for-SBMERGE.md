OpenRefine Demo for SBMERGE

Download OpenRefine [here](https://openrefine.org/download.html).
[Library Carpentry](https://librarycarpentry.org/lc-open-refine/) has a great OpenRefine primer with practice exercises.
GitHub for[ Refining Catalog Data](https://github.com/aglerum/refining_catalog_data) presented in 2019
GitHub for [mqcs_sbmerge](https://github.com/aglerum/mqcs_sbmerge) (currently empty)

Process Overview
1. Get data from Alma.
    1. Create a set in Alma.
    1. Filter your set using an indication rule.
    1. Export your bib records using the “Export Bibliographic Records” job.
        1. Export as Binary or XML
1. Parse your bibliographic records to locate fields containing $5.
    1. Use Python, XSLT, Excel, or MarcEdit to parse fields containing 
        1. If you export bibs as XML, you can send to Alex or Annie and they will parse for you
1. Analyze the data to identify local fields and general fields.
    1. Look at the data in terms of individual fields (500 fields, 501 fields, etc.)
        1. Flag as general, local, or mixed
    1. Look at the data in terms of entire records and identify bib candidates that can be overlaid
        1. Look for duplicate fields or near-match duplicates.
1. Overlay entire bibs with bibs from OCLC and/or strip  as necessary
    1. If near-match or duplicate fields, then overlay. Otherwise, strip the $5.
1. Flip local data to local extension fields