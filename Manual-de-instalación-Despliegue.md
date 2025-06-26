# Manual de instalación/Despliegue

Este manual de instalación está diseñado para guiar paso a paso la configuración completa del entorno necesario para ejecutar el sistema **SAEP** en un entorno local o de producción. A través de este documento aprenderás a:

- Verificar los requisitos de hardware y software necesarios.
- Clonar correctamente el repositorio del proyecto desde GitHub.
- Instalar las dependencias del frontend y backend usando Visual Studio Code.
- Configurar las variables de entorno sensibles del sistema.
- Instanciar la base de datos con MySQL Workbench.
- Ejecutar el sistema y verificar su correcto despliegue.

> 💡 Este manual está dirigido tanto a desarrolladores como a técnicos que necesitan poner en funcionamiento el sistema por primera vez o replicarlo en nuevas máquinas.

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

## 🔄 Clonación del Repositorio

Sigue los siguientes pasos para clonar el proyecto desde GitHub usando **GitHub Desktop**:

### 1. Accede al repositorio en GitHub

- Abre tu navegador y dirígete al repositorio del proyecto.

### 2. Haz clic en el botón verde `<> Code`

- Asegúrate de que esté seleccionada la opción `HTTPS`.
- Haz clic en el ícono para copiar el enlace del repositorio.

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/ClonarRepositorioByDevGIT.png)

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/ClonarRepositorioByDevGIT2.png)


### 3. Copia el enlace bajo la pestaña `HTTPS`

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/ClonarRepositorioByDevGIT3.png)

### 4. Abre la aplicación **GitHub Desktop**

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/ClonarRepositorioByDevGIT4.png)

> Si no la tienes instalada, puedes descargarla desde:  
👉 [https://desktop.github.com](https://desktop.github.com)

### 5. En el menú, ve a `File > Clone Repository...`

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/ClonarRepositorioByDevGIT5.png)

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/ClonarRepositorioByDevGIT6.png)

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/ClonarRepositorioByDevGIT7.png)

### 6. En el campo de URL, pega el enlace del repositorio

- En la parte inferior, selecciona la carpeta donde deseas guardar el proyecto localmente.

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/ClonarRepositorioByDevGIT8.png)

### 7. Haz clic en el botón `Clone`

> Esto comenzará la descarga de los archivos del proyecto en tu computador.

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/ClonarRepositorioByDevGIT9.png)

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/ClonarRepositorioByDevGIT10.png)

### ✅ ¡Listo!

El repositorio estará clonado en tu equipo y podrás abrirlo con Visual Studio Code o cualquier editor.

---

# 📦 Cómo instalar las dependencias del sistema SAEP

Esta guía describe paso a paso cómo instalar las dependencias necesarias del backend y del frontend del sistema SAEP utilizando **Visual Studio Code**.

---

## 🧩 1. Abrir el proyecto en Visual Studio Code

1. Abre **Visual Studio Code**.

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/Repositorio.png)

2. Haz clic en el menú

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/Repositorio2.png)

3. Selecciona la carpeta donde clonaste el proyecto SAEP.
4. Haz clic en **"Seleccionar carpeta"**.

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/Repositorio3.png)

## 🗂️ 2. Estructura esperada del proyecto

Una vez abierto, el proyecto debe tener la siguiente estructura:

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/Repositorio4.png)

- `frontend`: contiene el código del cliente (React con Vite).
- `server`: contiene el código del servidor (Node.js + Express).

## 🔧 3. Instalar dependencias del Backend (`/server`)

1. En el panel lateral izquierdo, haz clic derecho sobre la carpeta `server`.
2. Selecciona:

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/Repositorio5.png)

3. Se abrirá una terminal en la parte inferior. Escribe el siguiente comando:

```bash
npm install
```

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/Repositorio6.png)

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/Repositorio7.png)


## 🔧 4. Instalar dependencias del Frontend (`/frontend`)

1. En el panel lateral izquierdo, haz clic derecho sobre la carpeta `frontend`.
2. Selecciona:

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/Repositorio8.png)


