# Documento IEEE 830 de ClinicFlow
[Enlace al documento de la Aplicación](https://docs.google.com/document/d/1G6qgykhMmWbtVqbl4aMeFCjWxJv_-z-K/edit?usp=sharing&ouid=103128818735446352995&rtpof=true&sd=true)

# Planilla de Historias de Usuario
[Enlace la Planilla](https://docs.google.com/spreadsheets/d/18EPxBt7G_lrsgXSksWANoMvUfd3_l3KW/edit?usp=sharing&ouid=103128818735446352995&rtpof=true&sd=true)


# Frontend
## Estructura de menú
_Home - Producto - Servicios - Precios - Contacto_

## Estructura del Frontend
<img width="452" height="512" alt="image" src="https://github.com/user-attachments/assets/22f37c31-671c-4645-8485-db5294fc93bf" />


# Backend
## Diagrama DER conceptual
<img width="998" height="237" alt="image" src="https://github.com/user-attachments/assets/7cd4fc9a-a819-4aae-9273-25bd696238e0" />

## Diagrama DER lógico
<img width="1360" height="1760" alt="DER-CLINICFLOW" src="https://github.com/user-attachments/assets/d80a4f26-be5f-47fe-a78d-3dbf6c1a54d6" />


## Diagrama de clases

```mermaid
classDiagram
    class Usuario {
        -id_usuario : int
        -nombre_usuario : str
        -nombre : str
        -apellido : str
        -email : str
        -contrasena : str
        -direccion : str
        -rol : str
        +__init__(id_usuario, nombre_usuario, ...)
        +__str__() str
        +obtener_datos_personales() dict
        +actualizar_datos(...) bool
        +_validar_contrasena(contrasena) tuple
        +registrar_nuevo_usuario(...) Usuario
        +iniciar_sesion(nombre_usuario, contrasena) Usuario
    }
    
    class Administrador {
        +visualizar_todos_los_usuarios()
        +eliminar_usuario_por_id(id_usuario)
        +cambiar_rol_usuario(id_usuario, nuevo_rol)
        +crear_plan()
        +listar_plan()
        +editar_plan()
        +eliminar_plan()
    }
    
    class UsuarioEstandar {
        + obtener_plan_activo()
        + comprar_plan()
        + cancelar_plan()
    }
    
    Usuario <|-- Administrador
    Usuario <|-- UsuarioEstandar
```
