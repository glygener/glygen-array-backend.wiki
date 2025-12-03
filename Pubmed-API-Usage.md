# Getting Publications with PMID
* URL: `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esummary.fcgi?db=pubmed&retmode=xml&id=<pubmed_id>`
* Method: GET
* Response: XML 
* API documentation is [here](https://www.ncbi.nlm.nih.gov/books/NBK25500/#chapter1.Searching_a_Database)

# Getting publications with DOI
* URL: `https://doi.org/<DOI>`
* Method: GET
* Headers: Accept: application/vnd.citationstyles.csl+json
* Response: JSON

# Projects

## GlyTableMaker
* [PubmedUtil.java](https://github.com/glyspace/glyTableMaker-backend/blob/main/src/main/java/org/glygen/tablemaker/util/pubmed/PubmedUtil.java)
* [DOIUtil.java](https://github.com/glyspace/glyTableMaker-backend/blob/main/src/main/java/org/glygen/tablemaker/util/pubmed/DOIUtil.java)
* Web Services:
   * api/util/getpublication
   * api/dataset/updatedataset
