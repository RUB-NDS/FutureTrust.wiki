We analyze different properties of the eID services: supported authentication mechanisms (username/password or smartcard), supported Single Sign-On protocols (e.g. SAML<sup id="reference_1">[\[1\]](#footnote_1)</sup>, OpenID<sup id="reference_2">[\[2\]](#footnote_2)</sup>, OpenID Connect<sup id="reference_3">[\[3\]](#footnote_3)</sup>), and supported/required devices (e.g. browser, mobile device, native application). Our analysis is conducted by analyzing the eID service metadata as well as by testing the provided endpoints (if available).

In this section, we provide a generic overview regarding the different eID infrastructures and the supported authentication mechanisms. The results provide a common basis to compare the interoperability of different infrastructures, regarding their security and compatibility.

The following table gives a general overview of the authentication protocols used in eID services. Further details about the eID services are then summarized below.

| Country                                   | SAML               | OpenID                               | OpenID Connect | Other Protocols        |
| :---------------------------------------- | :----------------- | :----------------------------------- | :------------- | :--------------------- |
| [Austria](Austria-Overview)               | Yes                |                                      |                | OAuth                  |
| [Belgium](Belgium-Overview)               |                    |                                      |                |                        |
| [Bulgaria](Bulgaria-Overview)             | Yes                |                                      | Yes            |                        |
| [Croatia](Croatia-Overview)               |                    |                                      |                |                        |
| [Cyprus](Cyprus-Overview)                 |                    |                                      |                |                        |
| [Czech Republic](Czech-Republic-Overview) |                    |                                      |                |                        |
| [Denmark](Denmark-Overview)               | Yes (eIDAS)        | No                                   | No             | NemID                  |
| [Estonia](Estonia-Overview)               |                    |                                      |                |                        |
| [Finland](Finland-Overview)               | Yes (eIDAS)        | No                                   | Yes            |                        |
| [France](France-Overview)                 |                    |                                      | Yes            |                        |
| [Georgia](Georgia-Overview)               | No (eIDAS planned) | No (obsolete)                        | No             |                        |
| [Germany](Germany-Overview)               | Yes                | No (used in an obsolete eID project) |                | SOAP                   |
| [Greece](Greece-Overview)                 |                    |                                      |                |                        |
| [Hungary](Hungary-Overview)               |                    |                                      |                |                        |
| [Ireland](Ireland-Overview)               |                    |                                      |                |                        |
| [Italy](Italy-Overview)                   |                    |                                      |                |                        |
| [Latvia](Latvia-Overview)                 |                    |                                      |                |                        |
| [Lithuania](Lithuania-Overview)           |                    |                                      |                |                        |
| [Luxembourg](Luxembourg-Overview)         |                    |                                      |                |                        |
| [Malta](Malta-Overview)                   |                    |                                      |                |                        |
| [Netherlands](Netherlands-Overview)       | Yes                |                                      |                |                        |
| [Norway](Norway-Overview)                 | Yes                | No                                   | No             | No                     |
| [Poland](Poland-Overview)                 |                    |                                      |                |                        |
| [Portugal](Portugal-Overview)             | Yes                | No                                   | No             | No                     |
| [Romania](Romania-Overview)               |                    |                                      |                |                        |
| [Slovakia](Slovakia-Overview)             |                    |                                      |                |                        |
| [Slovenia](Slovenia-Overview)             |                    |                                      |                |                        |
| [Spain](Spain-Overview)                   |                    |                                      |                |                        |
| [Sweden](Sweden-Overview)                 | Yes                |                                      |                |                        |
| [Turkey](Turkey-Overview)                 |                    |                                      |                |                        |
| [United Kingdom](United-Kingdom-Overview) | Yes                | No                                   | No             | SAML (Attribute Query) |
| [eIDAS](eIDAS-Overview)                   | Yes                |                                      |                |                        |

## References ##

<b id="footnote_1">1.</b> [^](#reference_1) SAML 2.0. (2005, March 15). OASIS Standard. Retrieved from Metadata for the OASIS Security Assertion Markup Language (SAML) V2.0: http://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf<br/>
<b id="footnote_2">2.</b> [^](#reference_2) (OIDF), T. O. (2007, December). OpenID Authentication 2.0 - Final. Tech. rep. Retrieved from http://openid.net/specs/openid-authentication-2\_0.html<br/>
<b id="footnote_3">3.</b> [^](#reference_3) (OIDF), T. O. (2014, February). OpenID Connect Core 1.0. Retrieved from http://openid.net/specs/openid-connect-core-1_0.html