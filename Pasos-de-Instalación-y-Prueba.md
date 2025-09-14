# ⚡ Pasos para la instalación y prueba de ClinicFlow
Este documento describe cómo instalar y probar el proyecto ClinicFlow en tu entorno local.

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

## 📁 Estructura del Proyecto

ClinicFlow/  
├── front/          # Código del frontend (HTML, CSS, JavaScript)  
├── back/           # Código del backend (Python, SQL)  
├── docs/           # Documentación adicional  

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
Acceder a la versión en línea a través de [GitHub Pages](https://ispc-web-2025.github.io/ClinicFlow/front/)

## ⚙️ Backend

## 🐛 Solución de Problemas
### Error de conexión a la base de datos
- Verificar que MySQL esté ejecutándose

- Confirmar las credenciales en el archivo .env

- Asegurarse de que la base de datos existe

### Problemas de versión de Python
- Verificar la versión instalada: python --version

- Asegurarse de tener Python 3.13.2

### Issues con el frontend
- Limpiar la cache del navegador

- Verificar la consola del navegador para errores JavaScript