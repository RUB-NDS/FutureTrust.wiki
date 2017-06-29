This section contains an additional analysis of SAML messages and provides the information about the signed and encrypted elements in these messages. It explicitly handles the SAML protocol in version 1.0 and 2.0.

The results of our analysis for the SAML protocol are summarized in Table 1. The detailed description for each country is given in the following sections.

| Country                                                 | Metadata       | Bindings                                                | Features  |
| :------------------------------------------------------ | :------------- | :------------------------------------------------------ | :-------- |
| [Austria](Austria-SAML-Detailed-Analysis)               |                | HTTP POST, Redirect and Artifact                        |           |
| [Belgium](Belgium-SAML-Detailed-Analysis)               |                |                                                         |           |
| [Bulgaria](Bulgaria-SAML-Detailed-Analysis)             |                |                                                         |           |
| [Croatia](Croatia-SAML-Detailed-Analysis)               |                |                                                         |           |
| [Cyprus](Cyprus-SAML-Detailed-Analysis)                 |                |                                                         |           |
| [Czech-Republic](Czech-Republic-SAML-Detailed-Analysis) |                |                                                         |           |
| [Denmark](Denmark-SAML-Detailed-Analysis)               | see eIDAS      | see eIDAS                                               | see eIDAS |
| [Estonia](Estonia-SAML-Detailed-Analysis)               |                |                                                         |           |
| [Finland](Finland-SAML-Detailed-Analysis)               | see eIDAS      | see eIDAS                                               | see eIDAS |
| [France](France-SAML-Detailed-Analysis)                 |                |                                                         |           |
| [Georgia](Georgia-SAML-Detailed-Analysis)               | see eIDAS      | see eIDAS                                               | see eIDAS |
| [Germany](Germany-SAML-Detailed-Analysis)               |                | HTTP Redirect                                           |           |
| [Greece](Greece-SAML-Detailed-Analysis)                 |                |                                                         |           |
| [Hungary](Hungary-SAML-Detailed-Analysis)               |                |                                                         |           |
| [Iceland](Iceland-SAML-Detailed-Analysis)               |                |                                                         |           |
| [Ireland](Ireland-SAML-Detailed-Analysis)               |                |                                                         |           |
| [Italy](Italy-SAML-Detailed-Analysis)                   |                |                                                         |           |
| [Latvia](Latvia-SAML-Detailed-Analysis)                 |                |                                                         |           |
| [Lithuania](Lithuania-SAML-Detailed-Analysis)           |                |                                                         |           |
| [Luxembourg](Luxembourg-SAML-Detailed-Analysis)         |                |                                                         |           |
| [Malta](Malta-SAML-Detailed-Analysis)                   |                |                                                         |           |
| [Netherlands](Netherlands-SAML-Detailed-Analysis)       |                |                                                         |           |
| [Norway](Norway-SAML-Detailed-Analysis)                 |                | HTTP POST, Redirect, Artifact (with SOAP)               |           |
| [Poland](Poland-SAML-Detailed-Analysis)                 |                |                                                         |           |
| [Portugal](Portugal-SAML-Detailed-Analysis)             |                | HTTP POST with SAML Web Browser SSO Profile             |           |
| [Romania](Romania-SAML-Detailed-Analysis)               |                |                                                         |           |
| [Slovakia](Slovakia-SAML-Detailed-Analysis)             |                |                                                         |           |
| [Slovenia](Slovenia-SAML-Detailed-Analysis)             |                |                                                         |           |
| [Spain](Spain-SAML-Detailed-Analysis)                   |                |                                                         |           |
| [Sweden](Sweden-SAML-Detailed-Analysis)                 |                |                                                         |           |
| [Turkey](Turkey-SAML-Detailed-Analysis)                 |                |                                                         |           |
| [United-Kingdom](United-Kingdom-SAML-Detailed-Analysis) |                | HTTP POST, Metadata Structures, Metadata Interoperation |           |
| [eIDAS](eIDAS-SAML-Detailed-Analysis)                   | Must be signed | HTTP POST, HTTP Redirect                                |           |

Table 1: Properties of the SAML protocol in eID specifications

Table 2 analyzes which elements of the SAML Request/Response are encrypted or signed.

