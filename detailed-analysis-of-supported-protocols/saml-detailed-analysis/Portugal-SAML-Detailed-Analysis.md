This section describes the main properties of the Portuguese eID services, which are described in the document provided by AMA (Agencia Para a Modernizacao Administrativa)<sup name="reference_1">[\[1\]](#footnote_1)</sup>. The Portuguese IdP is already an eIDAS node and supports some other EU eIDs.

#### AuthnRequest ####
AuthnRequest messages must be signed. Portugal uses the HTTP POST binding. Therefore, the signature is included directly in the AuthnRequest message.

The official document prescribes the usage of RSA-SHA1 signatures and SHA1 digest methods to construct XML signatures<sup name="reference_2">[\[1\]](#footnote_1)</sup>.<sup name="reference_3">[\[2\]](#footnote_2)</sup> Other algorithms are not discussed.

#### Response ####
A SAML response message must contain a signature child element, which signs the whole response message. The included SAML assertions are neither encrypted nor signed.

#### Attributes ####
The Portuguese eID protocol profile mandates the usage of the following attributes (see also Section 4.2 in (AMA, 2016)<sup name="reference_4">[\[1\]](#footnote_1)</sup>):
* Citizen name
* Citizen identifier
* Order number
* Service Provider Applicant (represents the URL and description of the service that originally requested the data)
* Date and time
* Further required attributes (if defined)

## References ##
<b name="footnote_1">1.</b> [^](#reference_1) [^](#reference_2) [^](#reference_4) AMA. (2016). Autenticação.Gov – Fornecedor de Autenticação da Administração Pública Portuguesa.<br/>
<b name="footnote_2">2.</b> [^](#reference_3) SHA1 is considered to be insecure.