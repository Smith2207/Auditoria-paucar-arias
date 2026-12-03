# Legajo de Hallazgos — Auditoría Web

**Seguridad y Auditoría Informática**
**Caso: (OWASP Juice Shop)**

> **Instrucciones:** por cada prueba que realizaste, llena un hallazgo. En "Evidencia" describe con tus palabras qué hiciste y qué resultado viste (puedes pegar el texto del resultado).

---

## 1. Ficha del equipo

| Campo | Detalle |
| --- | --- |
| Nombres y Apellidos | Paucar Arias, Branly Smith |
| Sistema auditado | Juice Shop (empresa simulada Cóndor Andino S.A.C.) |
| Fecha de la prueba | 03/12/2026 |
| Entorno (URL) | http://localhost:3000 |

---

## 2. Resumen de hallazgos

| # | Hallazgo | OWASP | STRIDE | Severidad |
| --- | --- | --- | --- | --- |
| 1 | Inyección SQL en el login (acceso como admin) | A03 – Injection | Spoofing / Elevation of Privilege | Crítica |
| 2 | Sección de administración accesible por URL | A01 – Broken Access Control | Elevation of Privilege | Alta |
| 3 | DOM XSS en el buscador | A03 – Injection | Tampering | Alta |
| 4 | robots.txt expone el directorio /ftp | A05 – Security Misconfiguration | Information Disclosure | Media |
| 5 | API /api/products expone datos sin autenticación | A01 – Broken Access Control | Information Disclosure | Media |
| 6 | Reseteo de contraseña por pregunta de seguridad | A07 – Identification and Authentication Failures | Spoofing | Crítica |

---

## 3. Ejemplo resuelto (modelo)

### Hallazgo N° 1: Inyección SQL en el login

**Prueba realizada:** En el formulario de login se ingresó en el campo de correo una cadena con comillas y comentario SQL, sin conocer la contraseña.

**Evidencia (lo que observamos):** La aplicación dejó entrar con la cuenta del administrador (admin@juice-sh.op) y marcó el reto "Login Admin" como resuelto.

| Elemento | Descripción |
| --- | --- |
| **Condición** | El login acepta caracteres especiales y permite entrar como admin sin contraseña. |
| **Criterio** | OWASP A03 (Injection): las entradas deben validarse y las consultas deben ser parametrizadas. |
| **Causa** | La consulta SQL se arma concatenando lo que escribe el usuario. |
| **Efecto** | Cualquiera puede tomar la cuenta del administrador y acceder a datos de clientes (Ley 29733 y Ley 30096, art. 2 acceso ilícito). |
| **Recomendación** | Usar consultas parametrizadas u ORM, validar entradas y bloquear tras varios intentos fallidos. |

---

## 4. Tus hallazgos (llena uno por cada prueba)

### Hallazgo N° 2 : Sección de administración accesible por URL

**Prueba realizada:** Con sesión iniciada se escribió directamente la ruta /#/administration en el navegador.

**Evidencia (lo que observamos):** Se abrió el panel de administración aunque no aparece en el menú. Se ven los usuarios registrados y los comentarios de clientes.

| Elemento | Descripción |
| --- | --- |
| **Condición** | El panel admin solo está "oculto" en el menú, pero se abre por URL. |
| **Criterio** | OWASP A01 (Broken Access Control): los permisos se validan en el servidor, no ocultando rutas. |
| **Causa** | No hay control de roles en el backend para esa ruta. |
| **Efecto** | Exposición de correos de usuarios y datos de clientes (Ley 29733). |
| **Recomendación** | Validar el rol en el servidor en cada petición y aplicar mínimo privilegio. |

### Hallazgo N° 3 : DOM XSS en el buscador

**Prueba realizada:** En la barra de búsqueda se ingresó código HTML/JavaScript en lugar de un producto.

**Evidencia (lo que observamos):** El navegador ejecutó el script y apareció una alerta con el texto "xss".

| Elemento | Descripción |
| --- | --- |
| **Condición** | El buscador muestra en la página lo que escribe el usuario sin filtrarlo. |
| **Criterio** | OWASP A03 (Injection – XSS): toda salida debe escaparse antes de mostrarse. |
| **Causa** | No se escapa la entrada y no hay política CSP. |
| **Efecto** | Se podría robar la sesión de otro usuario o modificar la página. |
| **Recomendación** | Escapar/sanitizar la entrada y configurar Content-Security-Policy. |

### Hallazgo N° 4 : robots.txt expone el directorio /ftp

**Prueba realizada:** Se abrió http://localhost:3000/robots.txt.

**Evidencia (lo que observamos):** El archivo muestra "Disallow: /ftp", lo que revela una carpeta interna con documentos.

| Elemento | Descripción |
| --- | --- |
| **Condición** | robots.txt lista una ruta sensible y esta es accesible. |
| **Criterio** | OWASP A05 (Security Misconfiguration): no exponer rutas internas. |
| **Causa** | Se usa robots.txt para "ocultar" en vez de proteger la carpeta. |
| **Efecto** | Facilita al atacante encontrar archivos internos de la empresa. |
| **Recomendación** | Quitar rutas sensibles de robots.txt y proteger /ftp con autenticación. |

### Hallazgo N° 5 : API /api/products expone datos sin autenticación

**Prueba realizada:** Se abrió http://localhost:3000/api/products sin iniciar sesión.

**Evidencia (lo que observamos):** La API devolvió todo el catálogo en JSON con campos internos (deluxePrice, createdAt, deletedAt).

| Elemento | Descripción |
| --- | --- |
| **Condición** | El endpoint responde sin autenticación y con más datos de los necesarios. |
| **Criterio** | OWASP A01 (Broken Access Control): exponer solo lo necesario. |
| **Causa** | La API devuelve el objeto completo de la base de datos. |
| **Efecto** | Permite mapear la aplicación y ver información interna. |
| **Recomendación** | Filtrar campos en la respuesta y exigir autenticación donde corresponda. |

### Hallazgo N° 6 : Reseteo de contraseña por pregunta de seguridad

**Prueba realizada:** En "Forgot Password" se escribió el correo de otro usuario (Bender) y se respondió su pregunta de seguridad.

**Evidencia (lo que observamos):** Se cambió la contraseña de Bender sin conocer la anterior y se resolvió el reto "Reset Bender's Password". Además, la app muestra la pregunta de cualquier cuenta solo con el correo.

| Elemento | Descripción |
| --- | --- |
| **Condición** | La recuperación depende solo de una pregunta con respuesta fácil de averiguar. |
| **Criterio** | OWASP A07 (Authentication Failures): la recuperación debe usar token temporal o MFA. |
| **Causa** | Preguntas de seguridad como único factor de verificación. |
| **Efecto** | Toma de cuentas ajenas, incluida la del admin (Ley 30096, art. 2 y Ley 29733). |
| **Recomendación** | Enviar enlace con token temporal al correo y agregar MFA. |

---

## 5. Lista de cotejo (antes de entregar)

- [x] Cada hallazgo describe en texto la prueba y lo que se observó
- [x] Cada hallazgo está clasificado en una categoría OWASP
- [x] Cada hallazgo tiene una recomendación concreta (un control)
- [x] Se completó la tabla resumen con la severidad de cada uno
- [x] Se menciona al menos una implicancia legal (Ley 29733 o 30096)
