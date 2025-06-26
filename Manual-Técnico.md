# 📘 Manual Técnico

## 📌 Alcance

El propósito de este manual técnico es proporcionar una guía detallada sobre la arquitectura, configuración, funcionamiento interno y mantenimiento del sistema desarrollado. Está dirigido principalmente a desarrolladores, ingenieros de software y personal técnico que requiera comprender, modificar o extender la funcionalidad del sistema.

---

## ✅ Qué cubre y no cubre este documento

### ✔️ Cubre:
- Comprender la estructura y tecnologías del frontend y backend.
- Explicar el funcionamiento de las rutas, controladores, modelos y servicios.
- Proporcionar ejemplos de uso, rutas críticas y buenas prácticas.

### ❌ No cubre:
- Facilitar la instalación, configuración y despliegue del sistema.
- Servir como base para futuras mejoras o mantenimientos.

---

## 🔄 Descripción de Procesos

A continuación, se describen los principales procesos funcionales del sistema **Sistema de Seguimiento al Aprendiz Etapa Practica**, basados en la gestión de fichas, aprendices, agendamientos, seguimiento y descarga de reportes.

---

### 🔹 Proceso 1: Gestión de Fichas y Aprendices

**Objetivo:** Crear o asociar aprendices a una ficha.

**Flujo de proceso:**
1. El instructor accede al módulo "Fichas".
2. Selecciona una ficha existente o crea una nueva.
3. Dentro de la ficha, puede hacer clic en el botón **"Crear Aprendiz"**.
4. El sistema permite ingresar los datos del aprendiz y lo asocia automáticamente a la ficha.
5. Alternativamente, si el aprendiz ya existe en el sistema, puede ser buscado y vinculado sin necesidad de crearlo nuevamente.

---

### 🔹 Proceso 2: Agendamiento de visitas

**Objetivo:** Programar visitas de seguimiento para un aprendiz, a través del módulo de calendario.

**Flujo de proceso:**
1. El instructor accede al módulo "Calendario".
2. Existen dos variantes del calendario:
   - **Calendario general por ficha:** se puede seleccionar ficha y aprendiz.
   - **Calendario interno de ficha:** se accede desde la propia ficha (sin seleccionar ficha explícitamente).
3. En ambos casos, el instructor selecciona:
   - Fecha disponible
   - Lugar de visita
   - Ficha (si aplica)
   - Aprendiz
4. Se guarda la visita programada en el sistema y queda asociada al aprendiz.

---

### 🔹 Proceso 3: Seguimiento al aprendiz

**Objetivo:** Realizar un seguimiento integral al aprendiz con base en evidencias, bitácoras y visitas agendadas.

**Flujo de proceso:**
1. El instructor accede al módulo "Seguimiento del Aprendiz" desde la ficha correspondiente.
2. Se muestra una lista detallada del historial del aprendiz que incluye:
   - Documentos subidos
   - Bitácoras entregadas
   - Agendamientos realizados
3. El instructor puede revisar, validar o actualizar la información registrada por el aprendiz.

---

### 🔹 Proceso 4: Generar y descargar reportes GFPI-F-023 al aprendiz

**Objetivo:** Generar y descargar el reporte **GFPI-F-023: Formato de Planeación, Seguimiento y Evaluación de la Etapa Productiva** correspondiente a un aprendiz.

**Flujo de proceso:**
1. El instructor accede al módulo de **Fichas**.
2. Selecciona la ficha correspondiente.
3. Dentro de la ficha, elige al aprendiz al que desea generar el reporte.
4. Ingresa al submódulo **"Reportes GFPIF"** del aprendiz.
5. Se muestra una lista con los reportes generados o disponibles para descarga.
6. El instructor hace clic en el botón **"Descargar"** asociado al reporte **GFPI-F-023**.
7. El sistema genera y descarga el archivo automáticamente en formato **Microsoft Word (.docx)**.

---

## 📊 Diagramas de Casos de Uso

### 🧑‍💼 Administrador  
![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/Diagrama%20Casos%20de%20Usos%20Super%20Admin%20Fondo.png)

### 👨‍🏫 Instructor  
![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/Diagrama%20de%20Casos%20de%20Uso%20Intructor%20de%20Seguimiento%20Fondo.png)
### 👨‍🎓 Aprendiz  
![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/Diagrama%20Casos%20de%20Usos%20Aprendiz%20Fondo.png)

