# Protein Lookup

* URL: https://rest.uniprot.org/uniprotkb/<uniprot_id>.json
* Method: GET
* Documentation

## Protein history (to get entry version for the given sequence version)
* URL: https://rest.uniprot.org/unisave/<uniprot_id>
* Method: GET
* Response is JSON with a list of versions with "sequenceVersion" to match the given version and "entryVersion" to retrieve the sequence using the [following](https://github.com/glygener/glygen-array-backend/wiki/)

## Protein Sequence by version

* URL: https://rest.uniprot.org/uniprotkb/<uniprot_id>.fasta?version=<version>
* Method: GET
* Response: FASTA sequence