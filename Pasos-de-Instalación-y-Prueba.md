# ⚡ Pasos para la instalación y prueba de ClinicFlow
Este documento describe cómo instalar y probar el proyecto ClinicFlow en tu entorno local.

-----

## 🛠️ Stack Tecnológico

### Frontend
- HTML5: Estructura semántica de la aplicación

- CSS3: Estilos y diseño responsive

- JavaScript: Interactividad y dinamismo en el cliente

- Bootstrap 5: Framework CSS para diseño responsivo y componentes predefinidos

### Backend
- Python 3.13.2: Lógica de negocio y API del servidor

- MySQL 8.0+: Base de datos relacional para almacenamiento persistente


### Control de Versiones
- Git: Sistema de control de versiones

- GitHub: Plataforma de alojamiento y colaboración

## 📋 Prerrequisitos
- Navegador web moderno (Chrome, Firefox, Safari, Edge)

- Python 3.13.2 instalado

- MySQL Server 8.0+ instalado y ejecutándose

- Git instalado

-----

## 📁 Estructura del Proyecto

ClinicFlow/  
├── front/          # Código del frontend (HTML, CSS, JavaScript)  
├── back/           # Código del backend (Python, SQL)  
├── docs/           # Documentación adicional  

-----

## 🖥️ Frontend
- Clonar el repositorio
bash  
git clone https://github.com/ISPC-WEB-2025/ClinicFlow.git
- Navegar al directorio del proyecto
bash  
cd ClinicFlow
- Visualizar el frontend
Navega a la carpeta frontend:

bash  
cd front
### 🔹 Opción Local
Abrir el archivo index.html directamente en tu navegador web

