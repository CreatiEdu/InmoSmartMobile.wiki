# Historias de Usuario

## HU1 — Registro e Inicio de Sesión

**Historia:**  
Como usuario registrado, quiero iniciar sesión con mi correo y contraseña desde la aplicación móvil, para acceder de forma segura a mi cuenta y a los servicios personalizados.

**Criterios de Aceptación:**

- **Dado que** el usuario cuenta con una cuenta registrada, **cuando** ingresa su correo electrónico y contraseña correctos y presiona "Iniciar Sesión", **entonces** el sistema valida las credenciales contra la API mediante token JWT y concede acceso a la pantalla principal.
- **Dado que** el usuario ingresa credenciales inválidas o deja campos obligatorios vacíos, **cuando** presiona "Iniciar Sesión", **entonces** el sistema debe mostrar un mensaje de error claro y no permitir el ingreso.

---

## HU2 — Registro de Nuevos Usuarios

**Historia:**  
Como usuario que aún no posee una cuenta, quiero registrarme ingresando mis datos personales, para poder acceder a las funcionalidades de la aplicación, consultar propiedades y realizar postulaciones.

**Criterios de Aceptación:**

- **Dado que** el usuario no tiene una cuenta, **cuando** completa el formulario de registro con datos válidos y envía la solicitud, **entonces** el sistema crea el usuario en la base de datos a través del backend y notifica el registro exitoso.
- **Dado que** el usuario intenta registrarse utilizando un correo electrónico que ya existe en el sistema, **cuando** confirma el formulario, **entonces** el sistema le informa que el correo ya está registrado.
- **Dado que** el usuario ingresa datos inválidos o deja campos obligatorios vacíos, **cuando** intenta completar el registro, **entonces** la aplicación muestra los mensajes de validación correspondientes.

---

## HU3 — Visualización del Catálogo de Inmuebles

**Historia:**  
Como usuario registrado, quiero consultar la lista general de propiedades disponibles, para poder explorar la oferta inmobiliaria vigente desde mi teléfono.

**Criterios de Aceptación:**

- **Dado que** el usuario inició sesión correctamente, **cuando** ingresa a la sección "Propiedades", **entonces** el sistema consulta la API REST y despliega el catálogo con foto principal, título, precio y ubicación.
- **Dado que** la API o la conexión a internet falla, **cuando** el usuario intenta cargar el catálogo, **entonces** el sistema muestra un mensaje indicando la falta de conexión sin cerrar la aplicación.

---

## HU4 — Panel de Bienvenida

**Historia:**  
Como usuario registrado, quiero acceder a un panel inicial que me permita seleccionar la acción que deseo realizar, como consultar propiedades, buscar un inmueble o revisar mi perfil, para comenzar a utilizar la aplicación de manera eficaz.

**Criterios de Aceptación:**

- **Dado que** el usuario se encuentra en el panel inicial después de iniciar sesión, **cuando** selecciona una de las opciones disponibles, **entonces** el sistema redirige la aplicación hacia la funcionalidad seleccionada.
- **Dado que** la acción seleccionada no puede ejecutarse con normalidad, **cuando** se intenta realizar la acción, **entonces** la aplicación muestra un mensaje indicando "Ha ocurrido un error, reintentar más tarde" y proporciona un botón para reintentar la operación.

---

## HU5 — Búsqueda de Inmuebles con Filtros Combinados

**Historia:**  
Como usuario registrado, quiero aplicar filtros por tipo de operación, ciudad y rango de precio, para encontrar rápidamente el inmueble que se ajuste a mis necesidades.

**Criterios de Aceptación:**

- **Dado que** el usuario se encuentra en la pantalla del catálogo, **cuando** selecciona filtros, por ejemplo "Alquiler", "Córdoba" y "Hasta $300.000", **entonces** el sistema actualiza la lista mostrando únicamente los inmuebles que cumplen con todos los parámetros seleccionados.
- **Dado que** los filtros aplicados no coinciden con ninguna propiedad, **cuando** se ejecuta la búsqueda, **entonces** la aplicación muestra un mensaje indicando "No se encontraron inmuebles con los criterios seleccionados".

---

## HU6 — Detalle Completo de una Propiedad

**Historia:**  
Como usuario registrado, quiero ingresar al detalle de una propiedad seleccionada, para revisar la galería de fotos, descripción completa, superficie, requisitos y precio final.

**Criterios de Aceptación:**

- **Dado que** el usuario explora el catálogo, **cuando** presiona sobre una tarjeta de propiedad, **entonces** la aplicación abre una nueva pantalla mostrando los datos completos obtenidos mediante la API REST.
- **Dado que** la propiedad cuenta con múltiples imágenes, **cuando** el usuario desliza la pantalla sobre el carrusel de fotos, **entonces** el sistema permite visualizar las distintas fotos del inmueble.

