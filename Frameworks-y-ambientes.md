# Tecnologías a usar

Categoría | Tecnologías Seleccionadas | Justificación | Alternativas
-- | -- | -- | --
Pruebas unitarias e integración | • Backend: Pytest (Python) <br> • Web: Jasmine + Karma <br> • Mobile: Swift Testing | Pytest es nativo para FastAPI y muy eficiente. Jasmine/Karma son el estándar robusto de Angular. Swift Testing es el nuevo framework moderno de Apple, diseñado específicamente para Swift. | • Jest. <br> • Quick/Nimble.
Pruebas E2E y aceptación (BDD) | • Framework: Cypress + Cucumber | Permite escribir escenarios de prueba legibles que validan los flujos críticos (reserva, pago) asegurando que el negocio se cumpla. Cypress permite interactuar automáticamente con el navegador y realizar los esencarios definidos a probar. | • Playwright. <br> • Selenium.
Pruebas de carga y rendimiento | • Framework: Locust  | Al estar escrito en Python, el mismo equipo de Backend (FastAPI) puede escribir scripts de carga. Es esencial para simular los picos de 750 TPM y validar latencias de <800ms requeridas. | • k6. <br> • JMeter.
Componente Web | • Framework: Angular <br> • i18n: @angular/localize | Angular ofrece una estructura rígida y tipada (TypeScript) ideal para proyectos empresariales complejos como este portal de gestión hotelera. | • React. <br> • Vue.js.
Componente Móvil | • Framework: SwiftUI (Nativo iOS) <br> • i18n: String Catalogs | Se prioriza la experiencia nativa IOS y el rendimiento máximo. SwiftUI reduce drásticamente el código UI. | • Jetpack Compose. <br> • Flutter.
Backend (Microservicios) | • Framework: FastAPI (Python) <br> • Doc: OpenAPI y Swagger | FastAPI es una de las opciones más rápidas del mercado, crucial para cumplir los SLAs de <800ms. Genera automáticamente la documentación OpenAPI requerida. | • Django. <br> • Spring Boot.
Cloud, Infraestructura & CI/CD | • Cloud: AWS <br> • IaC: Terraform <br> • CI/CD: GitHub Actions <br> • Contenerización: Docker <br> • Orquestador: Kubernetes | Terraform permite el manejo de infraestructura y cumple con "cloud-agnostic". GitHub Actions integrará las pruebas automatizadas en cada Pull Request para evitar regresiones de rendimiento. | • AWS CloudFormation. <br> • Jenkins.

# Ambientes de despliegue

Nombre | Propósito | Pruebas
-- | -- | --
Demo MVP | Ambiente unificado para la validación continua y la demostración final a los inversionistas. Aquí convergen la ejecución de pruebas automatizadas post-despliegue y la operación funcional del sistema para los usuarios de prueba. | En este ambiente se realizarán todas las pruebas descritas en la estrategia de pruebas del proyecto.