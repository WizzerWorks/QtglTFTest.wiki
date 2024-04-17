
These instructions describe how to construct documentation for browsing the glTF Schema.

## Dependencies

1. Ubuntu 14.04 64-bit Linux
2. Node.js, version 0.10.25
3. Matic (https://github.com/mattyod/matic)
4. Jade, version 1.11.0 (https://www.npmjs.com/package/jade)

## Installation Instructions for Json Schema For Humans

This section provides information on how to generate HTML documentation for the glTF 1.0 and glTF 2.0 specifications using the Open Source tool, **Json Schema for Humans**.

### Install Python
TBD

### Retrieve glTF 1.0 JSON schema
TBD

### Install and Configure Json Schema for Humans
TBD

### Run Json Schema for Humacs
TBD

## Installation Instructions for matic [Deprecated]

This section provides information on how to generate HTML documentation for the glTF 1.0 specification using the Open Source tool, **matic**.

### Install Node.js  

To install Node.js, type the following command in your terminal:

`$ sudo apt-get install nodejs`

Then install the Node package manager, npm:

`$ sudo apt-get install npm`

Create a symbolic link for node, as many Node.js tools use this name to execute.

`$ sudo ln -s /usr/bin/nodejs /usr/bin/node`

Now you should have both the Node and npm commands working:

    $ node -v  
    v0.10.25  
    $ npm -v  
    1.3.10

### Retrieve glTF 1.0 JSON schema  

`$ git clone https://github.com/KhronosGroup/glTF.git`

Copy the 1.0 schema files ('_*.schema.json_' files located under '**1.0/schema**' directory) to a working directory.

### Install and Configure Matic

Matic is a build tool for generating HTML documentation from JSON schemas

Install the Node.js matic package:

`$ sudo npm install -g matic`

### Install Jade

`$ sudo npm install -g jade`

## Run Matic

In the working directory, do

`matic`
