# Estrategia de Calidad y Testing - InmoSmart Mobile (Sprint 2)

Este documento detalla la estrategia de pruebas, la pirámide de automatización, los resultados de ejecución, las auditorías de accesibilidad y las pruebas de integración de API para el proyecto **InmoSmartMobile**.

---

## 1. Pirámide de Automatización y Capas de Pruebas

* **Pruebas de Integración y API (Postman):** Validación de los contratos del Backend (Django REST Framework) desplegado en PythonAnywhere para los flujos de Autenticación, Gestión de Turnos, Favoritos, Perfil y Contacto.
* **UI Instrumentada y Accesibilidad (Espresso):** Verificación de flujos de interfaz en emulador/dispositivo real, incorporando chequeos automáticos de accesibilidad mediante `AccessibilityChecks`.
* **Auditoría de Accesibilidad (WCAG 2.2 AA):** Escaneo exhaustivo realizado con *Google Accessibility Scanner* directamente desde el dispositivo móvil en pantallas críticas.
* **Pruebas Funcionales Manuales (APK):** Validación interactiva sobre la aplicación instalada en el dispositivo.

---

## 2. Planilla Consolidada de Casos de Prueba

El detalle completo de los casos de diseño, pasos, precondiciones y evidencias de ejecución se encuentra centralizado en el siguiente archivo:

 **[Acceso a la Planilla de Test Cases - InmoSmart Sprint 2](https://docs.google.com/spreadsheets/d/1rCJHZQB-g4zZsZ-U36eFaELe5WAfWA9jfZoXq8VyGXg/edit?usp=sharing)**

---

##  Resumen de Casos Ejecutados en este Sprint:

TC-INMO-01: Baja de usuario lógica (POST /api/baja/) — PASS

TC-INMO-02: Rechazo de login para usuario inactivo (POST /api/login/) — PASS

TC-INMO-03: Cancelación de baja (UI) — PASS

TC-INMO-04: Registro de nuevo usuario (POST /api/register/) — PASS

TC-INMO-05: Autenticación y generación de JWT (POST /api/login/) — PASS

TC-INMO-06: Creación de turno vinculado a propiedad (POST /api/mobile/turnos/) — PASS

TC-INMO-07: Alta de relación Propiedad-Favorito (POST /api/mobile/favoritos/) — PASS

TC-INMO-08: Eliminación de relación Propiedad-Favorito (DELETE /api/mobile/favoritos/{id}/) — PASS

TC-INMO-09: Cancelación de turno por ID (DELETE /api/mobile/turnos/{id}/) — PASS

TC-INMO-10: Envío de formulario de contacto (POST /api/contacto/) — PASS

TC-INMO-11: Modificación de datos de perfil (PUT /api/perfil/) — PASS