| Country                                                 | SAML Request: Signed Elements | SAML Request: Encrypted Elements | SAML Response: Signed Elements | SAML Response: Encrypted Elements |
| :------------------------------------------------------ | :---------------------------- | :------------------------------- | :----------------------------- | :-------------------------------- |
| [Austria](Austria-SAML-Detailed-Analysis)               | Signed request                | No                               | Signed response                | Optional encrypted Assertion      |
| [Belgium](Belgium-SAML-Detailed-Analysis)               |                               |                                  |                                |                                   |
| [Bulgaria](Bulgaria-SAML-Detailed-Analysis)             |                               |                                  |                                |                                   |
| [Croatia](Croatia-SAML-Detailed-Analysis)               |                               |                                  |                                |                                   |
| [Cyprus](Cyprus-SAML-Detailed-Analysis)                 |                               |                                  |                                |                                   |
| [Czech Republic](Czech-Republic-SAML-Detailed-Analysis) |                               |                                  |                                |                                   |
| [Denmark](Denmark-SAML-Detailed-Analysis)               | see eIDAS                     | see eIDAS                        | see eIDAS                      | see eIDAS                         |
| [Estonia](Estonia-SAML-Detailed-Analysis)               |                               |                                  |                                |                                   |
| [Finland](Finland-SAML-Detailed-Analysis)               | see eIDAS                     | see eIDAS                        | Response and Assertion(s)      | see eIDAS                         |
| [France](France-SAML-Detailed-Analysis)                 |                               |                                  |                                |                                   |
| [Georgia](Georgia-SAML-Detailed-Analysis)               | see eIDAS                     | see eIDAS | see eIDAS            | see eIDAS                      |                                   |
| [Germany](Germany-SAML-Detailed-Analysis)               |                               | AuthnRequestExtension            |                                | Assertion                         |
| [Greece](Greece-SAML-Detailed-Analysis)                 |                               |                                  |                                |                                   |
| [Hungary](Hungary-SAML-Detailed-Analysis)               |                               |                                  |                                |                                   |
| [Iceland](Iceland-SAML-Detailed-Analysis)               |                               |                                  |                                |                                   |
| [Ireland](Ireland-SAML-Detailed-Analysis)               |                               |                                  |                                |                                   |
| [Italy](Italy-SAML-Detailed-Analysis)                   |                               |                                  |                                |                                   |
| [Latvia](Latvia-SAML-Detailed-Analysis)                 |                               |                                  |                                |                                   |
| [Lithuania](Lithuania-SAML-Detailed-Analysis)           |                               |                                  |                                |                                   |
| [Luxembourg](Luxembourg-SAML-Detailed-Analysis)         |                               |                                  |                                |                                   |
| [Malta](Malta-SAML-Detailed-Analysis)                   |                               |                                  |                                |                                   |
| [Netherlands](Netherlands-SAML-Detailed-Analysis)       |                               |                                  |                                |                                   |
| [Norway](Norway-SAML-Detailed-Analysis)                 | AuthnRequest                  | ---                              | Assertion                      | Assertion                         |
| [Poland](Poland-SAML-Detailed-Analysis)                 |                               |                                  |                                |                                   |
| [Portugal](Portugal-SAML-Detailed-Analysis)             | AuthnRequest                  | ---                              | Response                       | ---                               |
| [Romania](Romania-SAML-Detailed-Analysis)               |                               |                                  |                                |                                   |
| [Slovakia](Slovakia-SAML-Detailed-Analysis)             |                               |                                  |                                |                                   |
| [Slovenia](Slovenia-SAML-Detailed-Analysis)             |                               |                                  |                                |                                   |
| [Spain](Spain-SAML-Detailed-Analysis)                   |                               |                                  |                                |                                   |
| [Sweden](Sweden-SAML-Detailed-Analysis)                 |                               |                                  |                                |                                   |
| [Turkey](Turkey-SAML-Detailed-Analysis)                 |                               |                                  |                                |                                   |
| [United Kingdom](United-Kingdom-SAML-Detailed-Analysis) | AuthnRequest                  |                                  | Response and Assertion(s)      | Assertion(s)                      |
| [eIDAS](eIDAS-SAML-Detailed-Analysis)                   | AuthnRequest                  | ---                              | Response                       | Assertion                         |

Table 2: Properties of the SAML messages