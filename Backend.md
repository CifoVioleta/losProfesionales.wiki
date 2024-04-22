# classDiagram
```mermaid
   classDiagram
    class Usuario {
        -String nombre "NN"
        -String apellidos
        -String email
        -String telefono
        -String avatar

    }
    
    class Profesional {
        -String[] especialidades
        +activarServicio()
        +suspenderServicio()
        +aceptarSolicitud()
    }
    
    class Empleador {
        -String empresa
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