3. Se abrirá una terminal en la parte inferior. Escribe el siguiente comando:

```bash
npm install
```

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/Repositorio9.png)

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/Repositorio10.png)

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/Repositorio11.png)

---

# ⚙️ CONFIGURACIÓN DE VARIABLES DE ENTORNO

## Backend (`server/.env`)

### 📁 1. Variables de entorno del Backend (`/server`)

1. Abre Visual Studio Code.
2. En el explorador lateral, haz clic derecho sobre la carpeta `server`.
3. Selecciona la opción crear nuevo archivo o new File
![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/RepositorioEnv.png)
4. Nombra el archivo `.env`

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/RepositorioEnv2.png)

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/RepositorioEnv3.png)


## 🌱 2.  Archivo `.env` del Backend (Explicación variable por variable)

Una vez creado el archivo `.env`, copia y pega las siguientes variables. Aquí se explica qué significa cada una:

```env
NODE_ENV = development
DB_HOST = localhost
DB_USER = root
DB_PASS = PassWordBD
DB_NAME = sistema_seguimiento
SECRET_JWT_KEY = raN{h)LtaDii2iD9ChB:SFRM[EPhwE_q*9G}Fy(4Rh+pLpbYJvMST4WSYRpRmrMt@xKBL/f{tu]]-6d@10mkPN1E)1)Hn:JJVL46Utq?MJ$E4JG&46g}q(K;EXSMy0f9z-A2cSiv)(cQqy!M?1yRF9gH%v#/E05/f*AG?N}6:75,iLw{bUfW;TvUF-d]2S#[g/}_3eWBdVdfZVxar66fxKQA{=e@z_AfFy5R])Rrvk0L##F;SLemXmf+G-:2w*nj-8X7=cE3w!q@WWbafuR,mUh$m}fU=}W2$KHXe0P{y$7
SMTP_HOST= correo@correos.com
SMTP_PORT=26
SMTP_USER = corrreoPassword
SMTP_PASS = P3SSWORD
FRONTEND_URL=https://sistemasaep.com
PORT= 3000
GOOGLE_API_KEY=AIzaSyB_gqQ0PXdFIw2Z4Q312VjbETN8Npq-TBQ
```


| Variable              | Valor (Ejemplo)                                      | ¿Para qué sirve?                                                                 |
|-----------------------|------------------------------------------------------|----------------------------------------------------------------------------------|
| `NODE_ENV`            | `development`                                        | Define el entorno de ejecución. Puede ser `development` o `production`.         |
| `DB_HOST`             | `localhost`                                          | Dirección del host donde corre MySQL (normalmente local en desarrollo).         |
| `DB_USER`             | `root`                                               | Usuario de la base de datos MySQL.                                              |
| `DB_PASS`             | `PassWordBD`                                             | Contraseña para acceder a MySQL.                                                |
| `DB_NAME`             | `sistema_seguimiento`                                | Nombre de la base de datos que usará el sistema.                                |
| `SECRET_JWT_KEY`      | `raN{...}W2$KHXe0P{y$7`                              | Clave secreta usada para firmar los tokens JWT. Debe ser segura y privada.      |
| `SMTP_HOST`           | `corrreoPassword.com`                           | Servidor SMTP para enviar correos electrónicos.                                 |
| `SMTP_PORT`           | `26`                                                 | Puerto usado por el servidor SMTP (normalmente 25, 465, 587 o personalizado).   |
| `SMTP_USER`           | `corrreoPassword`                  | Correo usado como remitente para enviar notificaciones.                         |
| `SMTP_PASS`           | `P3SSWORD`                                       | Contraseña del correo SMTP. **Debe mantenerse segura.**                         |
| `FRONTEND_URL`        | `https://sistemasaep.com`                              | URL del frontend. Usado por el backend para redirecciones o CORS.               |
| `PORT`                | `3000`                                               | Puerto en el que corre el servidor backend.                                     |
| `GOOGLE_API_KEY`      | `AIzaSyB_gqQ0...`                                     | Clave de API de Google para servicios como Maps o Drive.                        |