---

## 🧩 Diagramas de Clases  
![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/Diagrama%20de%20Clases%20%20y%20Objetos.png)

---

## 🧬 Modelo Relacional de la Base de Datos  
![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/SAEP.png)
---

## 📂 Explicación de Tablas

### `usuario`
- Contiene la información de los usuarios (aprendices, instructores, administradores, etc.).
- Se relaciona con `ficha_aprendiz` mediante `id_usuario`.
- Se conecta con `notificación`.

### `ficha_aprendiz`
- Conecta un aprendiz (`id_usuario`) con su ficha académica (`id_ficha`) y la empresa donde realiza prácticas (`id_empresa`).
- Relacionada con casi todas las demás tablas (`agendamiento`, `reporte`, `documento`, `bitácora`, `observación`).

### `ficha`
- Información sobre la ficha académica: programa, fechas de etapa productiva, instructor asignado (`id_instructor`, que viene de usuario).
- Relacionada con `ficha_aprendiz`.

### `empresa`
- Información de la empresa donde el aprendiz realiza su etapa productiva.
- Relacionada con `ficha_aprendiz`.

### `bitácora`
- Registro de actividades o eventos del aprendiz.
- Relacionada con `ficha_aprendiz`.

### `observación`
- Observaciones individuales hechas al aprendiz.
- Relacionada con `ficha_aprendiz`.

### `reporte_gfipf`
- Reportes diversos sobre el aprendiz, las bitácoras o visitas.
- Relacionada con `ficha_aprendiz`.

### `documento`
- Documentos que se cargan y asocian al aprendiz.
- Relacionada con `ficha_aprendiz`.

### `agendamiento`
- Registra los agendamientos para las visitas con sus diferentes estados (cancelada, realizada, etc.).
- Relacionado con `ficha_aprendiz` y `usuario` (como `id_instructor`).

### `notificación`
- Notificaciones enviadas a usuarios (como alertas del sistema).
- Relacionada con `usuario`.

---

## 👥 Administración de Usuarios

- **Creación de usuarios**: el administrador puede crear cualquier tipo de usuario; el instructor solo puede crear aprendices.
- **Editar usuario**: cualquier usuario autenticado puede editar su información personal; solo el administrador puede cambiar el estado del usuario.
- **Eliminar usuario**: no se eliminan usuarios, solo se cambia su estado a inactivo (solo el administrador puede hacerlo).

---

## 🛡 Roles Existentes y Permisos

### Administrador
- Acceso total a todas las funcionalidades y vistas del sistema.

### Instructor
- Puede crear aprendices, crear y aceptar visitas, revisar bitácoras, generar reportes, y gestionar agendamientos.

### Aprendiz
- Puede solicitar y visualizar visitas, subir bitácoras y documentos, y ver su información relacionada.

---

## 👤 Qué módulo gestiona los usuarios

- **Administrador**: módulo `usuario`.
- **Instructor**: módulo `ficha-aprendiz`.

---

## 🛠 Tecnologías Usadas

### Frontend
- **React 19**
- **Vite**
- **Material UI (MUI)**
- **React Router DOM**
- **React Hook Form + Zod**
- **FullCalendar**
- **Day.js**
- **Notistack**
- **Socket.IO Client**
- **Axios**

### Backend
- **Node.js**
- **Express**
- **Sequelize**
- **MySQL2**
- **Socket.IO**
- **JWT (jsonwebtoken)**
- **BcryptJS**
- **Multer**
- **PDFKit / Docxtemplater / Archiver**
- **Nodemailer**
- **dotenv**

---

## 🔁 Comunicación en Tiempo Real

- **Socket.IO** (cliente y servidor): permite notificaciones instantáneas y actualizaciones en vivo.

---

## 📁 Archivos y Documentos

- **Multer**: subida de archivos.
- **PDFKit / Docxtemplater**: generación de PDF y Word.
- **Archiver**: compresión en ZIP.

---

## 🔒 Seguridad

- **JWT**: autenticación por tokens.
- **BcryptJS**: encriptación de contraseñas.
- **CORS / Cookie Parser / DomPurify**: protección XSS y manejo de cookies.

---

## 🧑‍💻 Lenguajes de Programación

