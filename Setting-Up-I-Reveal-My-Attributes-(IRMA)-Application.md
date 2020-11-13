# What is IRMA
IRMA is the name for a system that allows you to do precisely this. IRMA stands for I Reveal My Attributes. IRMA empowers you to disclose online, via your mobile phone, certain attributes of yourself (“over 18”), but at the same time hide other attributes (like your name, or phone number). IRMA protects your privacy in this way. This privacy-protection is intrinsic to the system, which is called privacy by design. In the most recent European data protection regulation such privacy by design is legally required for new ICT-systems. Source - https://privacybydesign.foundation/irma-explanation/

# IRMA Commands

- https://irma.app/docs/what-is-irma/
- IRMA Server
    - Download prebuilt binary: From IRMA CI build server (CI build server). Extract the zip file, and use the binary for your OS and architecture (on MAC, this is irma-master-darwin-amd64). Rename the file to /usr/local/bin/irma to have it available in your PATH.
    - Start the server (with increased verbosity but otherwise default configuration) $irma server -v
    - Run $irma server -h to see configuration options
    - In order to verify your configuration, run $irma server check -v
    - Server needs to use HTTPS
- IRMA CLI
    - Disclose credentials via CLI (i.e. print a QR that you can scan with your IRMA app, and the attribute contents after they have been received and verified by the server.)
    - irma session --server [http://localhost:8088](http://localhost:8088/) --disclose pbdf.pbdf.irmatube.type

- IRMA Web App
    - [https://github.com/privacybydesign/irmajs](https://github.com/privacybydesign/irmajs)

    ```jsx
    git clone https://github.com/privacybydesign/irmajs && cd irmajs\
    npm i
    npm run build
    ```

    - Restart server with web app example irma server -v --static-path ~/irmajs/examples/browser

# Ecosystem

- IRMA Server ([https://github.com/privacybydesign/irmago](https://github.com/privacybydesign/irmago))
- IRMA Web App ([https://github.com/privacybydesign/irmajs](https://github.com/privacybydesign/irmajs))
- IRMA Mobile App (Digital Wallet)
    - Android: [https://play.google.com/store/apps/details?id=org.irmacard.cardemu](https://play.google.com/store/apps/details?id=org.irmacard.cardemu)
    - Apple: [https://itunes.apple.com/us/app/irma-authentication/id1294092994](https://itunes.apple.com/us/app/irma-authentication/id1294092994)
    - IRMA Cards (i.e. various credentials e.gg. Home address, Personal Data, Email address)
- IRMA Docs ([https://irma.app/docs/getting-started/](https://irma.app/docs/getting-started/))
- IRMA Attribute Index ([https://privacybydesign.foundation/attribute-index/en](https://privacybydesign.foundation/attribute-index/en))
- IRMA Demos ([https://privacybydesign.foundation/demo-en/](https://privacybydesign.foundation/demo-en/))
    - Student Verification and Institute Disclosure - [https://privacybydesign.foundation/demo-en/student/](https://privacybydesign.foundation/demo-en/student/)
    - IRMATube Privacy-friendly streaming service - [https://privacybydesign.foundation/demo/irmaTube/](https://privacybydesign.foundation/demo/irmaTube/)
    

# IRMA Glossary

**Attribute**

An attribute is the smallest unit in the IRMA system. It is a small piece of information like a telephone number or birth date that can be independently [disclosed](https://privacybydesign.foundation/attribute-index/en/glossary.html#disclosure).

**Credential**

A credential is a bundle of attributes with a fixed structure and a cryptographic signature to verify its authenticity. During [disclosure](https://privacybydesign.foundation/attribute-index/en/glossary.html#disclosure), the whole credential is disclosed but non-disclosed attributes are cryptographically blacked out without invalidating the signature. This is one of the key benefits of the IRMA system. The structure of credentials is described in a [scheme](https://privacybydesign.foundation/attribute-index/en/glossary.html#scheme-manager).You could compare a credential to a class instance in [object oriented programming](https://en.wikipedia.org/wiki/Object-oriented_programming) or to a struct instance in [C](https://en.wikipedia.org/wiki/C_(programming_language)). Its member variables would then be the credential's [attributes](https://privacybydesign.foundation/attribute-index/en/glossary.html#attribute). The structure of the credential described in the scheme would then be the class or struct definition.**Issuer**An issuer is an organization that gives out [credentials](https://privacybydesign.foundation/attribute-index/en/glossary.html#credential) (containing [attributes](https://privacybydesign.foundation/attribute-index/en/glossary.html#attribute)) after some form of verification. The Privacy by Design Foundation issues a few basic credentials but it is expected other organizations will issue their own credentials soon.

**Scheme**

A scheme describes all issuers, all credentials, as well as attributes it contains. (Additionally, it contains the IRMA public keys of the issuers against which their attributes can be verified.) An example of a scheme is the [Privacy by Design Foundation scheme](https://github.com/privacybydesign/pbdf-schememanager).

**Disclosure process**

You can read more about the disclosure process in the [protocol description](https://credentials.github.io/protocols/irma-protocol/).

**Identifier**

An identifier uniquely identifies an attribute type, credential type, issuer, or scheme. Examples are `pbdf.pbdf.ageLimits.over18` which is the [Over 18](https://privacybydesign.foundation/attribute-index/en/pbdf.pbdf.ageLimits.html#pbdf.pbdf.ageLimits.over18) attribute, `pbdf.pbdf.big` which is the [BIG registration](https://privacybydesign.foundation/attribute-index/en/pbdf.pbdf.big.html) credential, or `pbdf.pbdf` which is the [Privacy by Design Foundation](https://privacybydesign.foundation/attribute-index/en/pbdf.pbdf.html) issuer.

**XML source**

Each page of this index is an automatically generated human-readable view on an XML file within a scheme. Each page include a link to the XML file from which it was generated.

For a more comprehensive introduction of these entities and their role in the IRMA infrastructure, see the [technical documentation](https://credentials.github.io/docs/irma.html).