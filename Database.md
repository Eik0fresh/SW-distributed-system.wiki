Old proporsal:
We need different data. Following four objects are needed: Patient, Doctor, Diagnosis, Feedback. Each of these objects have different attributes:
* **Patient**: Firstname, Surname, Sex, Birth date, Contact (Mail or Telephone)
* **Doctor**: KH (Center), Firstname, Surname, Mail
* **Diagnosis**: Patient, Doctor, Diagnosis, (Guidance), Date
* **Feedback**: Diagnosis, Feedback, Date, Guidance

Changes:
* Diagnosis --> Request KIS with ID --> get the information --> don't save within extra system <-- "Arztbrief" (*Maybe with ICD- and OPS-Codes*)
* Feedback --> additional informations (Guidance, Feedback, etc.)
* Feedback: all informations to patients, guidance, house doctor visit? 
* automatic questions from system to patient (after a week or so)

New proporsal:
* **Patient**: Firstname, Surname, Sex, Birth date, Contact (Mail or Telephone)
* **Doctor**: KH (Center), Firstname, Surname, Mail
* **KH_Center**: location, name
* **Diagnosis**: Data of the KIS (in this db just a ID)
* **Guidance**: Guidance
* **Feedback**: Feedback
* **Questions**: Question, Format
* **Answers**: Answer

## Definition of tables
**Patient** is the database table to store the data of the patient. These data are gathered from the KIS in first place. The patient can change data in the application (e.g., mail). The synchronization of the local patient and the KIS-patient is realized with a same, unique key for both systems.

**Doctor** is the databse table to store the data of the doctor. The data are gathered of the KIS. A center (ED) is mapped to each doctor. The doctor can change data in the application (e.g., mail).

**ED_Center** defines the center, where the ED is (e.g., Campus Virchow Klinikum, Campus Benjamin Franklin, Campus Charité Mitte)

**Diagnosis** contains the ID of the KIS related diagnosis. We do not store data separatly in our system. If the patient wants to receive his diagnosis, the systems checks the ID of our system with the ID of the KIS system and sends these data to the patients end-device.

**Guidance** is the table to store all guidance for the patient which are given of the doctor. To this guidance, the patient can create feedback.

**Feedback** is the table to store the feedback of the patient for the guidance of the doctor.

**Questions** contains questions which can be asked to patients, that are not following the recommendation of the ED doctor (compare Guidance). The patient is asked questions about his state and the system then either proceed the answers and creates recommendations or sends the answers to the doctor, linked to the Guidance.

**Answers** is the table to store the answers to the questions. Maybe useless, because we don't store the data because we automatically proceed them in the backend system. _Need to be clarified_

## ER-Diagram
Diagnosis and doctor pulled from the system KIS

Different versions are presented. --> How the database changed over time.
#### Version #2
![ER-Database](https://user-images.githubusercontent.com/39055879/169486481-82e69325-9558-4c7c-a1dd-068ee19ac912.jpg)

#### Version #1
![ER-Database](https://user-images.githubusercontent.com/39055879/169038750-2c0920a3-09ee-46e7-b762-1accfef962ed.jpg)

## Relational model
For the relational model, we have two approaches which are based on the architecture of the backend system:

### Microservices-based architecture (used)
Different versions are presented. --> How the database changed over time.

#### Version #2
For a microservices-based architecture we assign a database to each service. For this application, we could have three databases/services (Patient, Doctor, Diagnosis, Feedback).
_(feedbacks.feedback means database schema feedbacks and database table feedback)_
![RelationalModel-Database-Micro](https://user-images.githubusercontent.com/39055879/169492108-85b6bd04-6970-4576-a6af-281cfe53c255.jpg)


#### Version #1
For a microservices-based architecture we assign a database to each service. For this application, we could have three databases/services (Patient, Doctor, and Diagnosis).
![RelationalModel-Database-Micro](https://user-images.githubusercontent.com/39055879/169094988-31961bcf-ade6-4174-9fd6-46a8cc9a8964.jpg)

### Monolithic webservice (unused, archived)
For a monolithic webservice we need a "big" database to store and query data.
![RelationalModel-Database](https://user-images.githubusercontent.com/39055879/169040802-a659ec97-f103-44aa-9154-3418125c083f.jpg)

