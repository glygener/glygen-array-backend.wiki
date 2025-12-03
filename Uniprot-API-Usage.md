# Protein Lookup

* URL: `https://rest.uniprot.org/uniprotkb/<uniprot_id>.json`
* Method: GET
* Documentation is [here](https://www.uniprot.org/api-documentation/uniprotkb)

## Protein history (to get entry version for the given sequence version)
* URL: `https://rest.uniprot.org/unisave/<uniprot_id>`
* Method: GET
* Response is JSON with a list of versions with "sequenceVersion" to match the given version and "entryVersion" to retrieve the sequence using "protein sequence by version" described below
* Documentation is [here](https://www.ebi.ac.uk/uniprot/unisave/app/#/help/help.html#RESTful-webservice)

## Protein Sequence by version

* URL: `https://rest.uniprot.org/uniprotkb/<uniprot_id>.fasta?version=<version>`
* Method: GET
* Response: FASTA sequence
* Documentation is [here](https://www.uniprot.org/api-documentation/uniprotkb)

## Projects

* GlyTableMaker
   * [UniprotUtil](https://github.com/glyspace/glyTableMaker-backend/blob/main/src/main/java/org/glygen/tablemaker/util/UniProtUtil.java)
   * Web Services:
       * api/util/getproteinfromuniprot/{uniprotid}
       * api/data/addglycoproteinfromfile
       * api/data/addglycoprotein
