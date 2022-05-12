Add all your done work and experiences, as well as your researches. This informations then are used to create the report at the end of the semester. Add the presentations, created Images, created Files, and more too.

# Prototyping
Everything of the prototyping process.
## Backend
- Small issues with git. Do not let me create the branch for the backend issue in git --> Problem with name conventions
- Creating RestControllers to receive and proceed HTTP-Requests
- Annotation @ResponseBody --> creates automatically a JSON object as Response

## API
All methods are for the prototyp. They are **not** a complete representation of the final product.
### Create Patient
| | Value |
| ----------- | ----------- |
| URL| localhost:8080/patient/createPatient|
| Method| POST |
| Input | class PatientDto {String firstname; String surname}|
| Output| patient ID of the created patient|

### Create Feedback
| | Value |
| ----------- | ----------- |
| URL| localhost:8080/patient/createFeedback|
| Method| POST |
| Input | class FeedbackDto {Long patient_id; Long diagnosis_id; String feedback}|
| Output| ID of the created Feedback|

### Create Doctor
| | Value |
| ----------- | ----------- |
| URL| localhost:8080/doctor/createDoctor|
| Method| POST |
| Input | class DoctorDto {String firstname; String surname}|
| Output| doctor ID of the created doctor|

### Get Feedback
| | Value |
| ----------- | ----------- |
| URL| localhost:8080/doctor/getFeedback|
| Method| POST |
| Input | class GetFeedbackDto {Long patient_id; Long diagnosis_id}|
| Output| class FeedbackDto {Long patient_id; Long diagnosis_id; String feedback}|

### Create Diagnosis
| | Value |
| ----------- | ----------- |
| URL| localhost:8080/diagnosis/createDiagnosis|
| Method| POST |
| Input | class DiagnosisDto {Long patient_id; Long doctor_id; String diagnosis}|
| Output| ID of the created diagnosis|

## Architecture
The architecture of the prototyped services is presented in the following figure. It consists of a Controller to receive the HTTP-Requests of the Client. If many different services are planed, Kafka could be used to establish the communication between the different microservices. The use of Debezium is just an idea, if we want to share data between potential different microservices.
![microserviceArchitecture](https://user-images.githubusercontent.com/39055879/167125241-8caa4fba-2ba0-4624-a451-6f7fbe883af6.jpg)

### Database
The database would be implemented with PostgreSQL. Database schema is added later.

### Deployment
The backend would be deployed locally with Docker. Each database and service would have own containers.