| Categoría     | Lenguaje            | Uso Principal                       |
|---------------|---------------------|-------------------------------------|
| Frontend      | JavaScript / JSX    | Interfaz de usuario (React)         |
| Backend       | JavaScript (ESM)    | Lógica del servidor (Node.js)       |
| Base de Datos | SQL (MySQL)         | Consultas y estructura de la DB     |

---

## 📦 Frameworks y Librerías

| Framework / Librería    | Función                                      |
|-------------------------|----------------------------------------------|
| React                   | Construcción de la interfaz web              |
| Vite                    | Servidor de desarrollo rápido                |
| Material UI (MUI)       | Componentes visuales                         |
| React Router DOM        | Navegación entre páginas                     |
| React Hook Form + Zod   | Formularios con validación                   |
| FullCalendar            | Calendario interactivo                       |
| Axios                   | Cliente HTTP                                 |
| Socket.IO Client        | Comunicación en tiempo real                  |

---

## 🧮 Base de Datos

| Tecnología     | Rol                                           |
|----------------|-----------------------------------------------|
| MySQL          | Base de datos relacional                      |
| MySQL2         | Conexión desde Node.js                        |
| Sequelize      | ORM que mapea modelos JS a tablas SQL        |

---

## 📦 Dependencias de Producción (`dependencies`) en Backend

| Paquete                         | Versión     | Uso en el sistema                                                                 |
|--------------------------------|-------------|-----------------------------------------------------------------------------------|
| archiver                       | ^7.0.1      | Crear archivos `.zip`, usado para exportar documentos comprimidos                |
| axios                          | ^1.10.0     | Cliente HTTP, usado para consumir APIs (ej. microservicios o auto-peticiones)     |
| bcryptjs                       | ^2.4.3      | Encriptación de contraseñas                                                       |
| cookie-parser                  | ^1.4.7      | Leer cookies de las solicitudes HTTP                                              |
| cors                           | ^2.8.5      | Permitir peticiones cross-origin (de frontend a backend)                         |
| crypto                         | ^1.0.1      | Funciones criptográficas (firmas, hash, generación de claves)                     |
| date-fns                       | ^4.1.0      | Manipulación de fechas (formateo, cálculos)                                       |
| docxtemplater                  | ^3.61.1     | Generación de archivos `.docx` con plantillas dinámicas                          |
| docxtemplater-image-module-free| ^1.1.1      | Módulo para insertar imágenes en documentos `.docx` generados                    |
| dotenv                         | ^16.4.5     | Carga variables de entorno desde archivos `.env`                                  |
| express                        | ^4.21.1     | Framework web principal para construir las APIs                                   |
| jsonwebtoken                   | ^9.0.2      | Autenticación y autorización mediante tokens JWT                                  |
| mime-types                     | ^3.0.1      | Identificación de tipos MIME (PDF, imágenes, etc.)                                |
| multer                         | ^1.4.5-lts.1| Middleware para manejo de subida de archivos (upload)                             |
| mysql2                         | ^3.12.0     | Cliente para conectar Node.js con bases de datos MySQL                           |
| nodemailer                     | ^6.10.0     | Envío de correos electrónicos desde el servidor                                   |
| pdfkit                         | ^0.17.0     | Generación de archivos PDF de forma programática                                  |
| pizzip                         | ^3.1.8      | Librería ZIP para uso con `docxtemplater`                                         |
| sequelize                      | ^6.37.5     | ORM para mapear objetos JavaScript a tablas SQL                                   |
| socket.io                      | ^4.8.1      | Comunicación en tiempo real vía WebSocket                                         |

---

## 🛠 Dependencias de Desarrollo (`devDependencies`) en Backend

| Paquete    | Versión   | Uso en el sistema                                              |
|------------|-----------|----------------------------------------------------------------|
| nodemon    | ^3.1.7    | Reinicia el servidor automáticamente al detectar cambios       |

---

## 📦 Dependencias de Producción (`dependencies`) en Frontend


