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

This code pattern is a sample auction Node.js based application that demonstrates storing and retrieving a base64 encoded and encrypted images on and from a Hyperledger Blockchain ledger. This application launches Hyperledger Fabric network and then starts the application as a REST API server built on top of NodeSDK APIs. The main goal of this application is to demonstrate leveraging encoding and encryption on a blockchain.   The use case to demonstrate this entails storing images of artwork on a blockchain for an art auction.  This model can be applied to other types of assets such as forms and videos. There are several approaches to storing the images:

1.	using IPFS (use paid version) or STORJ 
2.	creating a Hash of image and storing the file on s3 (use this if your use case is validating the non 
3.	converting the image to a Base64 string and store the string in a composer model

The third option was used in this pattern.  The Base64 command can be done on the command line or as part of a script. The command is available by default in OS X. The syntax is:

$ base64 –i <in-file> -o <outfile> 

One can also `cat` the input from a file.

By default, blockchain supports encryption, security and immutability. These are characteristics that fundamental for the art auction use case. When the developer has completed this code pattern, he or she will understand how to:
•	Set up a Blockchain network
•	Generate a base64 encrypted image and store it encrypted on the blockchain ledger
•	Query the chaincode to retrieve an image and store it in a public folder

We challenge you to try using this with other types of assets!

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
