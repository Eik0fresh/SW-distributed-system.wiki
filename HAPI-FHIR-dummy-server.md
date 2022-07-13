# HAPI FHIR dummy server
This server is publicly open and can be accessed from everyone. It uses the **FHIR-standard R4**.

- [HAPI FHIR Interface](http://hapi.fhir.org/)
- [Documentation of HAPI FHIR](https://hapifhir.io/hapi-fhir/docs/)

## Data:
- DiagnosticReport.class --> Diagnostische Maßnahmen
  - Contains Observation.class, Patient.class
- Condition.class --> Diagnosis

## Implications for our project
We need to gather data of the KIS (Krankenhaus InformationsSystem). For that, we have to use the FHIR-standard as well. To use the FHIR-standard we have to add four different maven projects to the pom.xml:
`
<dependency>
<groupId>ca.uhn.hapi.fhir</groupId>
<artifactId>hapi-fhir-structures-dstu2</artifactId>
<version>6.0.1</version>
</dependency>
<dependency>
<groupId>ca.uhn.hapi.fhir</groupId>
<artifactId>hapi-fhir-structures-r4</artifactId>
<version>6.0.1</version>
</dependency>
<dependency>
<groupId>ca.uhn.hapi.fhir</groupId>
<artifactId>hapi-fhir-client</artifactId>
<version>6.0.2</version>
</dependency>
<dependency>
<groupId>org.apache.httpcomponents</groupId>
<artifactId>httpclient</artifactId>
<version>4.5.13</version>
</dependency>`

Many standard features have to be added as @Bean, so they are only initialized only once and within the starting process.
We can, if we gather an object, access the data, that we are need.

## Access example:
    @GetMapping("/fhir/{surname}")
    @ResponseStatus(HttpStatus.OK)
    public ResponseEntity<?> handleFHIR(@PathVariable String surname) throws IOException {
        IParser parser = fhirContext.newJsonParser();
        IGenericClient client = fhirContext.newRestfulGenericClient("http://hapi.fhir.org/baseR4/");
        
        // Invoke the client
        Bundle bundle = client
                .search()
                .forResource(Patient.class)
                .where(Patient.FAMILY.matches().value(surname))
                .returnBundle(Bundle.class)
                .execute();
        String serialized = parser.encodeResourceToString(bundle);
        List<IBaseResource> patients = new ArrayList<>(BundleUtil.toListOfResources(fhirContext, bundle));
        String ser = parser.encodeResourceToString(patients.get(0));
        Patient patient = parser.parseResource(Patient.class, ser);
        return new ResponseEntity<>("Patient name: " + patient.getName().get(0).getFamily(), HttpStatus.OK);
    }

We accessing the HAPI FHIR test server and gather all patients with the family name, that we are put into the URL. We only interested in the first patient with this family name. Additionally we response with the family name and the HttpStatus code OK.