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
a short comparison between react and flatter (and 2 other) [here](https://docs.google.com/document/d/1-H4izUjVYJLSBScF9gfq1SJqJdrXrD3_kDW4IEVnRug/edit?usp=sharing). After short discussion, we will use flutter+dart for client development.

# QR Code
Based on Google's libraries flutter_barcode_scanner(https://pub.dev/packages/flutter_barcode_scanner) and barcode(https://pub.dev/packages/barcode), which is an open-source, multi-format 1D/2D barcode image processing library implemented in Java, with ports to other languages, to achieve QR-code scanning, generating, decoding or other functions we need.
 
## Patient
- Register personal information(scan or just click button)?
- Generate QR-code to store patients' information
- Scan QR-code printed by doctors to get guidline or digital documents in pdf?

## Doctor
- scan patients' QR-code to get their information
- Generate QR-code to store suggestions to patients?