Guarda con `Ctrl + S`.

> ⚠️ **Nota importante sobre configuración del `.env`:**  
> Algunos campos como `DB_HOST`, `DB_USER`, `DB_PASS`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `FRONTEND_URL` y `GOOGLE_API_KEY` **deben ser personalizados** con tus credenciales y valores reales según el entorno donde estés trabajando.
>
> 🔐 El valor `SECRET_JWT_KEY` se utiliza para firmar y verificar los tokens de sesión (JWT). Si cambias esta clave **después de haber iniciado sesión o creado usuarios**, **los tokens anteriores dejarán de funcionar** y todos los usuarios deberán volver a iniciar sesión.  
> - **En entorno de desarrollo**, puedes regenerar esta clave sin problema si reinicias o borras los tokens.  
> - **En producción**, debes mantener esta clave estable o aplicar una rotación segura para no invalidar accesos.
>
> 🌐 La variable `FRONTEND_URL` también debe ajustarse según el entorno:
> - Si trabajas **en local**, usa:
>   ```
>   FRONTEND_URL=http://localhost:5173
>   ```
> - Si vas a hacer un **despliegue**, coloca la URL pública del frontend (por ejemplo):
>   ```
>   FRONTEND_URL=https://sistemasaep.com
>   ```
> Es importante que esta URL coincida con la dirección desde donde se cargará el frontend, ya que el backend la usará para validar origenes (por ejemplo, en CORS o redirecciones).
>
> ✅ Para iniciar sesión desde el frontend, abre el navegador en:  
> `http://localhost:5173` (o la URL que corresponda según tu caso)  
> Utiliza las credenciales del usuario administrador que se inserta automáticamente desde el script SQL de la base de datos.


## Frontend (`frontend/.env`)

### 📁 1. Variables de entorno del Frontend (`/frontend`)

1. Abre Visual Studio Code.
2. En el explorador lateral, haz clic derecho sobre la carpeta `server`.
3. Selecciona la opción crear nuevo archivo o new File
4. Nombra el archivo `.env`

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/RepositorioEnv4.png)

## 🌐 2. Archivo `.env` del Frontend (Explicación variable por variable)

Una vez creado el archivo .env, copia y pega las siguientes variables. Aquí se explica qué significa cada una:

```env
VITE_APP_BACKEND_API_URL=https://apiandrey.jsebastiandq.com
VITE_APP_MODE=development   
VITE_APP_SOCKET_URL=https://apiandrey.jsebastiandq.com
```
| Variable                   | Valor (Ejemplo)                 | ¿Para qué sirve?                                                                 |
|----------------------------|----------------------------------|----------------------------------------------------------------------------------|
| `VITE_APP_BACKEND_API_URL` | `http://localhost:3000/api`     | URL base del backend que usará el frontend para hacer peticiones HTTP (API).    |
| `VITE_APP_MODE`            | `development`                   | Indica el modo de ejecución del frontend. Puede ser `development` o `production`.|
| `VITE_APP_SOCKET_URL`      | `http://localhost:3000`         | Dirección del servidor para establecer conexión con WebSockets (si aplica).     |

Guarda con `Ctrl + S`.

> 📌 **Nota sobre variables de entorno del frontend:**  
> Los valores de las variables en el archivo `.env` del frontend deben adaptarse según el entorno donde se va a ejecutar la aplicación.
>
> - Si estás trabajando **en local**, usa URLs con `http://localhost` y los puertos correctos que esté usando tu backend (`3000`, por ejemplo):
>   ```env
>   VITE_APP_BACKEND_API_URL=http://localhost:3000/api
>   VITE_APP_SOCKET_URL=http://localhost:3000
>   ```
>
> - Si vas a hacer un **despliegue en la nube o servidor externo**, asegúrate de:
>   - Usar una URL pública válida, como:
>     ```env
>     VITE_APP_BACKEND_API_URL=https://api.tuservidor.com
>     VITE_APP_SOCKET_URL=https://api.tuservidor.com
>     ```
>   - Que el backend tenga configurado correctamente **CORS** para aceptar peticiones desde el dominio del frontend.
>
> El valor de `VITE_APP_MODE` puede mantenerse en `development` para pruebas o cambiarse a `production` si haces una build para producción, aunque Vite lo ajusta automáticamente según el comando usado (`vite build` o `vite dev`).