### 🔹 Opción Online
Acceder a la versión en línea a través de **[GitHub Pages](https://ispc-web-2025.github.io/ClinicFlow/front/)**

### Credenciales 
### 🔹 Opción Hardcodeada
			"id": "user_admin_001",
			"nombre": "Admin",
			"apellido": "ClinicFlow",
			"email": "admin@clinicflow.com",
			"password": "Admin123*",
			"telefono": "+54 9 351 123 4567",
			"dni": "32.456.789",
			"fechaRegistro": "2024-01-15T10:30:00.000Z",
			"activo": true,
			"rol": "Administrador"
		
		
			"id": "user_test_002",
			"nombre": "Usuario",
			"apellido": "Prueba",
			"email": "usuario@test.com",
			"password": "Test123*",
			"telefono": "",
			"dni": "",
			"fechaRegistro": "2024-02-20T14:45:00.000Z",
			"activo": true,
			"rol": "Usuario"

			"id": "user_demo_003",
			"nombre": "Demo",
			"apellido": "Demostración",
			"email": "demo@clinicflow.com",
			"password": "Demo2025*",
			"telefono": "+54 9 351 999 8877",
			"dni": "28.765.432",
			"fechaRegistro": "2024-03-10T09:15:00.000Z",
			"activo": true,
			"rol": "Usuario"


### 🔹 Opción Registro Local
Debes registrar un usuario y loguear con el correo y la contraseña elegidos (Se guardan en localstorage)


### Servicio de envio de consultas
* Mail a donde llegan los mensajes del form de contacto: clinicflow.ispc@gmail.com (contraseña> ispc1234)
* Servicio SMTP usado para el envío de mails: web3forms > https://web3forms.com/
* Public Access Key de web3form > 769bdd25-3a34-409f-a791-34ae6d13e0d3


-----

## Backend

### 📋 Requisitos Previos

  * **Python 3.13** o superior
  * **MySQL Server** instalado y ejecutándose
  * **Git** (opcional, para clonar el repositorio)

-----

### 🚀 Instalación

#### 1\. Crear y Activar Entorno Virtual

Crea un entorno virtual para aislar las dependencias del proyecto.

```bash
# Crear entorno virtual
python -m venv venv

# Activar entorno virtual
# En Windows:
venv\Scripts\activate
# En Linux/macOS:
source venv/bin/activate
```

#### 2\. Instalar Dependencias

Instala todas las librerías necesarias listadas en `requirements.txt`.

```bash
pip install -r requirements.txt
```

-----

### 🗃️ Configuración de Base de Datos

Tienes dos opciones para configurar la base de datos:

#### Opción 1: Configuración Automática (Recomendada)

El sistema creará la configuración y la base de datos de manera automática al ejecutar la aplicación por primera vez.

1.  **Ejecuta la aplicación:**

    ```bash
    python main.py
    ```

2.  **Configuración inicial:**

      * Si no existe `config.ini`, el sistema te pedirá los datos de conexión. Puedes usar los valores por defecto presionando **Enter**.
      * La base de datos se creará automáticamente si no existe.
      * Se insertará un usuario administrador por defecto.

3.  **Credenciales por defecto:**

      * **Usuario**: `admin`
      * **Contraseña**: `admin123`
      * **Rol**: `administrador`

#### Opción 2: Configuración Manual con Scripts SQL

Si prefieres crear la base de datos manualmente:

1.  **Ejecutar scripts SQL en orden:**
    ```sql
    -- Primero ejecutar:
    mysql -u root -p < proyecto_usuarios_db.sql

    -- Luego ejecutar:
    mysql -u root -p < usuarios.sql
    ```
2.  **Crear archivo de configuración:**
    Crea un archivo `config.ini` en la raíz del proyecto con la siguiente estructura:
    ```ini
    [DATABASE]
    host = localhost
    database = proyecto_usuarios_db
    user = root
    password = tu_contraseña_mysql
    ```
3.  **Ejecutar la aplicación:**
    ```bash
    python main.py
    ```

-----

### ⚙️ Configuración Personalizada

#### Editar Configuración de Base de Datos

Puedes modificar los parámetros de conexión editando el archivo `config.ini`:

```ini
[DATABASE]
host = localhost          # Cambiar si MySQL está en otro servidor
database = mi_base_datos  # Nombre de tu base de datos
user = mi_usuario         # Tu usuario de MySQL
password = mi_contraseña  # Tu contraseña de MySQL
```

#### Recrear Configuración

Si necesitas reconfigurar la base de datos, simplemente elimina el archivo `config.ini`, vuelve a ejecutar la aplicación y se te solicitarán los nuevos parámetros.

-----

### 📁 Estructura del Proyecto (backend)

```
ClinicFlow/
└── back/
    ├── db/
    │   ├── proyecto_usuarios_db.sql
    │   └── usuarios.sql
    ├── src/
    │   ├── __pycache__/
    │   ├── classes/
    │   ├── config.ini
    │   ├── database.py
    │   └── main.py
    ├── venv/
    └── requirements.txt
```

-----

### 🎯 Próximos Pasos

Una vez completada la instalación, la aplicación estará lista para usar. Puedes iniciar sesión con las credenciales del administrador por defecto para crear nuevos usuarios y gestionar roles y permisos según sea necesario.

-----

## 🐛 Solución de Problemas

### Problemas de Conexión a la Base de Datos

Si la aplicación no puede conectarse a MySQL:

  * **Verifica el estado del servicio:** Asegúrate de que **MySQL** esté ejecutándose en tu sistema.

  * **Revisa las credenciales:** Confirma que el **usuario** y la **contraseña** en `config.ini` sean correctos y que el usuario tenga los permisos necesarios para acceder y crear la base de datos.

  * **Verifica el puerto:** Por defecto, MySQL usa el puerto `3306`. Si estás usando uno diferente, actualiza la línea `host` en `config.ini` para incluirlo:

    ```ini
    host = localhost:3307
    ```

-----

### Problemas con el Entorno o Dependencias

Si la aplicación no se ejecuta o encuentras errores relacionados con módulos de Python:

  * **Verifica la versión de Python:** El proyecto requiere **Python 3.13.2**. Puedes verificar tu versión con el siguiente comando:

    ```bash
    python --version
    ```

  * **Reinstala las dependencias:** Si sospechas que hay un problema con las dependencias instaladas, puedes seguir estos pasos para limpiar y reinstalar todo desde cero:

    ```bash
    # Desactivar el entorno virtual
    deactivate

    # Eliminar el entorno virtual
    rm -rf venv  # En Linux/macOS
    rmdir /s venv  # En Windows

    # Crear e instalar de nuevo
    python -m venv venv
    source venv/bin/activate  # o venv\Scripts\activate en Windows
    pip install -r requirements.txt
    ```

-----

### Problemas con el Frontend

Si tienes errores visuales o de funcionalidad en el navegador:

  * **Limpia la caché del navegador:** A veces, el navegador carga versiones antiguas de los archivos. Limpiar la caché suele solucionar estos problemas.
  * **Revisa la consola del navegador:** Presiona **F12** y revisa la consola para ver si hay errores de **JavaScript** que puedan estar impidiendo el correcto funcionamiento del frontend.