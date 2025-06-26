# Manual de instalación

---

## 🔧 REQUISITOS DE HARDWARE

### Requisitos Mínimos

- Procesador: Intel Core i3 (8ª generación) o AMD Ryzen 3  
- Memoria RAM: 8 GB  
- Disco Duro: 5 GB de espacio libre  
- Sistema Operativo: Windows 10 (64 bits) o superior  
- Conectividad: Puerto disponible para localhost (puertos 4000 y 5173)

### Requisitos Recomendados

- Procesador: Intel Core i5 o superior / AMD Ryzen 5  
- Memoria RAM: 16 GB  
- Disco Duro: SSD con al menos 10 GB libres  
- Sistema Operativo: Windows 10/11 o una distro Linux moderna  
- Conectividad: Navegador moderno (Chrome, Edge o Firefox)

---

## 💻 REQUISITOS DE SOFTWARE

- **Node.js** v20.18.0  
- **npm** (incluido con Node.js)  
- **MySQL Server y MySQL Workbench**  
- **Navegador web moderno**: Chrome, Edge o Firefox  
- **Editor de código**: Visual Studio Code  
- **GitHub Desktop**

---

## 🛠️ REQUISITOS DE ENTORNO

### Lenguajes y Entorno de Ejecución

- JavaScript (ES6+)
- Node.js v20.18.0
- Git

### Frameworks y Librerías

- React (con Vite)
- Express.js

### Manejadores de Paquetes

- npm

### Base de Datos

- MySQL  
- MySQL Workbench

### Sistemas Operativos Compatibles

- Windows 10/11  
- Linux (Ubuntu 20.04 o superior)

---

## 🔄 CLONACIÓN DEL REPOSITORIO

1. Ingresa al repositorio en GitHub.  
2. Haz clic en el botón verde **Code**.  
   > **[Imagen aquí: botón Code en GitHub]**
3. Copia la URL HTTPS.
4. Abre GitHub Desktop.  
   > **[Imagen aquí: GitHub Desktop - File > Clone repository]**
5. Pega la URL y elige la carpeta destino.
6. Haz clic en **Clone**.

---

## 📦 CÓMO INSTALAR LAS DEPENDENCIAS

1. Abre Visual Studio Code.
2. Ve a **File > Open folder** y selecciona el proyecto.  
   > **[Imagen aquí: Selección de carpeta en VS Code]**
3. Para instalar el Backend:
   - Haz clic derecho en la carpeta `server` > **Open in integrated terminal**
   - Escribe: `npm install` y presiona Enter  
   > **[Imagen aquí: terminal con npm install]**
4. Para el Frontend:
   - Haz clic derecho en la carpeta `frontend` > **Open in integrated terminal**
   - Escribe: `npm install` y presiona Enter  
   > **[Imagen aquí: instalación exitosa]**

---

## ⚙️ CONFIGURACIÓN DE VARIABLES DE ENTORNO

### Backend (`server/.env`)

Crea un archivo llamado `.env` y pega lo siguiente:

## 🌱 Archivo `.env` del Backend (Explicación variable por variable)

| Variable              | Valor (Ejemplo)                                      | ¿Para qué sirve?                                                                 |
|-----------------------|------------------------------------------------------|----------------------------------------------------------------------------------|
| `NODE_ENV`            | `development`                                        | Define el entorno de ejecución. Puede ser `development` o `production`.         |
| `DB_HOST`             | `localhost`                                          | Dirección del host donde corre MySQL (normalmente local en desarrollo).         |
| `DB_USER`             | `root`                                               | Usuario de la base de datos MySQL.                                              |
| `DB_PASS`             | `123456`                                             | Contraseña para acceder a MySQL.                                                |
| `DB_NAME`             | `sistema_seguimiento`                                | Nombre de la base de datos que usará el sistema.                                |
| `SECRET_JWT_KEY`      | `raN{...}W2$KHXe0P{y$7`                              | Clave secreta usada para firmar los tokens JWT. Debe ser segura y privada.      |
| `SMTP_HOST`           | `correos.com`                           | Servidor SMTP para enviar correos electrónicos.                                 |
| `SMTP_PORT`           | `26`                                                 | Puerto usado por el servidor SMTP (normalmente 25, 465, 587 o personalizado).   |
| `SMTP_USER`           | `codigos@correos.com`                  | Correo usado como remitente para enviar notificaciones.                         |
| `SMTP_PASS`           | `password112`                                       | Contraseña del correo SMTP. **Debe mantenerse segura.**                         |
| `FRONTEND_URL`        | `http://localhost:5173`                              | URL del frontend. Usado por el backend para redirecciones o CORS.               |
| `PORT`                | `3000`                                               | Puerto en el que corre el servidor backend.                                     |
| `GOOGLE_API_KEY`      | `AIzaSyB_gqQ0...`                                     | Clave de API de Google para servicios como Maps o Drive.                        |


Guarda con `Ctrl + S`.

### Frontend (`frontend/.env`)

Crea un archivo `.env` y agrega:

