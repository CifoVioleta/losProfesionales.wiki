# Estructura de Proyecto

## Font End

local host: http://localhost:5173/

### Base de datos

*  __empleadores__:
   * id_empleador (clave primaria)
   * nombre
   * apellidos
   * email
   * telefono
   * dni
   * avatar
   * nickname
   * cif
   * nombre_empresa

*  __profesionales__:
   * id_profesional (clave primaria)
   * nombre
   * apellidos
   * email
   * telefono
   * dni
   * avatar
   * nickname
   * cif
   * nombre_empresa

*  __servicios__:
   + id_servicio (clave primaria)
   + nombre_servicio
*  __servicios_ofrecidos__:
   + id_profesional (clave foránea de la tabla profesionales)
   + id_servicio (clave foránea de la tabla servicios)

*  __solicitudes_servicio__:
   + id_solicitud (clave primaria)
   + id_empleador (clave foránea de la tabla empleadores)
   + id_servicio (clave foránea de la tabla servicios)

### Diagrama de flujo

![Diagramas técnicos - Diagrama de flujo](https://github.com/CifoVioleta/losProfesionales/assets/166707469/97bc91b4-cf7b-46bf-ba8d-7fd14333e1e9)

### Diagrama de Clases


```mermaid
   classDiagram

class Usuario {
    - nombre: string
    - apellidos: string
    - email: string
    - telefono: string
    - dni: string
    - avatar: string
    - nickname: string
}

class Empleador {
    - nombre: string
    - apellidos: string
    - email: string
    - telefono: string
    - dni: string
    - avatar: string
    - nickname: string
}

class Profesional {
    - nombre: string
    - apellidos: string
    - email: string
    - telefono: string
    - dni: string
    - avatar: string
    - nickname: string
    - cif: string
    - nombreEmpresa: string
    - servicios: Servicio[]
}

class Servicio {
    - titulo: string
    - descripcion: string
    - tipologia: string
    + constructor(titulo: string, descripcion: string, tipologia: string)
    + editar(titulo: string, descripcion: string, tipologia: string)
}

Usuario "1" --> "0..1" Empleador : es un
Usuario "1" --> "0..1" Profesional : es un

Profesional "1" --> "0..*" Servicio : tiene
Empleador "1" --> "0..*" Servicio : ha solicitado


```
## Diagrama de casos de uso

```mermaid


left to right direction
skinparam packageStyle rectangle

actor Usuario
actor Empleador
actor Profesional

rectangle "Frontend" {
    Usuario --> (Buscar Servicios)
    Usuario --> (Registrarse)
    Usuario --> (Buscar Profesionales)

    Empleador --> (Editar Perfil)
    Empleador --> (Solicitar Servicio)
    Empleador --> (Gestionar Solicitudes)
    Empleador --> (Registro de Servicios)
    Empleador --> (Confirmar Servicio Finalizado)
    Empleador --> (Contactar con Profesional)

    Profesional --> (Registrar Servicio)
    Profesional --> (Editar Estado de Servicio)
    Profesional --> (Editar Servicio)
    Profesional --> (Eliminar Servicio)
    Profesional --> (Confirmar o Rechazar Solicitud)
    Profesional --> (Finalización de Servicio)
    Profesional --> (Registro de Trabajos)
}


```

```mermaid
journey
    title My working day
    section Go to work
      Make tea: 5: Me
      Go upstairs: 3: Me
      Do work: 1: Me, Cat
    section Go home
      Go downstairs: 5: Me
      Sit down: 5: Me

```