| Paquete                      | Versión     | Uso en el sistema                                                  |
|-----------------------------|-------------|---------------------------------------------------------------------|
| @emotion/react              | ^11.14.0    | Estilos CSS-in-JS para componentes React                           |
| @emotion/styled             | ^11.14.0    | Sintaxis `styled` para definir componentes con estilos             |
| @fullcalendar/interaction   | ^6.1.15     | Soporte para interacción (drag, select) en FullCalendar            |
| @fullcalendar/list          | ^6.1.15     | Vista tipo lista para eventos en FullCalendar                      |
| @fullcalendar/react         | ^6.1.15     | Integración de FullCalendar con React                              |
| @fullcalendar/timegrid      | ^6.1.15     | Vista semanal/diaria en FullCalendar                               |
| @hookform/resolvers         | ^5.0.1      | Conectores entre `React Hook Form` y validadores externos como Zod |
| @mui/icons-material         | ^6.4.11     | Iconos de Material Design listos para usar                         |
| @mui/material               | ^6.4.11     | Componentes visuales de Material UI                                |
| axios                       | ^1.7.9      | Cliente HTTP para consumo de APIs REST                             |
| dayjs                       | ^1.11.13    | Manipulación de fechas y horas                                     |
| dompurify                   | ^3.2.6      | Sanitizador de HTML (prevención XSS)                               |
| notistack                   | ^3.0.2      | Sistema de notificaciones tipo snackbar con MUI                    |
| react                       | ^19.0.0     | Librería base para construir interfaces de usuario                 |
| react-dom                   | ^19.0.0     | Renderizado de componentes React en el DOM                         |
| react-hook-form             | ^7.55.0     | Manejo de formularios eficiente con validación                     |
| react-icons                 | ^5.5.0      | Biblioteca de iconos populares (FontAwesome, Material, etc.)       |
| react-router-dom            | ^7.2.0      | Navegación y ruteo en aplicaciones React                           |
| socket.io-client            | ^4.8.1      | Comunicación en tiempo real con el backend vía WebSocket           |
| timezone                    | ^1.0.23     | Manejo de zonas horarias (limitado)                                |
| utc                         | ^0.1.0      | Utilidades para fechas en UTC (ligero y simple)                    |
| zod                         | ^3.24.2     | Validación de datos y esquemas, usado con formularios              |

---

## 🛠 Dependencias de Desarrollo (`devDependencies`) en Frontend

| Paquete                      | Versión     | Uso en el sistema                                                  |
|-----------------------------|-------------|---------------------------------------------------------------------|
| @eslint/js                  | ^9.19.0     | Configuración base de ESLint para JS moderno                       |
| @types/react                | ^19.0.8     | Tipado TypeScript para React (aunque no uses TS explícitamente)   |
| @types/react-dom            | ^19.0.3     | Tipado TypeScript para `react-dom`                                |
| @vitejs/plugin-react-swc    | ^3.5.0      | Plugin para usar React con Vite y el compilador SWC               |
| eslint                      | ^9.19.0     | Análisis estático de código JavaScript                            |
| eslint-plugin-react         | ^7.37.4     | Reglas específicas de ESLint para React                           |
| eslint-plugin-react-hooks   | ^5.0.0      | Reglas para el uso correcto de Hooks en React                     |
| eslint-plugin-react-refresh | ^0.4.18     | Soporte para recarga en caliente (`React Refresh`)                |
| globals                     | ^15.14.0    | Define variables globales reconocidas por ESLint                  |
| vite                        | ^6.1.0      | Empaquetador y servidor de desarrollo ultrarrápido                |

---

## 🧱 Arquitectura del Sistema

El sistema está compuesto por una arquitectura de tipo **cliente-servidor** dividida en dos grandes módulos: **frontend** y **backend**, los cuales se comunican mediante una API REST y canales de WebSocket.

### 🔸 Estructura General

- **Frontend (Cliente)**
- **Backend (Servidor de Aplicación)**
- **Base de Datos (Persistencia)**

---

## 🚀 Despliegue del Sistema

El sistema está desplegado en producción utilizando una arquitectura dividida en frontend y backend, cada uno con su propia configuración de entorno y herramientas de despliegue.

---

### 🌐 Frontend

