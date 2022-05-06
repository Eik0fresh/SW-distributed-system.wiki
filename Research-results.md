# Messaging service
Sending a notification to the patient, such that he do not forget to make an appointment or to answer some question for us (to gather feedback for the doctor)

## Backend
3 Approaches:
- mail
- SMS
- Web Push Notification

### mail
Assumption:
- We have the number and approval of the patient
- We have a mail server, that we can use
Workflow: Get mail-address --> create mail with a template engine --> send mail --> user
### SMS
- Assumption: We have the number and approval of the patient
- Workflow: Use number --> create message --> send it to a API of a SMS-Server --> user

### Web Push Notification


## Framework
<p>a short comparison between react and flatter (and 2 other) <\p>
<p>https://docs.google.com/document/d/1-H4izUjVYJLSBScF9gfq1SJqJdrXrD3_kDW4IEVnRug/edit?usp=sharing<\p>