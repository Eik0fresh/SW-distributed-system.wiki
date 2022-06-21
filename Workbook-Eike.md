Add all your done work and experiences, as well as your researches. This informations then are used to create the report at the end of the semester. Add the presentations, created Images, created Files, and more too.

**Demonstration Videos:** https://drive.google.com/drive/folders/1mTzI0jLa3xFfoy8Z4mnu8wJ2DNhl1s15?usp=sharing

# Prototyping
Everything of the prototyping process.

Flutter: CORS-Error --> https://stackoverflow.com/questions/65630743/how-to-solve-flutter-web-api-cors-error-only-with-dart-code
## Backend
- Small issues with git. Do not let me create the branch for the backend issue in git --> Problem with name conventions
- Creating RestControllers to receive and proceed HTTP-Requests
- Annotation @ResponseBody --> creates automatically a JSON object as Response

## Occured problems:
- http-request could not send if the http is missing
- Connection between prototyp frontend and backend due to falsly implemented request bodies
- Deployment problems due to wired clone of the project

## New learned:
- If API are implemented, clear definition needed
- Http request with Json to API --> automatically convertion from json to object, if attributes match

## API
All methods are for the prototyp. They are **not** a complete representation of the final product.
### Create Patient
| | Value |
| ----------- | ----------- |
| URL| http://localhost:8080/patient/createPatient|
| Method| POST |
| Input | {"firstname": "Eike","surname": "Taegener"} |
| Output| patient ID of the created patient|

### Create Feedback
| | Value |
| ----------- | ----------- |
| URL| http://localhost:8080/patient/createFeedback|
| Method| POST |
| Input | {"patient_id": 0,"diagnosis_id": 0,"feedback": "Die Behandlung war super angenehm. Gerne wieder!"}|
| Output| ID of the created Feedback|

### Create Doctor
| | Value |
| ----------- | ----------- |
| URL| http://localhost:8080/doctor/createDoctor|
| Method| POST |
| Input | {"firstname": "Eike","surname": "Taegener"} |
| Output| doctor ID of the created doctor|

### Get Feedback
| | Value |
| ----------- | ----------- |
| URL| http://localhost:8080/doctor/getFeedback?doctor_id=0|
| Method| GET|
| Input ||
| Output| class FeedbackDto {Long patient_id; Long diagnosis_id; String feedback}|

### Create Diagnosis
| | Value |
| ----------- | ----------- |
| URL| http://localhost:8080/diagnosis/createDiagnosis|
| Method| POST |
| Input | {"patient_id": 0,"doctor_id": 0,"diagnosis": "Test diagnosis for patient"}|
| Output| ID of the created diagnosis|

## Architecture
The architecture of the prototyped services is presented in the following figure. It consists of a Controller to receive the HTTP-Requests of the Client. If many different services are planed, Kafka could be used to establish the communication between the different microservices. The use of Debezium is just an idea, if we want to share data between potential different microservices.
![microserviceArchitecture](https://user-images.githubusercontent.com/39055879/167125241-8caa4fba-2ba0-4624-a451-6f7fbe883af6.jpg)
[Monolitic vs microservice-based architecture](https://docs.google.com/document/d/1iRX05nvjAqwiMf1KOmNum61TR32-bJog8z2o9kqkJe0/edit?usp=sharing)

### Database
The database would be implemented with PostgreSQL. Database schema is added later.

### Deployment
The backend would be deployed locally with Docker. Each database and service would have own containers.