BPKI Server and Client Implementation
============================================

What is BPKI?
---------------

BPKI is a Public Key Infrastructure (PKI) profile recommended for use in the 
Republic of Belarus. BPKI defines the entities within the PKI, the processes 
for their interaction, and the protocols governing these interactions. It 
specifies the formats for PKI objects and standardizes the procedures for 
operating end-user cryptographic devices within the PKI.

[The BPKI specification](https://github.com/bcrypto/bpki) is structured as a 
draft state standard, STB 34.101.78. The standard was adopted in 2019.

The bcrypto/bpki-impl Repository
---------------------------

The bcrypto/bpki-impl repository serves as a convenient platform for
developing a model implementation of BPKI and the STB 34.101.78 standard.

The [demo](demo) folder contains programs that simulate the issuance of 
certificates. It utilizes the popular cryptographic library
[OpenSSL](https://github.com/openssl/openssl), augmented with the
[bee2evp](https://github.com/bcrypto/bee2evp) plugin. Interaction with the 
OpenSSL [bee2evp] command-line interface is managed via Windows batch files.

The [ca_server](ca_server) folder contains a model implementation of a BPKI 
Certificate Authority (CA) server. It employs a Docker container housing a 
Flask web server and a PostgreSQL database. Cryptographic operations are 
performed using OpenSSL with the bee2evp plugin integrated.

The [client_test](client_test) folder contains a model implementation of a 
BPKI CA client. It uses a collection of Bash and Python scripts. Cryptographic 
operations are performed using OpenSSL with the bee2evp plugin integrated.

The [dumpasn1b](dumpasn1b) folder contains a revised version of the popular
program [dumpasn1](http://www.cs.auckland.ac.nz/~pgut001/dumpasn1.c),
designed for dumping ASN.1 containers. Our version [dumpasn1b](dumpasn1b) 
correctly displays Russian and Belarusian characters within `UTF8String` fields.

Issues and suggestions can be tracked on the
[Issues](https://github.com/bcrypto/bpki-impl/issues) tab.
