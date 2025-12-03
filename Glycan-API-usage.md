
## GlyTouCan

### For registering new glycans
   * URL: [https://api.glytoucan.org/glycan/register](https://api.glytoucan.org/glycan/register)
   * Method: POST
   * Authentication: `Authorization: Basic <userId>:<apiKey>` see application.yml file for these variables
   * Payload: 
`{ "sequence": <wurcs_sequence> }`
   * Response:
```
{
   "timestamp" : <timestamp>,
   "status" : <status>,
   "error" : <error>,
   "message" : <glytoucan_id or hash>,
   "path" : <path>
}
```
   * Documentation for the registration is [here.](https://api.glytoucan.org/swagger-ui.html#!/glycan-register-controller/registerUsingPOST)
   * We are using glygenarray.api@gmail.com account for registration and send WURCS sequence for the glycan.

## GlyCosmos
### Retrieve accession number (GlyTouCan ID) for a glycan (with WURCS sequence)
   * URL: https://api.glycosmos.org/sparqlist/wurcs2gtcids?wurcs=
   * Method: GET
   * Response:
```
[{ 
   "id" : <accession_number>,
   "wurcs" : <wurcs_sequence>,
   "message: <error_message>
}]
```
   * Documentation is [here](https://doc.glycosmos.org/api/glytoucan).
### Retrieve glycan with the given accession number (GlyTouCan ID)
   * URL: https://sparqlist.glycosmos.org/sparqlist/api/gtc_wurcs_by_accession?accNum=
   * Method: GET
   * Response:
```
[ 
   {
     "AccessionNumber" : <accession_number>,
     "HashKey" : <hash_key>,
     "NormalizedWurcs" : <wurcs_sequence>
]
```
   * Could not locate the current documentation. 
   * [This](https://sparqlist.beta.glytoucan.org/sparqlist/gtc_wurcs_by_accession) might be the documentation but it is not the same URL (beta)
   * We use this service when we cannot get GlycanObject for a glycan with GlycoCT but the glycan has a GlyTouCan ID. In this case we try the get the WURCS sequence using the API and use WURCS parser to get GlycanObject. There is also a web service [getGlycanFromGlytoucan](https://glygen.ccrc.uga.edu/ggarray/api/swagger-ui/index.html#/glygen-array-controller/getGlycanFromGlytoucan) that uses this API.
### Validation
  * URL: https://api.glycosmos.org/wurcsframework/wurcsvalidator/1.0.1/
  * WURCS sequence as a URL parameter (encoded)
  * Method: GET
  * Response:
```
{
  "m_sInputString" : <input_sequence>,
  "m_sStandardString" : <standard_sequence>,
  "m_mapTypeToReports" : { 
      "WARNING": [],
      "ERROR" : [
        {
          "strMessage: <message>,
          "exception" : {
              "m_strInput" : <input>,
              "m_strMessage" : <message>
           }
        }
      ]
   }
}
```
               
  * Documentation of the latest version is [here](https://api.glycosmos.org/wurcsframework/)
  * We are using the initial release version.
  * _**Need to update to the latest!**_
### Get Image
   * URL: https://api.glycosmos.org/wurcs2image/latest/png/binary/ 
   * By appending the GlyTouCan ID to the URL
   * Method: GET
   * Documentation is [here](https://api.glycosmos.org/#glycan-image-api)
### Check Status for a registered glycan 
   * URL: https://sparqlist.glycosmos.org/sparqlist/api/check_batch_processing_by_hashkey?hashKey=
   * hashKey is the hash returned for a glycan after submitting for registration
   * Method: GET
   * Response: 
```
[
   { 
      "batch_p" : "AccessionNumber",
      "batch_value" : <url_with_accession_number> 
   }
]
```
## GlycoNAVI
### Retrieve accession number (GlyTouCan ID) for a glycan (with WURCS sequence)
   * This is a fall back API if GlyCosmos API fails
   * URL: https://sparqlist.glyconavi.org/api/WURCS2GlyTouCan?WURCS=
   * Method: GET
   * Documentation is [here](https://sparqlist.glyconavi.org/WURCS2GlyTouCan).
   * Response: 
```
[{ 
   "GlyTouCan" : <accession_number>,
   "WURCS" : <wurcs_sequence>,
   "message: <error_message>
}]
```

## Web Service(s) that use one/more of these APIs

* GlyTableMaker 
  * api/data/addglycan. ([see](https://github.com/glygener/glygen-array-backend/wiki/Glycan-Registration-Workflow)) 
  * api/data/addglycanfromlist ([see](https://github.com/glygener/glygen-array-backend/wiki/Glycan-Registration-Workflow)) 
  * api/data/addglycanfromfile ([see](https://github.com/glygener/glygen-array-backend/wiki/Glycan-Registration-Workflow)) 
  * api/util/getcartoon (uses [retrieveGlycan](https://github.com/glygener/glygen-array-backend/wiki/Glycan-API-usage#retrieve-glycan-with-the-given-accession-number-glytoucan-id) as necessary)

## Projects(Classes) that use one/more of these APIs

* [GlytoucanUtil.java](https://github.com/glyspace/glyTableMaker-backend/blob/main/src/main/java/org/glygen/tablemaker/util/GlytoucanUtil.java) in GlyTableMaker
* [Scheduled task](https://github.com/glyspace/glyTableMaker-backend/blob/main/src/main/java/org/glygen/tablemaker/service/ScheduledTasksService.java) in GlyTableMaker to see if the glycans submitted to GlyTouCan has been registered and assigned a GlyTouCan accession number
  
* [GlytoucanUtil.java](https://github.com/glygener/glygen-array-backend/blob/main/glygen-array-app/src/main/java/org/glygen/array/util/GlytoucanUtil.java) in glygen-array-backend
  * validateURL needs to be updated to use the latest version (1.0.1 -> 1.2.13)
  * glycanURL needs to be updated to a valid URL (https://sparqlist.beta.glytoucan.org/sparqlist/gtc_wurcs_by_accession) after confirming if this is the latest API
* [GlytoucanUtil.java](https://github.com/glygener/gws2xlsx/blob/main/src/main/java/org/glygen/gws2xlsx/util/GlytoucanUtil.java) in gws2xlsx
  * validateURL needs to be updated to use the latest version (1.0.1 -> 1.2.13)
  * glycanURL needs to be updated to a valid URL (https://sparqlist.beta.glytoucan.org/sparqlist/gtc_wurcs_by_accession) after confirming if this is the latest API
* [GlyTouCanApiClient.java](https://github.com/ReneRanzinger/glytoucan.registry.client/blob/main/src/main/java/org/grits/toolbox/glytoucan/registry/client/ws/GlyTouCanApiClient.java) in glytoucan.registry.client
  * GLYCAN_URL needs to be updated to a valid URL (https://sparqlist.beta.glytoucan.org/sparqlist/gtc_wurcs_by_accession) after confirming if this is the latest API
  * GET_ACCESSION_FOR_WURCS_URL is using glycosmos.org instead of glyconavi API, needs to be updated
