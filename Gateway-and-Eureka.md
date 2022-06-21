# Spring Cloud Gateway
[Spring Cloud Gateway Documentation](https://cloud.spring.io/spring-cloud-gateway/reference/html/#tls-and-ssl)

We are using Spring Cloud Gateway. Special features:
* Routing
* Can be extended with Spring Consul (Service discovery tool)
* SSL/TLS possible
* HTTP/HTTPS request forwarding possible
* End-Point for the client side
* Backend can implemented in any way (URLs need to match)

# Spring Cloud Netflix - Eureka
[Service Registration and Discovery with Eureka](https://spring.io/guides/gs/service-registration-and-discovery/)

We are using Eureka. Special features:
* Easy registration of the services to Eureka
* UI
* Simple usage

## Details
To provide a functional gateway and a correct redirect within the microservices-based architecture, the gateway needs to be service. Each service of the microservices-based backend, that is accessed via the gateway, needs to be registered by Eureka (the gateway too). Otherwise, the redirect of the HTTP-Request is not working (service can not be found). Before the requests can send to the gateway, the system needs to boot up and each service needs to register themself (take ~20 seconds).

The destiny URL needs to contain the name of the docker container because all services are running within docker and can not be accessed via localhost.

### Implementation of a redirect (based on the example above):
`return builder.routes().route("persons", p -> p.path("/demo/**").uri("lb://demo-service/")).build();`

* `p.path("/demo/**)` defines the pattern of the URL, which is delivered to the gateway. All HTTP-Request which starts with `"/person/"` are redirect to the corresponding service, that is defined in `uri("")`
* `.uri("lb://demo-service/")` defines the service to which the HTTP-Request is redirected

### Annotation for Eureka server and Eureka client
Eureka needs an server, where all clients can connect to. This server is indicated through the annotation `@EnableEurekaServer`. The clients are indicated with the annotation `@EnableEurekaClient`.

### Necessary changes on the host system
Before the system is started the following DNS entries should be set:

DNS Name: ed-gateway, IP: 127.0.0.1

windows: https://support.managed.com/kb/a683/how-to-modify-your-hosts-file-so-you-can-work-on-a-site-that-is-not-yet-live.aspx
linux: https://www.tecmint.com/setup-local-dns-using-etc-hosts-file-in-linux/
macos: https://www.mactip.net/how-to-edit-the-hosts-file-on-a-mac/

## Lessons Learned
* Each service and the gateway need to be registered within the service discovery module
* The redirected URLs are not matched with localhost. Instead use the container name
* Documentation is your best friend
* Short demo program (here a demo service) are useful to test the functionalities
* Containerized services are not accessable with localhost from another containerized service