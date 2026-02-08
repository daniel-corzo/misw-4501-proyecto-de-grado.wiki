# Tecnologías a usar

Categoría | Tecnologías Seleccionadas | Justificación 
-- | -- | -- 
Pruebas unitarias e integración | • Backend: Pytest (Python) <br> • Web: Jasmine + Karma <br> • Mobile: Swift Testing | Pytest es nativo para FastAPI y muy eficiente. Jasmine/Karma son el estándar robusto de Angular. Swift Testing es el nuevo framework moderno de Apple, diseñado específicamente para Swift.
Pruebas E2E y aceptación (BDD) | • Framework: Cypress + Cucumber | Permite escribir escenarios de prueba legibles que validan los flujos críticos (reserva, pago) asegurando que el negocio se cumpla. Cypress permite interactuar automáticamente con el navegador y realizar los esencarios definidos a probar.
Pruebas de carga y rendimiento | • Framework: Locust  | Al estar escrito en Python, el mismo equipo de Backend (FastAPI) puede escribir scripts de carga. Es esencial para simular los picos de 750 TPM y validar latencias de <800ms requeridas.
Componente Web | • Framework: Angular <br> • i18n: @angular/localize | Angular ofrece una estructura rígida y tipada (TypeScript) ideal para proyectos empresariales complejos como este portal de gestión hotelera.
Componente Móvil | • Framework: SwiftUI (Nativo iOS) <br> • i18n: String Catalogs | Se prioriza la experiencia nativa IOS y el rendimiento máximo. SwiftUI reduce drásticamente el código UI.
Backend (Microservicios) | • Framework: FastAPI (Python) <br> • Doc: OpenAPI y Swagger | FastAPI es una de las opciones más rápidas del mercado, crucial para cumplir los SLAs de <800ms. Genera automáticamente la documentación OpenAPI requerida.
Cloud, Infraestructura & CI/CD | • Cloud: AWS <br> • IaC: Terraform <br> • CI/CD: GitHub Actions y SonarQube <br> • Contenerización: Docker <br> • Orquestador: Kubernetes | AWS es la nube lider con alta disponibilidad. Terraform permite el manejo de infraestructura y cumple con "cloud-agnostic". GitHub Actions integrará las pruebas automatizadas en cada Pull Request para evitar regresiones de rendimiento. SonarQube ayuda a mantener la calidad y limpieza de la base de código del sistema de TravelHub y evita deuda técnica. Docker permite el despliegue de componentes con mínima configuración de ambiente. Kubernetes coordina los múltiples contenedores de un sistema complejo.

# Ambientes de despliegue

Nombre | Propósito | Pruebas
-- | -- | --
STAGING | Es una réplica exacta del entorno de producción. Este ambiente está configurado para validar el sistema en condiciones reales antes del despliegue final. Su objetivo es asegurar que la integración de microservicios en FastAPI, el frontend en Angular y la app en SwiftUI funcionen correcetamente sin afectar la estabilidad. | Se realizarán las pruebas de carga, rendimiento, E2E, aceptación.
PRODUCTION | Es el ambiente vivo donde los viajeros, hoteles y agencias operan transacciones reales. A este ambiente se le asignan recursos de gran capacidad para cumplir con los requisitos de calidad. | No se realizará ninguna prueba en este ambiente.