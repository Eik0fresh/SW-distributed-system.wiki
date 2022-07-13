## What Framework do we use?

For the diagnosis: Map a guidance to a ICD-10 code

## Requirements
Login, Settings, QR-Code reader, PDF-converter, Security (JWT, Encryption, etc.), Informations about house doctor and hospital 

# Patient

```mermaid
  graph LR;
      Login with QR-code-->Get Diagnosis;
      Login with Email and birthday-->Get Diagnosis;
      Get Diagnosis-->Send Feedback;
      Get Diagnosis-->Link to Doctolib?;
```

# Doctor

```mermaid
  graph LR;
      Login-->Create Diagnosis;
      Login-->Get Feedback;
      Create Diagnosis-->Generate QR-code;
```


# CMS