- **Plataforma:** [Vercel](https://vercel.com)
- **Framework:** React 19 + Vite
- **Despliegue:** El proyecto es subido al repositorio, y Vercel realiza automáticamente el proceso de build (`vite build`) y despliegue desde la carpeta `dist`.
- **Entorno de producción:** Las variables de entorno se configuran directamente en el dashboard de Vercel (sin necesidad de `.env` local).
- **Dominio personalizado:**  
  [`https://sistemasaep.com`](https://sistemasaep.com)

---

### 🛠️ Backend

- **Servidor:** Servidor compartido con **cPanel**
- **Tecnología:** Node.js + Express
- **Manejo del entorno:**  
  - Las variables sensibles como claves JWT, rutas a la base de datos, etc., se configuran desde el panel de **cPanel → Setup Node.js App**.  
  - No se utiliza un archivo `.env` en el código fuente, todo se gestiona desde el entorno web.
- **Despliegue del código:**  
  - El backend se sube al servidor usando **administrador de archivos de cPanel**.
  - La aplicación se lanza desde la consola Node.js en cPanel.
- **Base de datos:**  
  - Motor: **MySQL**
  - Ubicación: En el mismo servidor compartido, accesible desde el mismo backend.
- **Actualizaciones:**  
  - Se realizan manualmente subiendo nuevos archivos al servidor o sobrescribiendo los existentes por FTP o cPanel.

---

### 🔐 Seguridad y Configuración

- Las claves privadas y configuraciones sensibles están protegidas dentro del entorno de cPanel, sin exponerse en el repositorio.
- No se usa Docker ni PM2, el backend corre directamente desde el entorno Node.js habilitado en cPanel.

---

<!-- Puedes agregar aquí un diagrama de flujo de despliegue si tienes uno -->

---

## 📂 Documentación del Código Fuente

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/CarpetasPrincipalesFrontend.png)

### 🖥️ Frontend (`/frontend`)

#### `public/`
- Archivos estáticos accesibles directamente desde el navegador (logos, íconos, etc).

#### `src/`
- Carpeta principal que contiene toda la lógica y estructura del sistema React.

| Carpeta          | Descripción                                                                 |
|------------------|-----------------------------------------------------------------------------|
| `components/`    | Componentes reutilizables. Incluye formularios, tablas, `ProtectedRoute`.   |
| `context/`       | Define contextos globales: `authContext`, `paginadorContext`, `headerContext`. |
| `hook/`          | Custom hooks que usan servicios. Manejan peticiones al backend eficientemente. |
| `layout/`        | Plantillas generales como `LoginLayout`.                                   |
| `pages/`         | Vistas principales del sistema, organizadas por rol (Admin, Instructor, etc). |
| `routes/`        | Configura navegación con `react-router-dom`.                               |
| `schemas/`       | Validaciones de formularios con Zod.                                       |
| `services/`      | Funciones que hacen peticiones al backend usando Axios. Divididas por modelo. |
| `style/`         | Estilos globales del sistema.                                               |
| `utils/`         | Funciones auxiliares generales.                                             |

---

### 🖧 Backend (`/server`)

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/CarpetasPrincipalesBackend.png)


| Carpeta             | Descripción                                                                 |
|---------------------|-----------------------------------------------------------------------------|
| `authentication/`   | Lógica de login, validación de usuarios, generación y verificación de JWT. |
| `config/`           | Configuraciones globales: conexión a base de datos, configuración de Multer. |
| `controllers/`      | CRUDs y acciones del sistema divididas por modelo.                         |
| `services/`         | Lógica de negocio y conexión directa con la base de datos.                 |
| `models/`           | Modelos de Sequelize que representan tablas SQL.                           |
| `routes/`           | Define los endpoints REST y enlaza con controladores.                      |
| `middlewares/`      | Funciones intermedias como `verifyToken`, validaciones, etc.               |
| `templates/`        | Plantillas base para generación de archivos Word/PDF.                      |
| `upload/`           | Carpeta para almacenar archivos subidos.                                  |
| `utils/`            | Funciones auxiliares reutilizables.                                       |

---

### 🧾 Archivos Clave del Proyecto

#### 🟦 Frontend:

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/ArchviosBackendImportantes.png)

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/ArchviosBackendImportantes2.png)

- `ProtectedRoute`: protege rutas privadas según el rol.
- `RouteLoader`: carga datos necesarios antes de renderizar la ruta.
- `useLoadDataOnRouteMatch`: sincroniza datos con rutas dinámicas.
- `useSyncSidebarWithRoute`: sincroniza vista del sidebar según URL.
- `Axios`: configuración general para llamadas a la API.

#### 🟨 Backend:

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/ArchviosFrontendImportantes.png)

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/ArchviosFrontendImportantes2.png)

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/ArchviosFrontendImportantes3.png)

- `base_datos.js`: configuración de Sequelize y conexión MySQL.
- `multerConfig.js`: configuración del middleware Multer para manejo de archivos.
- `loginUser.js`: autenticación y generación de token.
- `verifyToken.js`: middleware para validar JWT.



