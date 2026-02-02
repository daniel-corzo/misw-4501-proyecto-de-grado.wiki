# Documento
[Objetivos, restricciones, requisitos de calidad y Visión de arquitectura](https://github.com/user-attachments/files/24999835/Vision.de.arquitectura.pdf)

# Tablero

[Tablero principal](https://github.com/users/daniel-corzo/projects/3/views/1)

[Tablero arquitectura](https://github.com/users/daniel-corzo/projects/3/views/7)

[Tablero seguimiento](https://github.com/users/daniel-corzo/projects/3/views/8)

# Tecnologías a usar
* AWS: despliegues y pipelines
* Móvil - front: iOS
* Web - front: Angular
* Backend: Python

# Restricciones de negocio

* **Recursos humanos**: máximo 4 personas para fase de arquitectura y desarrollo.
* **Tiempo de ejecución**: 16 semanas (8 de diseño y 8 de desarrollo). 
* Continuidad operativa: el sistema actual debe seguir operando sin interrupciones.
* Presupuesto: limitado, priorizando soluciones open-source.
* Cumplimiento legal (compliance): se debe alcanzar cumplimiento de estándares PCI-DSS 3.2.1, GDPR (Europa), LGPD (Brasil) y normativas locales de los 6 países de operación.

# Restricciones de tecnología

* La arquitectura debe ser cloud-agnostic. Se elige AWS como proveedor.
* Desempeño y latencia, el sistema debe cumplir con los siguientes tiempos:
1. Búsqueda de hospedaje: ≤ 800ms (p95).
2. Consulta de disponibilidad: ≤ 200ms (p99).
3. Creación de reserva: ≤ 1.5s (p95).
4. Procesamiento de pagos: ≤ 3s (p95).
* Escalabilidad y carga:  soportar picos estacionales de hasta 800 transacciones por minuto (TPM) y aproximadamente 3,600 usuarios por minuto en total
* Disponibilidad y resiliencia:
1. Disponibilidad mensual de al menos 99-95%
2. Redundancia geográfica: replicación activo-activo en mínimo dos regiones
3. Recuperación ante desastres: RTO ≤ 15 minutos y RPO ≤ 5 minutos
* Seguridad de datos:
1. Cifrado TLS 1.2+ en tránsito y AES-256 en reposo
2. Tokenización: Los datos de tarjetas de crédito nunca deben almacenarse en bases de datos propias
* Mantenibilidad y modificabilidad: se debe realizar una arquitectura de microservicios
1. Agregar un nuevo proveedor de pago: ≤ 40 horas/hombre
2. Cambiar una política de cancelación: ≤ 8 horas/hombre
3. Cobertura de pruebas automáticas: ≥ 80% en servicios críticos
4. Despliegues con cero tiempo de inactividad (zero-downtime) mediante estrategias como blue-green o canary