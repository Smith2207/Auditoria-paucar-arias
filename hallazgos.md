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

**Prueba realizada:** En el campo email del login se ingresó 'OR 1=1-- y en contraseña cualquier valor.

**Evidencia (lo que observamos):** El sistema concedió el acceso como administrador sin credenciales.

| Elemento | Descripción |
| --- | --- |
| **Condición** | Se entra con 'OR 1=1-- sin credenciales válidas |
| **Criterio** | Inyección (injection), debe usar consultas parametrizadas |
| **Causa** | La entrada del usuario permite concatenar dentro de la consulta SQL |
| **Efecto** | Cualquiera puede entrar como admin y ver datos de clientes (Ley 29733) |
| **Recomendación** | Usar consultas parametrizadas y validar las entradas |

---

## 4. Tus hallazgos (llena uno por cada prueba)

### Hallazgo N° 2 : Acceso a la sección de administración

**Prueba realizada:** Logueado como admin se escribió en la URL /#/administration.

**Evidencia (lo que observamos):** Se abrió el panel admin con la lista de usuarios y comentarios.

| Elemento | Descripción |
| --- | --- |
| **Condición** | Se entra al panel admin solo escribiendo la ruta |
| **Criterio** | Control de acceso roto (broken access control), debe validar el rol en el servidor |
| **Causa** | La ruta solo está oculta en el menú, no protegida |
| **Efecto** | Se ven correos y datos de los usuarios (Ley 29733) |
| **Recomendación** | Validar permisos en el servidor en cada petición |

### Hallazgo N° 3 : XSS en el buscador

**Prueba realizada:** En el buscador se ingresó un código HTML con JavaScript.

**Evidencia (lo que observamos):** El navegador ejecutó el script y mostró una alerta "xss".

| Elemento | Descripción |
| --- | --- |
| **Condición** | El buscador ejecuta el código que escribe el usuario |
| **Criterio** | Inyección (XSS), debe escapar la entrada |
| **Causa** | La entrada se muestra en la página sin filtrar |
| **Efecto** | Se puede robar la sesión de otros usuarios |
| **Recomendación** | Escapar la entrada y usar CSP |

### Hallazgo N° 4 : robots.txt expone /ftp

**Prueba realizada:** Se ingresó a localhost:3000/robots.txt.

**Evidencia (lo que observamos):** El archivo muestra Disallow: /ftp, una carpeta interna.

| Elemento | Descripción |
| --- | --- |
| **Condición** | robots.txt revela una ruta interna |
| **Criterio** | Configuración insegura (security misconfiguration), no exponer rutas |
| **Causa** | Se usa robots.txt para ocultar en vez de proteger |
| **Efecto** | Se pueden encontrar archivos internos de la empresa |
| **Recomendación** | Quitar la ruta de robots.txt y proteger /ftp |

### Hallazgo N° 5 : API expone datos sin login

**Prueba realizada:** Se ingresó a localhost:3000/api/products sin iniciar sesión.

**Evidencia (lo que observamos):** La API devolvió todos los productos en JSON con campos internos.

| Elemento | Descripción |
| --- | --- |
| **Condición** | La API responde sin autenticación |
| **Criterio** | Control de acceso roto, debe pedir autenticación |
| **Causa** | La API devuelve el objeto completo de la base de datos |
| **Efecto** | Se ve información interna de la aplicación |
| **Recomendación** | Pedir autenticación y mostrar solo los campos necesarios |

### Hallazgo N° 6 : Reseteo de contraseña de Bender

**Prueba realizada:** En Forgot Password se puso el correo de Bender y se respondió su pregunta de seguridad.

**Evidencia (lo que observamos):** Se cambió la contraseña de Bender sin saber la anterior.

| Elemento | Descripción |
| --- | --- |
| **Condición** | Se cambia la contraseña de otro usuario con solo una pregunta |
| **Criterio** | Fallas de autenticación, debe usar token o MFA |
| **Causa** | La pregunta de seguridad es fácil de averiguar |
| **Efecto** | Se pueden robar cuentas de otros usuarios (Ley 30096) |
| **Recomendación** | Usar enlace con token al correo y MFA |

---

## 5. Lista de cotejo (antes de entregar)

- [x] Cada hallazgo describe en texto la prueba y lo que se observó
- [x] Cada hallazgo está clasificado en una categoría OWASP
- [x] Cada hallazgo tiene una recomendación concreta (un control)
- [x] Se completó la tabla resumen con la severidad de cada uno
- [x] Se menciona al menos una implicancia legal (Ley 29733 o 30096)
