On the 19th of may, we had a group meeting (Noel, Dongshen, Florian, Eike), where we defined (non-) functional requirements. The requirements are all described and may extended with a workflow diagram, or something else. The requirements should be desribed in such a way, that a new developer can understand what the need is.

# Requirements
The requirements are grouped into functional (functionalities) and non-functional (e.g., security). Each requirement then is derived into issues/stories. These are then used to implement the requirement in a coordinated way.

## Functional
* Doctor creates patient
* Doctor creates guidance
* Diagnosis pulled from KIS (Krankenhaus-Informationssystem)
* Doctor creates QR-Code, scan by patient
* Patient gets guidance, and diagnosis (KIS), general information (numbers 116, 117, etc.)
* Patient can creates a pdf-file based on the diagnosis
* Patient receives reminder based on guidance (special questions ("Schmerzmitteleffizienzabfrage"))
* Patient sends feedback (based on the guidance)

Maybe:
* Patient creates QR-Code --> scanned by ED-entry (shortcut)

## Non-functional
* Patient do not create twice (interna ID of KIS), use maybe hashCode() --> own system and KIS the same
* Data-security
* encryption/SSL, JWT (Connection with KIS --> JWT send to device --> used to authenticate)
* Usability

# Overview of the interaction of different parts
![Graphically-Overview](https://user-images.githubusercontent.com/39055879/172328420-62ed18ca-5540-4502-9647-24ec027fcf85.jpg)

