---
title: "Arm's Normal World Platform Attestation Token"
abbrev: "NW Attestation Token"
category: info

docname: draft-nw-rats-attestation-token-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Security"
workgroup: "Remote ATtestation ProcedureS"
date: {DATE}
category: info
ipr: trust200902
area: "Security"
workgroup: "Remote ATtestation ProcedureS"

stand_alone: yes
pi:

  rfcedstyle: yes
  toc: yes
  tocindent: yes
  sortrefs: yes
  symrefs: yes
  strict: yes
  comments: yes
  text-list-symbols: -o*+
  docmapping: yes

author:

-
  name: Yogesh Deshpande
  org: Arm Ltd
  email: yogesh.deshpande@arm.com

contributor:
 -  name: Simon Frost
    organization: Arm Limited
    email: Simon.Frost@arm.com
 -  name: Sergei Trofimov
    organization: Arm Limited
    email: Sergei.Trofimov@arm.com

normative:
  I-D.ietf-rats-corim: rats-corim
  RFC5280: pkix-x509
  RFC7468: pem
  TBB:
    author:
      org: Arm
    title: Trusted Board Boot
    target: https://trustedfirmware-a.readthedocs.io/en/stable/design/trusted-board-boot.html
    date: 2024-12-30
  STD94:
    -: cbor
    =: RFC8949
  STD96:
    -: cose
    =: RFC9052
  COSE-ALGS: RFC9053
  EAT: I-D.ietf-rats-eat
  EAT-MEDIATYPES: I-D.ietf-rats-eat-media-type
  CMW: I-D.draft-ietf-rats-msg-wrap


informative:
  RFC9334: rats-arch
  I-D.kdyxy-rats-tdx-eat-profile:
  I-D.mandyam-rats-qwestoken:
  CCA-TOKEN:  I-D.draft-ffm-rats-cca-token
  NW-ENDORSEMENTS: I-D.draft-yd-nw-rats-endorsements
  COSE-X509: RFC9360
  RATS-CoRIM: I-D.ietf-rats-corim

entity:
  SELF: "RFCthis"

...

--- abstract

Arm Normal World Attestation Evidence describes the Claims that will be included as part of the Attestation token, requested by a client running in the Normal World of an underlying Arm platform.

This document describes the claims that are included in the Platform attestation token requested from Normal World.

This informational document is published as an independent submission to improve interoperability with Arm's architecture. It is not a standard nor a product of the IETF.


--- middle

# Introduction {#intro}

A Client in Normal World host running on an Arm platform can request an attestation token from the underlying platform.

As outlined in the RATS Architecture {{RFC9334}}, an Attester produces a signed collection of Claims that constitutes Evidence about its target environment. This document focuses on the output provided by requests from the Normal World host for an attestation token that covers the state of Arm Platform. This output corresponds to Evidence in {{RFC9334}} and, as a design decision, Arm Platform attestation token is a profile of the Entity Attestation Token (EAT) {{EAT}}. Note that there are other profiles of EAT available, such as {{I-D.kdyxy-rats-tdx-eat-profile}} and {{I-D.mandyam-rats-qwestoken}}, for use with different use cases and by different attestation technologies.

The platform token can be combined with the specific claims or individual tokens from the Secure World.
The Secure World claims or token profiles are currently outside the scope of this specification.

This document focuses on exact syntax and semantics of the attestation claims, and defining the way these claims are encoded and cryptographically protected.

As mentioned in the abstract, this memo documents a vendor extension to the RATS architecture, and is not a standard.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

The reader is assumed to be familiar with the terms and concepts introduced in {{Section 4 of -rats-arch}}.

The terms Attester, Relying Party, Verifier, Attestation Result, Target Environment,
Attesting Environment and Evidence are defined in [RFC9334].
We use the term "receiver" to refer to Relying Parties and Verifiers.
Throughout the document, the term Normal World (NW) is heavily used to refer to the
security domain (layer or environment), running the Attestation Client,
from where the NW Platform attestation token, is invoked.

   RoT:
      Root of Trust, the minimal set of software, hardware and data that
      has to be implicitly trusted in the platform - there is no
      software or hardware at a deeper level that can verify that the
      Root of Trust is authentic and unmodified.  An example of a RoT
      suitable for Arm Platform would be an isolated Trusted subsystem
      responsible for initial measurements, lifecycle state management,
      identity and attestation services.  The services that the RoT
      provides for security of the Arm environment are described
      in the respective Arm documents.

   NW-Host:
      Normal world host, refers to the security domain outside of the
      restricted  Arm platform, Secure and Realm Worlds.
      This typically contains the host hypervisor and supervisory services.
      The NW-Host can allocate and manage resource allocation and can manage the
      scheduling for other worlds.