---

# 🗄️ CÓMO INSTANCIAR LA BASE DE DATOS DEL SISTEMA

## ⚙️ Configuración inicial de la base de datos

1. Abre **MySQL Workbench 8.0 CE**.

   ![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/BaseDatos.png)

2. Crea una nueva base de datos llamada `sistema_seguimiento`.

   ![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/BaseDatos2.png)

   ![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/BaseDatos3.png)

3. Configura el **Charset** y **Collation**:
   - Charset: `utf8mb4`
   - Collation: `utf8mb4_0900_ai_ci`

   ![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/BaseDatos4.png)

   ![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/BaseDatos5.png)

4. Haz clic en **Apply** para confirmar la creación de la base de datos.

   ![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/BaseDatos6.png)

5. Reinicia Workbench para que la base de datos aparezca en la lista.

   ![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/BaseDatos7.png)

---

# 📜 Ejecutar el script de la base de datos

1. Abre **Visual Studio Code** y navega a la carpeta `Base de datos`.

   ![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/BaseDatos8.png)

2. Abre el archivo `.sql` que contiene el script con las estructuras necesarias.

   ![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/BaseDatos9.png)

3. En Workbench:
   - Crea un nuevo archivo SQL (query tab).
   - Copia el contenido del archivo `.sql` desde VS Code y pégalo en el nuevo archivo.

   ![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/BaseDatos10.png)

4. Asegúrate de seleccionar la base de datos `sistema_seguimiento` antes de ejecutar.

   ![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/BaseDatos11.png)

5. Ejecuta el script haciendo clic en el ícono del rayo ⚡.

   ![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/BaseDatos12.png)

---

> 👤 **Nota importante sobre el usuario administrador:**  
> Al ejecutar el script `.sql` se crea automáticamente un usuario administrador por defecto.  
> Si vas a utilizar el sistema en producción, es **obligatorio cambiar la contraseña de este usuario** al iniciar sesión por primera vez para evitar riesgos de seguridad.  
> Este usuario puede utilizarse para ingresar al sistema desde el frontend en `http://localhost:5173` (o la URL correspondiente si está desplegado).

---

## ▶️ CÓMO EJECUTAR EL SISTEMA PARA VERIFICAR SU DESPLIEGUE

1. Abre Visual Studio Code.
2. Abre terminal en `frontend` y `server`.

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/EjecucionBackend.png)

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/EjecucionFrontend.png)

3. Ejecuta en cada terminal:

```bash
npm run dev
```

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/EjecucionBackend2.png)

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/EjecucionFrontend2.png)

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/EjecucionBackend3.png)

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/EjecucionFrontend3.png)

---

# 🔐 INGRESO AL SISTEMA 

1. Ingrese las credenciales en la pantalla de inicio de sesión.  

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/VerficarEjecucion.png)

2. Si las credenciales son correctas, accederá al sistema.  

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/VerficarEjecucion2.png)

---

## ❗ ERRORES COMUNES

### 🔑 Error: inicio de sesión fallido (DB_PASS inválido)

- Verifique el archivo `.env` en la carpeta del backend.
- Asegúrese de que el valor de `DB_PASS` coincida con la contraseña de su usuario en **MySQL Workbench**.
- Guarde los archivos y reinicie los servidores (frontend y backend) para aplicar los cambios.

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/Error.png)

![](https://github.com/AndreyPalencia/proyecto_sistema_seguimiento_adso/blob/main/wiki_imagenes/Error2.png)
