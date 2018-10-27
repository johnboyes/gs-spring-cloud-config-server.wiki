### Useful configuration options

* Expose more health information (at `/actuator/health`): `management.endpoint.health.show-details=always`

  e.g. `mvn spring-boot:run -Dmanagement.endpoint.health.show-details=always`

* Customising the health indicator: http://cloud.spring.io/spring-cloud-config/single/spring-cloud-config.html#_health_indicator