# Arm Normal World Platform Claims
{: #sec-nw-platform-claims}
The set of claims for the Arm Normal World Platform token are as follows:

~~~
{::include cddl/platform/arm-platform-claims.cddl}
~~~

## Caller Claims

### Platform Challenge
{: #sec-platform-challenge-claim}

This claim is used to carry a challenge provided by the relying party to demonstrate freshness of the generated token.

This claim  MUST be present in the Normal World Platform attestation token.

The {{EAT}} `eat_nonce` (claim key 10) is used.  Since the EAT nonce claim offers flexibility for different
attestation technologies, this specification applies the following constraints to the `nonce-type`:

* The length MUST be either 32, 48, or 64 bytes.
* Only a single nonce value is conveyed. The array notation MUST NOT be used for encoding the nonce value.

~~~
{::include cddl/platform/arm-platform-challenge.cddl}
~~~

## Target Identification Claims
These claims establish the identity of the Arm platform.

### Arm Platform Implementation ID
{: #sec-implementation-id}

The Implementation ID claim uniquely identifies the implementation of the
Arm Platform. The value of the Arm platform Implementation ID claim can be
used by a verification service to locate the details of the Arm platform
implementation from an endorser or manufacturer.
Such details are used by a verification service to determine the security properties
or certification status of the Arm Platform implementation.

The value and format of the ID is decided by the manufacturer or a particular certification scheme.
For example, the ID could take the form of a product serial number, database ID, or other appropriate identifier.

This claim MUST be present in an Arm Platform attestation token.

Note that this identifies the Arm Platform implementation, not a particular instance of the platform.
To uniquely identify an instance, see the Instance ID claim {{sec-instance-id-claim}}.

~~~
{::include cddl/platform/arm-platform-implementation-id.cddl}
~~~

### Arm Platform Instance ID
{: #sec-instance-id-claim}

The Instance ID claim is a unique identifier of the Arm Platform instance.
It can be used by a verifier to help locate an endorsement for the Attestation Key (PAK).

The EAT `ueid` (claim key 256) of type RAND is used.
The following constraints apply to the `ueid-type`:

* The length MUST be 33 bytes.
* The first byte MUST be 0x01 (RAND) followed by the 32-byte unique identifier.

~~~ cbor-diag
{::include cddl/platform/eat-ueid-rand.cddl}
~~~

This claim MUST be present in an Arm Platform attestation token.

~~~
{::include cddl/platform/arm-platform-instance-id.cddl}
~~~

## Target State Claims

### Normal World Arm Platform Profile Definition
{: #sec-plat-profile-definition-claim}

The Normal World Arm platform profile claim identifies the EAT profile to which the Arm platform token conforms.
This allows a receiver to assign the intended semantics to the rest of the claims found in the token.

The EAT `eat_profile` (claim key 265) is used.

The format of the Arm platform profile claim is defined as a text string of value
"tag:arm.com,2026:arm_nw_platform#1.0.0".

This claim MUST be present in an Arm Platform attestation token.

~~~
{::include cddl/platform/arm-platform-profile.cddl}
~~~

### Security Lifecycle
{: #sec-security-lifecycle }

The Security Lifecycle claim represents the current lifecycle state of the Arm Platform.

The state is represented by an integer that is divided as follows:

* major\[15:8\] - Arm Platform security lifecycle state, and
* minor\[7:0\] - IMPLEMENTATION DEFINED state.

A non debugged Arm platform will be in arm-platform-lifecycle-secured state.

This claim MUST be present in a Arm NW Platform attestation token.


The CDDL representation is shown below.
{{tab-states-map}} provides the mappings between the lifecycle states and the associated description.

~~~
{::include cddl/platform/arm-platform-security-lifecycle.cddl}
~~~

| CDDL | Lifecycle States |
|------|------------------|
| `arm-platform-lifecycle-unknown-type`                   | |
| `arm-platform-lifecycle-assembly-and-test-type`         |  Assembly and Test |
| `arm-platform-lifecycle-platform-rot-provisioning-type`      |  Arm Platform Provisioning |
| `arm-platform-lifecycle-secured-type`                   |  Secured |
| `arm-platform-lifecycle-non-platform-rot-debug-type`         |  Non-Recoverable Arm Platform Debug |
| `arm-platform-lifecycle-recoverable-platform-rot-debug-type` |  Recoverable Arm Platform Debug |
| `arm-platform-lifecycle-decommissioned-type`            |  Decommissioned |
{: #tab-states-map title="Lifecycle States Mappings"}

### Platform Config
{: #sec-platform-config }

The Arm platform config claim describes the set of chosen implementation options
of the Arm platform. As an example, these may include a description of the level
of physical memory protection which is provided.

The Arm platform config byte string contains implementation information that is provided by the chip vendor and the device vendor.

The layout and encoding of this information is IMPLEMENTATION DEFINED.

An attestation verifier should use information from an attestation profile document applicable to the implementation to understand the
IMPLEMENTATION DEFINED choices made for this field. Reference values can be accompanied by a bitmask identifying
the relevant portion of the platform config claim.

This claim MUST be present in an Arm NW Platform attestation token.

~~~
{::include cddl/platform/arm-platform-config.cddl}
~~~

### Platform Manufacturing Config
{: #sec-platform-manufacturing-config }

The Arm platform manufacturing config claim represents a record of production
phases and testing conducted during the manufacturing process for this instance.


The Arm platform manufacturing config claim is OPTIONAL in an Arm platform token

~~~
{::include cddl/platform/arm-platform-manufacturing-config.cddl}
~~~

### Arm Platform Client ID
{: #sec-arm-platform-client-id}

The Arm platform client ID claim identifies the security domain from which the attestation token was requested.

In this profile, it is the Normal World Caller ID value (value=X), set in this claim.

The Arm platform client ID claim MUST be present in a NW platform token.

~~~
{::include cddl/platform/arm-platform-client-id.cddl}
~~~


### Arm Platform TBB ROTPK
{: #sec-arm-platform-tbb-rotpk}

Where an implementation of the Arm platform follows the Trusted Board Boot specification {{TBB}}, the platform
will include several provisioned public key identifiers which are used to establish a chain of trust.
The Arm platform TBB ROTPK claim is used to provide this information to a verifier.

The Arm platform tbb rotpk claim is OPTIONAL in a Normal World Arm platform token

~~~
{::include cddl/platform/arm-platform-tbb-rotpk.cddl}
~~~

## Software Inventory Claims

### Software Components
{: #sec-sw-components }

The Software Components claim is a list of software components which can affect
the behavior of the Arm platform.

This claim MUST be present in a Arm Platform attestation token.

Each entry in the Software Components list describes one software component
using the attributes described in the following subsections.
Unless explicitly stated, the presence of an attribute is OPTIONAL.

It is expected that an implementation will describe the expected software
component values within the profile.
In some implementations, a software component may consist of a configuration data item.

Note that, as described in {{RFC9334}}, a relying party will typically see the
result of the appraisal process from the Verifier in form of an Attestation
Result, rather than the Arm Platform token from the attesting endpoint.
Therefore, a relying party is not expected to understand the Software
Components claim.  Instead, it is for the Verifier to check this claim against
the available Reference Values and provide an answer in form of a "high level"
Attestation Result, which may or may not include the original Software
Components claim.

~~~
{::include cddl/platform/arm-platform-software-components.cddl}
~~~

#### Component Type

The Component Type attribute (key=1) is a short string representing the role of
this software component. This attribute is intended for use as a hint to help
the verifier understand how to evaluate the NW platform software component
measurement value.

This attribute is optional in an Arm Platform software component.

#### Measurement Value

The Measurement Value attribute (key=2) represents a hash of the state of the software component
in memory at the time it was initialized. The measurement values are implemented such that the values can
only be extended rather than set. The values are initialised to 0, so the value reported in attestation will be
H( 0 || H(software component)).

The value MUST be a cryptographic hash of 256 bits or stronger.

This attribute MUST be present in an Arm Platform software component.

#### Version

The Version attribute (key=4) is the issued software version in the form of a text string.
The meaning of this string is defined by the software component vendor.

This attribute is optional in an Arm Platform software component.

#### Signer ID

The Signer ID attribute (key=5) uniquely identifies the signer of the software component.
The identification is typically accomplished by hashing the signer's public key.
The value of this attribute will correspond to the
entry in the original manifest for the component. This can be used by a
Verifier to ensure the components were signed by an expected trusted source.

This attribute MUST be present in an Arm Platform software component.

#### Measurement Description

The Measurement Description attribute (key=6) contains a string identifying the
hash algorithm used to compute the corresponding Measurement Value.
The string SHOULD be encoded according to "Hash Name String" in the "Named Information Hash Algorithm Registry" {{!IANA.named-information}}.

#### Live Firmware Activation support
The Live Firmware Activation (LFA) support attribute (key=7) indicates whether the component is subject to Live Firmware Activation.
If the attribute is set to false, the component will not be updated before the next Platform software update.

The Live Firmware Activation support attribute of the Arm Normal World Platform software component is optional.

### Arm Platform Hash Algorithm ID
{: #sec-arm-platform-hash-algm-id}

The Arm platform hash algorithm ID claim is a text string that identifies
the algorithm used to calculate the extended measurements in the Arm platform token.

The string SHOULD be encoded according to "Hash Name String" in the "Named
Information Hash Algorithm Registry" {{!IANA.named-information}}.

The Arm platform hash algorithm ID claim MUST be present in an Arm platform token.

~~~
{::include cddl/platform/arm-platform-hash-algm-id.cddl}
~~~

## Verification Claims

The following claims are part of the Arm Platform token with an aim to help receivers, including relying parties, with the
processing of the received attestation Evidence.

### Verification Service Indicator
{: #sec-verification-service-indicator}

The Verification Service Indicator claim is a hint used by a relying party to
locate a verification service for the token. The value is a text string that
can be used to locate the service (typically, a URI specifying the address of
the verification service API). A Relying Party may choose to ignore this claim
in favor of other information.

~~~
{::include cddl/platform/arm-platform-verification-service-indicator.cddl}
~~~

It is assumed that the relying party is pre-configured with a list of trusted
verification services and that the contents of this hint can be used to look
up the correct one. Under no circumstances must the relying party be tricked
into contacting an unknown and untrusted verification service since the
returned Attestation Result cannot be relied on.

Note: This hint requires the relying party to parse the content of the
Arm Platform token. Since the relying party may not be in possession of a trust
anchor to verify the digital signature, it uses the hint in the same way
as it would treat any other information provided by an external party,
which includes attacker-provided data.

## Reference Profile
{: #sec-reference-profile}


### Token Encoding and Signing
{: #sec-token-encoding-and-signing}

The Arm Normal World platform attestation token is encoded in CBOR {{STD94}} format.
The CBOR representation of a platform attestation token MUST be "valid" according to the definition in {{Section 1.2 of STD94}}.
Besides, only definite-length strings, arrays, and maps are allowed.

The Arm Normal World platform reference profile is designed to not emit CBOR preferred serializations ({{Section 4.1 of STD94}}).
This profile assumes that the Verifier MUST be a variation-tolerant CBOR decoder.

Cryptographic protection is obtained by wrapping the NW Platform claims set in a COSE
Web Token (CWT) {{!RFC8392}}.  The signature structure MUST be a tagged (18) COSE_Sign1 {{STD96}}.

Acknowledging the variety of markets, regulations and use cases in which the
NW platform attestation token can be used, the baseline profile does not impose any
strong requirement on the cryptographic algorithms that need to be supported by
Attesters and Verifiers.  The flexibility provided by the COSE format should be
sufficient to deal with the level of cryptographic agility needed to adapt to
specific use cases.  It is RECOMMENDED that commonly adopted algorithms are
used, such as those discussed in {{COSE-ALGS}}.  It is expected that receivers
will accept a wider range of algorithms, while Attesters would produce platform tokens
using only one such algorithm.

The NW Arm Platform token is always directly signed by the NW Arm Platform RoT.
Therefore, the Platform claims-set is never carried in a Detached EAT bundle ({{Section 5 of EAT}}).

### Freshness Model

The NW platform token supports the freshness models for attestation Evidence based on
nonces and epoch handles ({{Section 10.2 and Section 10.3 of RFC9334}}) using
the `arm-platform-challenge` claim to convey the nonce or epoch handle supplied by the Verifier.
No further assumption on the specific remote attestation protocol is made.

Note that use of epoch handles is constrained by the type restrictions imposed by the `eat_nonce` syntax.
For use in NW platform token, it must be possible to encode the epoch handle as an opaque binary string between 8 and 64 octets.

### Synopsis

{{tbl-baseline-profile}} presents a concise view of the requirements described in the preceding sections.

| Issue | Profile Definition |
| CBOR/JSON | CBOR MUST be used  |
| CBOR Encoding | Definite length maps and arrays MUST be used |
| CBOR Encoding | Definite length strings MUST be used |
| CBOR Serialization | Variant serialization MAY be used |
| COSE Protection | COSE_Sign1 MUST be used |
| Algorithms | {{COSE-ALGS}} SHOULD be used |
| Detached EAT Bundle Usage | The NW Platform Claims set SHOULD not be carried in a Detached EAT bundle |
| Verification Key Identification | Any identification method listed in {{Appendix F.1 of EAT}} |
| Endorsements | See {{sec-nw-endorsements}} |
| Freshness | nonce or epoch ID based |
| Claims | Those defined in {{sec-nw-platform-claims}}. As per general EAT rules, the receiver MUST NOT error out on claims it does not understand. |
{: #tbl-baseline-profile title="Baseline Profile"}



## Signing key implementation alternatives
{: #sec-signing-keys}

In the NW Platform reference design, Platform Attestation Keys(PAKs) are raw public keys.

Some implementations may choose to use a PAK that is a certified public key. If
this option is taken, the value of the NW Platform Profile Definition claim
{{sec-plat-profile-definition-claim}} MUST be altered from the reference implementation value.

Where the implementation uses a CPAK that is endorsed via an X.509 certificate chain,
the endorsement artefacts can be included in the COSE_Sign1 envelope of the NW platform
token using parameters from CBOR Object Signing and Encryption (COSE) Header Parameters
for Carrying and Referencing X.509 Certificates {{COSE-X509}}. It is recommended that
this is done as follows:

-  The CPAK certificate is identified by including an x5t thumbprint parameter in the COSE_Sign1 protected header.
-  The CPAK certificate itself is then packaged within an x5chain parameter in the COSE_Sign1 unprotected header.
-  This x5chain parameter can also include other certificates that endorse the CPAK certificate.

Alternatively, the other certificates in the chain that endorses the CPAK certificate
can be packaged in an additional entry within the RATS Conceptual Messages Wrapper {{CMW}} token

## Endorsements, Reference Values and Verification Key Material
{: #sec-nw-endorsements}

The {{NW-ENDORSEMENTS}} defines a protocol based on the {{RATS-CoRIM}} data model
that can be used to convey Normal World Platform Endorsements, Reference Values and Verification
Key Material to the Verifier.

# Security Considerations {#security}
This specification re-uses the EAT specification and therefore the CWT specification.
Hence, the security and privacy considerations of those specifications apply here as well.

Attestation tokens contain information that may be unique to a device and therefore they may allow singling out an individual device for tracking purposes.
Deployments that have privacy requirements must take appropriate measures such as provision anonymous/pseudonym keys for Claims or end to end claims encryption.

Any specific solution is beyond the scope of this specification.

# IANA Considerations {#iana}
As of Revision 00, the NW Arm platform token claims set defined in this profile, shares the same labels as defined in the {{CCA-TOKEN}}.
Refer to IANA Section defined in {{CCA-TOKEN}}, for registration of the claims defined in this specification.

--- back

# Acknowledgments
{:numbered="false"}

The authors would like to thank Paul Howard and Tamas Ban from Arm for their useful guidance that helped shape this document.
