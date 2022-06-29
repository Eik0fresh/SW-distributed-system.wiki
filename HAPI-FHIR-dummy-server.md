- [HAPI FHIR Interface](http://hapi.fhir.org/)
- [Documentation of HAPI FHIR](https://hapifhir.io/hapi-fhir/docs/)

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