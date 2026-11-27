# Serverless Job Tracker

*Prueba de concepto de backend y organización de un monorepositorio TypeScript*

Serverless Job Tracker utiliza un dominio sencillo —el registro de solicitudes de empleo— para explorar la organización de un backend, sus contratos de datos y su configuración de infraestructura. Es un prototipo de referencia, no un servicio de producción ni una aplicación completa para usuarios finales.

## Propósito y contribución

El proyecto examina cómo mantener relacionadas las definiciones de datos y las funciones que las utilizan sin duplicar contratos entre distintas partes de una aplicación. El uso de tipos compartidos facilita detectar incompatibilidades durante el desarrollo, aunque no garantiza que una entrada recibida en ejecución sea válida.

La separación entre aplicación y definiciones compartidas proporciona una base de organización para una evolución posterior. La interfaz web prevista no forma parte de los archivos distribuidos.

## Trabajo desarrollado

La implementación privada contiene funciones para crear y consultar registros, un paquete de tipos compartidos y configuración de desarrollo e infraestructura. La implementación utiliza TypeScript, herramientas de monorepositorio y servicios de AWS como destino de diseño.

El prototipo permite estudiar ese planteamiento. Su existencia no acredita un despliegue operativo, rendimiento medido o una configuración apta para información personal real. Tampoco se presenta una emulación completa de todos los servicios.

## Enfoque de estudio

La investigación distingue la organización del código, el comportamiento de las funciones y los servicios que necesita una ejecución concreta. Estas dimensiones se relacionan, pero no son equivalentes: una definición de infraestructura expresa un diseño y no demuestra por sí sola que un entorno esté operativo.

La prueba de concepto proporciona un caso acotado para examinar esas responsabilidades. Su alcance público es documental; no acredita un despliegue vigente ni ofrece una instalación operativa mediante los archivos de esta vitrina.

## Evidencia y alcance público

El tipado estático, la validación en ejecución, la autorización y la observación del servicio son responsabilidades distintas. El alcance actual no demuestra su cobertura completa ni garantiza tiempos de respuesta.

El backend constituye el objeto del prototipo descrito; no se presenta una aplicación completa de usuario final. El código completo, la configuración de infraestructura, los contratos de datos, ejemplos y registros permanecen privados. No se distribuyen una aplicación operativa, credenciales ni solicitudes personales.

**Gustavo Matheus** ([GMProspect](https://github.com/GMProspect)) — Desarrollo de software y backend.
