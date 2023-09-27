# Purpose and Reading Guide

Parameterlisten is a system for administering and publishing versions of Stancode 1008. Stancode 1008 is a list of substances (parameters) used across systems to ensure common reference points for e.g. substances found in laborartory samples. The information is maintained via the administrative pages of Parameterlisten and is and is distributed both via a public page as well as by exposing a REST endpoint, where stakeholders can retrieve the list. Finally, the newest version of the list can be found at [DCE - Nationalt Center for Miljø og Energi](https://dce.au.dk/) on the following page: https://dce.au.dk/overvaagning/stancode/stancodelister/. This list is just a copy of the list retrieved from Parameterlisten during regular daily synchronisations.

Parameterlisten also offers the administering and publishing of rulesets. Rulesets are typically regulations for allowed substance content in samples in different usage scenarios. 

The REST API has predictable resource-oriented URLs, accepts form-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes, authentication, and verbs.

You can learn more about using the REST service via Swagger. You can find links to these below.

| Environment | Type | Endpoint | 
| ----------- | ---------------- |----| 
| UDV | REST | https://parameterlisten-api.udv.miljoeportal.dk/ |
| UDV | Swagger | https://parameterlisten-api.udv.miljoeportal.dk/swagger/ |
| UDV | Website | https://parameterlisten.udv.miljoeportal.dk/ |
| TEST | REST | https://parameterlisten-api.test.miljoeportal.dk/ |
| TEST | Swagger | https://parameterlisten-api.test.miljoeportal.dk/swagger/ |
| TEST | Website | https://parameterlisten.test.miljoeportal.dk/ |
| DEMO | REST | https://parameterlisten-api.demo.miljoeportal.dk/ |
| DEMO | Swagger | https://parameterlisten-api.demo.miljoeportal.dk/swagger/ |
| DEMO | Website | https://parameterlisten.demo.miljoeportal.dk/ |
| PROD | REST | https://parameterlisten-api.miljoeportal.dk/ |
| PROD | Swagger | https://parameterlisten-api.miljoeportal.dk/swagger/ |
| PROD | Website | https://parameterlisten.miljoeportal.dk/ |

The REST endpoint contains both public and private methods. The Private methods are only for internal use, but the public methods can be used by anyone and do not require authentication.

You can read about individual public methods directly on Swagger. Public methods are all named like here shown:
![image](https://github.com/danmarksmiljoeportal/parameterlisten/assets/33823923/4b1ff197-b6f2-4df1-9049-85a7692a6774)

