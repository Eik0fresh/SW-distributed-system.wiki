# Spring Cloud Gateway
[Spring Cloud Gateway Documentation](https://cloud.spring.io/spring-cloud-gateway/reference/html/#tls-and-ssl)

We are using Spring Cloud Gateway. Special features:
* Routing
* Can be extended with Spring Consul (Service discovery tool)
* SSL/TLS possible
* HTTP/HTTPS request forwarding possible
* End-Point for the client side
* Backend can implemented in any way (URLs need to match)

## Example
Example implementation of a Spring Cloud Gateway is in the git-repository [KafkaSpringDebeziumDemo Repository](https://github.com/Eik0fresh/KafkaSpringDebeziumDemo)

### More details
The gateway needs to be a service. Each service depends on the gateway. The service needs an own dockerfile and wait-for-it.sh file.

Implementation of a redirect (based on the example above):
`return builder.routes().route("persons", p -> p.path("/person/**").uri("lb://demo-service/")).build();`

* `p.path("/person/**)` defines the pattern of the URL, which is delivered to the gateway. All HTTP-Request which starts with `"/person/"` are redirect to the corresponding service, that is defined in `uri("")`
* `.uri("lb://demo-service/")` defines the service to which the HTTP-Request is redirected