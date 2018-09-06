Welcome to the SecuringArt-using-Blockchain-DigitalCertificates wiki!
# Short Name

Securing Art using Blockchain Digital Certificates

# Short Description

This demonstrates a sample auction Node.js based application that stores base64 encoded and encrypted images on a Blockchain ledger and enables retrieving the same. This application launches Hyperledger Fabric network and then starts the application as a REST API server built on top of NodeSDK APIs.

# Offering Type

Emerging Tech (Blockchain + FinTech + IoT)

# Introduction

It was reported in the news recently that a multi-million dollar painting from Andy Warhol was tokenized and sold on Blockchain. This was a first of its kind. So the notion of this pattern becoming a reality is no longer outside the realm of possibilities. We have finally democratized the Art market!   This approach creates accessibility to non-traditional art collectors and enables art sellers to enter new markets – on a global scale. This app instantiates a local Blockchain network to store artwork images in digital format on the ledger. 

# Author

* Mohan Venkataraman
* Sandeep Pulluru 
* Ratnakar Asara

# Code

https://github.com/IBM/SecuringArt-using-Blockchain-DigitalCertificates

# Video

https://goo.gl/jH1uCQ

# Overview

xxxxxxx

# Flow

[architecture diagram](https://github.com/IBM/SecuringArt-using-Blockchain-DigitalCertificates/tree/master/readme-images/auction-diagram.png)

1. Teardown any existing networks, remove any existing containers or images lying around
2. Launch the Hyperledger Fabric network
3. Launch the Node.js application (Rest Server wrapper of top of the NodeSDK API)
4. Create the channel myChannel
5. Install and instantiate the auction chaincode
6. Invoke a transaction where the Node.js app transforms a base 64 encrypted image into a string format
7. Store the encrypted image image on the Blockchain ledger
8. Query ledger to get the image data by its imageID and save the image as a Thumbnail in a public folder

# Included components
* [Hyperledger Composer v0.19.4](https://hyperledger.github.io/composer/latest/) Hyperledger Composer is an extensive, open development toolset and framework to make developing blockchain applications easier
* [Hyperledger Fabric v1.1](https://hyperledger-fabric.readthedocs.io) Hyperledger Fabric is a platform for distributed ledger solutions, underpinned by a modular architecture delivering high degrees of confidentiality, resiliency, flexibility and scalability.

# Featured technologies

* [Hyperledger Node.js SDK](https://github.com/hyperledger/fabric-sdk-node)
* [jq](https://stedolan.github.io/jq/):  a lightweight and flexible command-line JSON processor
* [Docker](https://www.docker.com/): 17.09.x or higher
* [Docker Compose](https://docs.docker.com/compose/): 1.16.1 or higher
* [Node.js](https://docs.docker.com/compose/): v8.9.0 or higher

# Blog
https://belltane.wordpress.com/2017/03/27/storing-images-in-hyperledger-fabric-blockchain/

## Blog Title
Storing Images in Hyperledger Fabric (Blockchain)

## Blog Author
James Worthington
https://www.linkedin.com/in/james-worthington-0730337/

## Blog Content

https://belltane.wordpress.com/2017/03/27/storing-images-in-hyperledger-fabric-blockchain/

# Links
* [IBM Blockchain - Marbles demo](https://github.com/IBM-Blockchain/marbles)
* [Hyperledger Composer](https://hyperledger.github.io/composer/latest/index.html)
