## 17.06.2022
- Query methods: Input ID, output complete object
- Database models are correct?
- Use DTOs as RequestBodies and not Database Entity Models
- Documentation des Codes (For what is this method, what is the purpose, what is the input and output)
- Start with the Flutter UI
- Without **Hamburger menu** for Flutter UI (each page one functionality); Menu side by side
- If we deliver data to the client, use ResponseEntity<?> (compare in feedbacks GuidanceController)
- For each task (implemented stuff), create a new branch from ed-application (if inter-service communication is finished)

Florian:
- Ziplin
- Start of the Flutter UI without hamburger menu

Dongshen:
- Refinement of the implemented funtions (e.g., query: id as input and patientDto as output)
- Documentation of the code

Eike:
- Refinement of the implemented funtions (query: id as input and patientDto as output)
- Documentation of kafka functionalities

## 17.05.2022
TODO:
- Develop workflows
- Which client see what?
- What is the dataflow?
- Where it is stored?
- Feedback of Noel
24.05, 3 p.m. U9, Institute of Tropical Medicine and International Health, Berlin
PCR Monday(23.05) 10a.m.(selected) in Mitte

Discussion:
- Patient after ED, give guidance, qrcode, PDF
- Message from doctor to patient, and get feedback
- Reminder in backend Profile for patient
- register and qr-code
- doctor generate qr and patient get information
- real information with example provided next week
- usebility and security: API from hospital with http, server safety, 
- register methods: qr code, password, birthday
- generate qr code automaticlly, doctor print it, link with ID, and other information



## 13.05.2022
- Prototyp backend and client presented
- README.MD of backend changed
Example of Flutter HTTP-Request:
`Future<http.Response> createAlbum(String title) {
    return http.post(
        Uri.parse('http://localhost:8080/doctor/createDoctor'),
        headers: <String, String>{
        'Content-Type': 'application/json; charset=UTF-8',
        },
        body: jsonEncode(<String, String>{
        'firstname': Eike,
        'surname': Taegener,
        }),
    );
}`

## 06.05.2022
- Noel presented the questions on the first draft of a prototyp system
- Application used as information of the patient and information transmission between Patient and House doctor
- QR-Code on the side of the patients (Name, etc.)
- Get pdf-File if QR-Code is scanned --> Protection/Security
- Patient get pack of documents from the ED --> maybe digitalize (assume they have the data digital) --> get the data from the hospital system (KISS) --> patient can bring the data to the house doctor --> convert data in the application to pdf

**What framework?** --> Disadvantage and Advantage of different frameworks; Choose based on this research

**Backend deployment?** --> Externel server and install it, apply it to a server within the charité, they install everything that we need

## 03.05.2022

Problems with the german health system --> how to use it?
Telephonnumbers 117116; Hotlines unnkown --> provide them to the patient
UI for Doctors and Patients (costumizing)
Reduce number of patient in the ED (overcrowding)

Maybe visit of ED:
	May 24th, 3pm for one hour at charité

Patient sent feedback from App to database --> doctor can look them up
different recommandation based on problem

Task: Build prototyp with boxes and lists --> Recommandation --> creates QR-Code 
--> load it into application of patient --> display data

short questionnaire: How do you feel right now?, Do you take your pills?

diagram: 3 groups (doctor, app-management, patient), what should they see and do

Which framework do we want to use?
Doctor Interface --> Creates something in the application --> data get at on the Patient
interface

Docker-System

## 27.04.2022
- build from the information of the last system
	- What going on in the ED?; What is done in the ED?; Which information show we?

- First step 	QR-Code and Data (is established)
- Second step 	After the left of the ED
	- go to house doctor and find the reason because of the ED visit
	- some people don't go to house doctor; just to the ED
	- Frequently visitors
	- Guidlines --> Check up after two weeks after leaving of ED
	- Provide something digitaly and don't become frequently visitors
		- coming back because they don't go to the house doctor

- Maybe:
	- Application to lower the expense to go to doctor?
	- Provide information to patients such as near doctors, etc.?
	- Push-Up notification? (Ask about health?)
	- provide recommendations?
	- careful of advertising?

- Problems:
	- Not everyone has a smartphone --> diversity; provide different ways to get in touch with the house doctor
	- sociological problem --> motiviation of the patient to go to the house doctor
	- try to motivate them while they are leaving --> later they are lazy to make an appointment by the house doctor espicially 
		if they are healthy (better than before)
	- application need to be installed --> maybe a problem?
	- How get we Feedback that they are went to a doctor?
	- House doctor: How does he get the information, how the patient was treated?

==> Application for Patient prefered for the software project

Something similar that exists? --> Covid-App

Tasks:
	- What the next closes thing that exists there?
	- Who provided it?
	- What are their principels?
	- What requirements?
	- What should we used as architecture type?
	- Rust? / Swift? / Java? / Docker?
	- What input do we need?
	- What Diciplines are involved?
	- What problems could be occur?

- Data storages are disconnected --> rely on what the patient says the ED; no access to old data

- Scientific Teams --> Research
	- Analyze patient data; Maybe handling, maybe management?
	- What data are we allowed to use?

- Meeting at 3 o'clock