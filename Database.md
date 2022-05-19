# Database
We need different data. Following four objects are needed: Patient, Doctor, Diagnosis, Feedback. Each of these objects have different attributes:
* **Patient**: Firstname, Surname, Sex, Birth date, Contact (Mail or Telephone)
* **Doctor**: KH (Center), Firstname, Surname, Mail
* **Diagnosis**: Patient, Doctor, Diagnosis, (Guidance), Date
* **Feedback**: Diagnosis, Feedback, Date, Guidance

Changes:
* Diagnosis --> Request KIS with ID --> get the information --> don't save within extra system <-- "Arztbrief"
* Feedback --> additional informations (Guidance, Feedback, etc.)
* Feedback: all informations to patients, guidance, house doctor visit? 
* automatic questions from system to patient (after a week or so)


## ER-Diagram
Diagnosis and doctor pulled from the system KIS

![ER-Database](https://user-images.githubusercontent.com/39055879/169038750-2c0920a3-09ee-46e7-b762-1accfef962ed.jpg)

## Relational model
For the relational model, we have two approaches which are based on the architecture of the backend system:

### Microservices-based architecture (used)
For a microservices-based architecture we assign a database to each service. For this application, we could have three databases/services (Patient, Doctor, and Diagnosis).
![RelationalModel-Database-Micro](https://user-images.githubusercontent.com/39055879/169094988-31961bcf-ade6-4174-9fd6-46a8cc9a8964.jpg)

### Monolithic webservice (unused, archived)
For a monolithic webservice we need a "big" database to store and query data.
![RelationalModel-Database](https://user-images.githubusercontent.com/39055879/169040802-a659ec97-f103-44aa-9154-3418125c083f.jpg)

