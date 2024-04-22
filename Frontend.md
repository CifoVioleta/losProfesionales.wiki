# Estructura de Proyecto

## Font End

local host: http://localhost:5173/

### Base de datos

__* empleadores__:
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

__* profesionales__:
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

__* servicios__:
    + id_servicio (clave primaria)
    + nombre_servicio
    + servicios_ofrecidos:
    + id_profesional (clave foránea de la tabla profesionales)
    + id_servicio (clave foránea de la tabla servicios)

__* solicitudes_servicio__:
    + id_solicitud (clave primaria)
    + id_empleador (clave foránea de la tabla empleadores)
    + id_servicio (clave foránea de la tabla servicios)

### Diagrama de flujo

![Diagramas técnicos - Diagrama de flujo](https://github.com/CifoVioleta/losProfesionales/assets/166707469/97bc91b4-cf7b-46bf-ba8d-7fd14333e1e9)