---

## HU7 — Ubicación Geográfica de la Propiedad

**Historia:**  
Como usuario registrado, quiero visualizar la ubicación y dirección del inmueble en el detalle de la propiedad, para conocer la zona o barrio donde se encuentra ubicado.

**Criterios de Aceptación:**

- **Dado que** el usuario está en el detalle de una propiedad, **cuando** consulta el apartado de ubicación, **entonces** la aplicación despliega los datos de la dirección y la zona correspondiente.

---

## HU8 — Postulación a un Inmueble

**Historia:**  
Como usuario registrado, quiero enviar una postulación formal a un inmueble de mi interés, para manifestar a la inmobiliaria mi intención de alquilarlo o comprarlo.

**Criterios de Aceptación:**

- **Dado que** el usuario está visualizando el detalle de un inmueble disponible, **cuando** presiona el botón "Postularme" y confirma la acción, **entonces** la API registra la postulación asociando el ID del usuario con el ID del inmueble.
- **Dado que** el usuario ya se había postulado previamente a ese mismo inmueble, **cuando** intenta postularse nuevamente, **entonces** la aplicación le advierte que ya existe una postulación activa para esa propiedad.

---

## HU9 — Consulta y Seguimiento de Postulaciones

**Historia:**  
Como usuario registrado, quiero consultar el listado de mis postulaciones, para llevar un control personal de las propiedades a las que me he postulado.

**Criterios de Aceptación:**

- **Dado que** el usuario ingresa a la sección "Mis Postulaciones", **cuando** la pantalla carga, **entonces** el sistema muestra cada inmueble al que se postuló junto con la fecha y el estado actual de la postulación, por ejemplo "En Revisión".
- **Dado que** el usuario no posee postulaciones registradas, **cuando** ingresa a la sección "Mis Postulaciones", **entonces** la aplicación muestra un mensaje indicando que no existen postulaciones realizadas.

---

## HU10 — Modificación de Datos del Perfil

**Historia:**  
Como usuario registrado, quiero modificar mi teléfono, correo electrónico y dirección en mi perfil, para mantener mis datos de contacto actualizados.

**Criterios de Aceptación:**

- **Dado que** el usuario ingresa a la sección "Mi Perfil", **cuando** modifica sus campos de contacto y presiona "Guardar Cambios", **entonces** el sistema valida los formatos y actualiza correctamente los datos en la base de datos.
- **Dado que** el usuario deja campos obligatorios en blanco o ingresa un número de teléfono inválido, **cuando** presiona "Guardar", **entonces** la aplicación muestra mensajes de validación indicando los errores que debe corregir.

---

## HU11 — Cambio de Contraseña de Cuenta

**Historia:**  
Como usuario registrado, quiero cambiar mi contraseña desde los ajustes de la cuenta, para mantener la seguridad de mi acceso a la aplicación móvil.

**Criterios de Aceptación:**

- **Dado que** el usuario está autenticado, **cuando** ingresa su contraseña actual y una nueva contraseña que cumple con las reglas de seguridad, **entonces** la aplicación actualiza las credenciales a través del backend.
- **Dado que** la contraseña actual ingresada no coincide con la almacenada, **cuando** intenta confirmar el cambio, **entonces** el sistema bloquea la acción e informa el error.

---

## HU12 — Formulario de Contacto Directo

**Historia:**  
Como usuario registrado, quiero enviar un mensaje o consulta directamente a la administración de la inmobiliaria, para resolver dudas sobre condiciones, propiedades o trámites.

**Criterios de Aceptación:**

- **Dado que** el usuario accede a la pantalla "Contacto", **cuando** redacta su mensaje y presiona "Enviar Consulta", **entonces** la aplicación envía el formulario mediante la API REST y muestra una confirmación en pantalla.
- **Dado que** el cuerpo del mensaje está vacío, **cuando** el usuario presiona "Enviar Consulta", **entonces** la aplicación le advierte que debe ingresar un mensaje antes de proceder.

---

## HU13 — Consulta de Información Institucional

**Historia:**  
Como usuario registrado, quiero acceder a la sección institucional de INMOSMART, para conocer información sobre la empresa, sus servicios y trayectoria.

**Criterios de Aceptación:**

- **Dado que** el usuario selecciona la opción "Acerca de / Institucional" en el menú principal, **cuando** la pantalla se abre, **entonces** el sistema presenta de forma clara la información institucional de INMOSMART.