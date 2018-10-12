# Repository Structure
MedBloc’s repository is structured as follows:
 
In the root directory, it contains 4 folders: composer-artifacts, hp-app, patient-app, web-app. The other files on the root directory are related to git.
 
## Composer-artifacts
The ‘composer-artifacts’ directory contains the files required to form the business network definition. They can be compiled into a .bna file and deployed on the blockchain ledger. This process is described in the README.
 
In the ‘models’ directory, there is a file called ‘nz.ac.auckland.cto’. “nz.ac.auckland” refers to the namespace given to our BND code. It follows the same principles as packages for Java or namespaces for C#. It is to organize and add an order of hierarchy to code in the BND. In our case, we only refer to one namespace. The CTO defines blockchain artefacts such as the assets, participants, transactions, events, and concepts.

In the lib directory, there is a file called logic.js. This file contains the logic of the transactions defined in the CTO.

In the test folder, there is a file called test.js which contains the unit tests that tests the correctness of the smart contracts’ code. There is also an encryption.js file. This file does not contain any unit tests. Instead, it provides encryption functions for the unit tests in the test.js file.
 
The permissions.acl file describes the access control rules using “rule” objects. Each rule must have a name, a description, a reference to the participant, the CRUD operation(s), a reference to the resources, the action to be taken, and the condition. The condition is optional and must be written as a JavaScript function that returns a Boolean value. The JavaScript function implicitly takes the participant and resource (described by the other fields) as input.
 
The queries.qry file defines SQL queries that can be used to read data from the blockchain ledger. The queries are defined using “query” objects. Each query object has a name, a description, and a SQL statement.
 
There is also a package.json file which describes the dependencies needed to build a Nodejs runtime to run the unit tests.
 
The bash script files, QuickDeploy.sh and QuickUpgrade.sh, are provided to deploy and upgrade the blockchain network. QuickDeploy tears down any pre-existing Fabric blockchain networks, starts a new one, compiles the current directory into a bna file, installs the bna file on the blockchain network, creates and imports the admin card, then finally pings the blockchain network to see if the network is running and if the card has been successfully imported.
## Web-app
The “web-app” contains the files which make up the admin portal.
 
Index.html describes the main screen of the app. There is only 1 web page on the web app. Within the js folder, there is an angular-module.js file. This file serves as the Angular controller of the web app defined in index.html. The controller is responsible for sending data to the blockchain, fetching data from the blockchain, instantiating modals and their respective controllers, and listening to web sockets for events. It also stores the states of the current web app.
 
The other js and HTML files on the root web-app directory correspond to modals. The add records modal and controller, form a modal for users to input details of a record. Its controller marshals the data input into a JSON file and sends it to the blockchain.  The crypto modals show after a patient or an HP is created.  

The crypto modal and controller forms the modal where the user can download the patient key and/or public-private key pairs generated for that particular participant. The controller is not responsible for generating the keys itself. That information is passed in as a state by the main angular controller when the modal is instantiated.
 
The patient modal and controller form the modal where the user can input details for a new patient that will be created. The controller is responsible for marshalling the data into a JSON file and sending it to the blockchain. It is also responsible for generating the patient key and public key pairs. After submitting the patient details, it then returns those objects back to the main angular controller and closing itself. The angular controller will instantiate the crypto modal after it detects that the patient modal has closed.
 
The record modal and controller form the modal where the admin may view all records belonging to a patient. The controller is responsible for fetching all records from the blockchain and decrypting the records, via encryption.js.
 
There is no modal and controller file for adding HP details, as this is handled by the main controller and index.html.
 
In the js folder, it also includes the encryption.js, which holds a series of cryptography functions which rely on CryptoJS. The encryption.js file has functions to stretch password, generate salts, generate RSA asymmetric keys, generate symmetric keys, and asymmetrically and symmetrically encrypts or decrypts data.
The jsencrypt folder contains the library code for asymmetric encryption. Sjcl.js contains code from the Stanford encryption library which we no longer use. Finally, jquery.json-viewer.js is a library, used by angular-module.js, to display JSON files intuitively on the web browser.
 
In the css folder, it contains several stylesheets. Style.css styles the index.html. Card.css is applied to index.html as well. modal.css styles each of the individual modals.
 
The bower_components, which is the repository for the bower package manager, contains the library packages of angular (AngularJS) and ng-websocket, which is required to listen to sockets on an Angular controller.
 
## Hp-app
The hp-app is the web portal for the healthcare providers. This directory was originally forked from the web-app. Unlike the web-app, there are two web pages, controlled under one controller. Index.html only contains library import statements (in the HTML head) and defines the main Angular controller. Login.html corresponds to the login page. Users first see the login page when they load the app. After successful login, they are presented with the main page, described by main.html. In angular-module.js, it now contains angular service modules and angular configuration modules in addition to the angular controller. Angular config handles the routing for the web pages. It routes the login screen to the main screen (and back) - providing that the login conditions are met. The angular service modules store states common to the login screen and main page. These states are the user’s id, and their cryptography materials (private key). The controller behaves similarly to the main controller on the web-app. It is responsible for fetching different resources from the blockchain, decrypting data if needed, invoking transactions on the blockchain, listening to web sockets and instantiating modals.
 
Apart from the files described above, files in this directory behave the same as files with the same name on the web-app.
 
## Patient-app
The patient-app is the web portal for the patients. This directory was, like the hp-app, is forked from the web-app. All files in this directory behave in the same way as files with the same name in the hp-app. The only major difference between this app and the hp-app is that the main controller, defined by angular-module.js, is tuned for what patients can do. It also has fewer modals to instantiate.
