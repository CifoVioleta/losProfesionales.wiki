# classDiagram
```mermaid
   classDiagram
    class Usuario {
        -String nombre
        -String apellidos
        -String email
        -String telefono
        -String avatar
    }
    
    class Profesional {
        -String nombreEmpresa
        -String cif
        -String[] especialidades
        +crearServicio()
        +activarServicio()
        +suspenderServicio()
        +aceptarSolicitud()
    }
    
    class Empleador {
        -String nombreEmpresa
        -String cif
        +solicitarServicio()
        +cancelarServicio()
    }
    
    class Servicio {
        -String tipo
        -Profesional profesional
    }
    
    class Solicitud {
        -Servicio servicio
        -Empleador empleador
        -Profesional profesional
        -String estado
    }
    
    Usuario <|-- Profesional
    Usuario <|-- Empleador
    Profesional <-- Servicio
    Empleador <-- Solicitud
    Profesional --> Solicitud : aceptarSolicitud()

```