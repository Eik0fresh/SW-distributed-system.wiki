
Questions by Noel:
- patient registers after scanning qr code, thus he/she might be able to click "consent to data collection" at the same time?
- doctor requests specific feedback, meaning he/she can decide what feedback to collect from patient(s)
- admin: this might be tricky but would it be possible to have a "cms" that allows the admin to create new feedback elements for the doctor to send out or edit old elements? One element example would be "medication usage" or "pain score"

# Prototype for client

Client Workflow

```mermaid
graph LR;
    Homepage-->Doctor;
    Homepage-->Patient;
    Patient-->PatientSignup;
    Patient-->PatientLogin;
    Patient-->Help;
    PatientLogin-->PatientHomepage;
    PatientHomepage-->SendFeedback;
    PatientHomepage-->PatientInformation;
    Doctor-->DoctorLogin;
    DoctorLogin-->DoctorHomepage;
    DoctorHomepage-->CreateDiagnosis;
    DoctorHomepage-->GetFeedback;
```
# Micro Service Framework
![microservice](https://user-images.githubusercontent.com/104637476/170943180-57f65c78-8a57-44fb-9764-6a61f58bdbaa.png)