# Estrategia de Calidad y Testing - Sprint 2

Este documento detalla la estrategia de pruebas, la pirámide de automatización, los resultados de ejecución, las auditorías de accesibilidad y las pruebas de integración de API para el proyecto **InmoSmartMobile**.

---

## 1. Pirámide de Automatización y Capas de Pruebas

* **Unitaria Local (JVM):** Validación de lógica de negocio, formatos de correo y contraseñas (`ValidadorTest` - JUnit 4). Total: 6 pruebas ejecutadas exitosamente.
* **Integración de Red (MockWebServer):** Simulación de respuestas de la API REST de backend para verificar el comportamiento ante códigos 200 OK y errores de servidor (`ApiServiceTest`).
* **UI Instrumentada (Espresso):** Verificación de flujos de interfaz en emulador/dispositivo real, incluyendo chequeos automáticos de accesibilidad.
* **Pruebas de API (Postman):** Validación de los contratos del Backend (Django REST Framework) para los flujos de Autenticación, Registro y Seguridad por Roles.
* **Auditoría de Accesibilidad (WCAG 2.2 AA):** Escaneo exhaustivo con Google Accessibility Scanner en pantallas críticas.

---

## 2. Planilla Consolidada de Casos de Prueba

| ID Caso de Prueba | Nombre / Descripción del Test | Capa / Tipo | Herramienta | Resultado |
| :--- | :--- | :--- | :--- | :--- |
| **AUT-UNIT-01** | Validación de formato de email válido/inválido | Unitaria (JVM) | JUnit 4 | **APROBADO** |
| **AUT-UNIT-02** | Validación de longitud y seguridad de contraseña | Unitaria (JVM) | JUnit 4 | **APROBADO** |
| **AUT-UNIT-03** | Validación de campos obligatorios en formularios | Unitaria (JVM) | JUnit 4 | **APROBADO** |
| **AUT-NET-01** | Consumo exitoso de API (Respuesta 200 OK) | Integración Red | MockWebServer + Retrofit | **APROBADO** |
| **AUT-NET-02** | Manejo de error de servidor (Respuesta 500/401) | Integración Red | MockWebServer + Retrofit | **APROBADO** |
| **AUT-UI-01** | Verificación de flujo y vistas en Pantalla de Login | UI Instrumentada | Espresso | **EJECUTADO** |
| **API-POSTMAN-01**| `POST /api/auth/register` - Registro de usuario | Integración API | Postman | **APROBADO** |
| **API-POSTMAN-02**| `POST /api/auth/login` - Inicio de sesión y emisión de JWT | Integración API | Postman | **APROBADO** |
| **API-POSTMAN-04**| `GET /api/perfil` - Consulta protegida con Bearer Token | Integración API | Postman | **APROBADO** |
| **ACC-01** | Chequeo automatizado de accesibilidad en UI | Accesibilidad | ATF / Espresso | **EJECUTADO** |
| **ACC-02** | Auditoría WCAG 2.2 AA (`MainActivity` y `Mis Favoritos`) | Auditoría UI | Accessibility Scanner | **HALLAZGOS REPORTADOS** |

---

## 3. Comandos de Ejecución Local

Para ejecutar las pruebas unitarias y de red en el entorno local:
```bash
./gradlew testDebugUnitTest