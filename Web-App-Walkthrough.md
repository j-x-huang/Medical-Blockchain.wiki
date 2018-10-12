# Web App Walkthrough
## Admin Web App
### Patients Tab
![patients_tab](https://github.com/j-x-huang/Medical-Blockchain/blob/master/images/admin_patient.png)
Click on the “Add Patient” button to create a new patient. This will bring up a patient creation modal. Fill in the details on the form. The asterisk (*) indicates required fields.
Click on "Submit" to add the patient or press the “x” button to exit the modal. If the patient details are successfully added, then a cryptography modal will show up afterwards.
![crypto](https://github.com/j-x-huang/Medical-Blockchain/blob/master/images/admin_keys.png)
Click on the “Download” button to download a copy of each of the keys. This will be required to be given to the real-world patient you created it for. Exiting the modal means that the keys will be lost forever. A dialog popup will warn you of this before you exit the modal.

On the Patient tab, you can see a table of all participants registered on the blockchain. Click on “Get Patients” to refresh the details of the table. On the “Options” column, you may edit or delete the specific patient. You may also view their records or add new records for them. 

Click on the minus (“-”) symbol to delete the patient.

Click on “Edit” to edit the patient. You will be presented with a similar form as the “Add Patient” form, but you are not able to edit the person's ID.

Click on “View Records” to view all the patient's records. Use the toggle buttons to view a specific type of records. The records are presented below the buttons in a series of “cards”. The colour of the toggleable buttons and the cards are related.

To add the record for the patient press the plus button (“+”). You will be presented with a form to add the details of the medical records. Again the asterisk means that the field is mandatory. Please select a record type before you submit.
An “operation successful” popup will appear if a record has been successfully submitted.

_Note:_ Editing and viewing records are normally performed by the patient's healthcare provider (on their web app), rather than by the admin.

### Healthcare Providers Tab
![hp_tab](https://github.com/j-x-huang/Medical-Blockchain/blob/master/images/hp_hp.png)
On the Healthcare Provider (HP) tab click on “Add Healthcare Provider” to add an HP to the blockchain. This will bring up an HP creation modal. Fill out the required fields and press Submit to add the HP.

Like Patient Creation, a cryptography modal will show. Press “Download” to download the private key (no patient keys are generated). This key should be distributed to the associated HP.

Press “Get Healthcare Providers” to refresh the HP table.

On the “Options” column there is only 1 option to delete the HP. Press the minus symbol (“-”) to delete the HP.

### Uploading keys
![upload_keys](https://github.com/j-x-huang/Medical-Blockchain/blob/master/images/admin_key.png)
On the top of the page, it shows a “Choose file” upload button. Click on this button to upload (via the file navigator) either the patient key or private key onto the client. The same button is used to upload both files as the web client looks for the correct file extension. A key has been successfully uploaded onto the web client if the string of the key shows on the web page.

### Transactions Tab
![transactions](https://github.com/j-x-huang/Medical-Blockchain/blob/master/images/admin_transactions.png)

Transactions tab have some test functions for developers. You can generate a new patient key by clicking on “Generate”. The patient key will show underneath the button.

You may also decrypt an encrypted patient key by adding the encrypted patient key to the “encryptedKey” input form, and decrypting it using the private key which you uploaded, by clicking on “Decrypt.”

### Response data
![response](https://github.com/j-x-huang/Medical-Blockchain/blob/master/images/admin_res.png)
The response data module shows the raw JSON data sent from the REST server to the client web app. The response message of all requests (CRUD operations and transaction) to the REST server is shown in this module. This module is for development purposes only.

## Healthcare Provider’s Web App
### Login Menu
![hp_login](https://github.com/j-x-huang/Medical-Blockchain/blob/master/images/hp_login.png)
Type in the participant’s ID, where it asks for the Health Provider ID.

Click on the "Browse" button for the button to upload the private key.

All information must be correctly supplied. Additionally, the web app will contact the blockchain to see if the participant exists. If the login is successful, you will be redirected to the main screen.


### Home
![hp_home](https://github.com/j-x-huang/Medical-Blockchain/blob/master/images/hp_identity.png)
The “Home” tab shows the healthcare provider’s details. Click on the “Refresh” button to reload the details.


### Patient
![hp_patient](https://github.com/j-x-huang/Medical-Blockchain/blob/master/images/hp_patient.png)
The “Patient” tab lists all the patients that gave you the consent to access their health records.

Click on “View Records” to view all the patient health records. Use the toggle buttons to view a specific type of record. The records are presented below the buttons in a series of “cards.” The colour of the toggleable buttons and the cards are related.
![hp_records](https://github.com/j-x-huang/Medical-Blockchain/blob/master/images/hp_records.png)
![hp_records2](https://github.com/j-x-huang/Medical-Blockchain/blob/master/images/mike2.png)
To add the record for the patient press the plus button (“+”). You will be presented with a form to submit the details of the medical records. Again the asterisk means it field is mandatory. Please select a record type before you submit.
An “operation successful” popup will appear if a record has been successfully submitted.

Click on the “Refresh” button to reload the details.

### Request Sharing
![hp_req](https://github.com/j-x-huang/Medical-Blockchain/blob/master/images/hp_req.png)
Here you can submit a record-sharing/consent request to a patient. To do so, type the patient’s ID in the field provided, then press “Submit”.

### Notification
![hp_noti](https://github.com/j-x-huang/Medical-Blockchain/blob/master/images/hp_noti2.png)
Here you can view notifications about patients who shared their patient key with you (gave consent) and patients who revoked their consent from you. A red exclamation mark will show on the navigation bar when you receive a new notification. This can be dismissed by clicking on the icon. Notifications can only be received if the healthcare provider web app was running when the request was made.

Click on the “Refresh” button to reload the details.

_Note:_ On the screenshots you may have noticed a "Patient Keys" tab. This is no longer there, as it was used for testing purposes to show the unencrypted patient keys.

## Patient’s Web App
### Login Menu
![patient_login](https://github.com/j-x-huang/Medical-Blockchain/blob/master/images/patient_login.png)
Type in the participant’s ID, where it asks for the Patient ID.

Click on the first "Browse" button to upload the patient key.

Click on the second "Browse" button to upload the private key.

All information must be correctly supplied. Additionally, the web app will contact the blockchain to see if the participant exists. If the login is successful, you will be redirected to the main screen.

### My Details
![patient_id](https://github.com/j-x-huang/Medical-Blockchain/blob/master/images/patient_identity.png)
The “My Details” tab shows the patient’s details.
On the “Actions” column there exists an Edit button. Pressing that opens a modal, where patients are able to change their details. Press “Update” to submit the changes or press “x” to close the modal. Upon successful submission, an "operation successful" dialog popup will show.

Click on the “Refresh” button to reload the details.

### My Records
![patient_records](https://github.com/j-x-huang/Medical-Blockchain/blob/master/images/patient_records.png)
My Records shows all your records. Click on the toggleable buttons to view specific types of records.

Click on the “Refresh” button to reload the details.

### Notifications
![patient_noti](https://github.com/j-x-huang/Medical-Blockchain/blob/master/images/patient_noti.png)
Here you can view notifications about HPs who have requested to view your records. You can click on “Share” to share your patient key with the specified HP. A red exclamation mark will show on the navigation bar when you receive a new notification. This can be dismissed by clicking on the icon. Notifications can only be received if the patient web app was running when the request was made.

Click on the “Refresh” button to reload the details.

### My Shared Keys
![patient_shared_keys](https://github.com/j-x-huang/Medical-Blockchain/blob/master/images/patient_shared_keys.png)
Here you can view details of all HPs who you have shared your key with. You may also manually share your patient key with a specific HP. To do so, type the HPs ID in the field provided, then press “Share.” To find the ID of the HP, look in the Healthc Provider Directory tab.

In the table, it shows the details of the HPs. In the “Options” column there is a button to revoke the consent given to the HP. Clicking on “Revoke” means that the HP will be no longer able to view your records or make records for you again.

Click on the “Refresh” button to reload the details.

### Health Provider Directory
![patient_directory](https://github.com/j-x-huang/Medical-Blockchain/blob/master/images/patient_directory.png)
The tab shows the details of all healthcare providers on the blockchain.

Click on the “Refresh” button to reload the details.
