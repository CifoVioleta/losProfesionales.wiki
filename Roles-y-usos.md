## Roles
### 1. **Usuario**  
Navega sin necesidad de estar logueado
### 2. **Empleador**  
Necesita estar logueado para solicitar un servicio 
*  __Datos Personales__:
   * Nombre
   * Apellidos
   * Email
   * Teléfono
   * DNI (id)
   * Avatar
   * NickName
*  __Datos de Empresa (si aplica)__:
   * CIF
   * Nombre de la empresa 
*  __Servicios Solicitados__:
   * Lista de servicios solicitados [] 
### 3. **Profesional**  
Necesita estar loguedao para ofrecer servicios y recibir solicitudes de Empleadores
*  __Datos Personales__:
   * Nombre
   * Apellidos
   * Email
   * Teléfono
   * DNI (id)
   * Avatar
   * NickName
*  __Datos de Empresa (si aplica)__:
   * CIF
   * Nombre de la empresa 
*  __Servicios Ofrecidos__:
   * Lista de servicios ofrecidos [ ]

## User Stories

### Como Usuario:

1. **Buscar servicios**. 
 * El usuario podrá encontrar todos los servicios listados de cada categoría para ser seleccionados individualmente y acceder a los detalles del servicio. 

2. **Registrarse como**. 
 * El usuario al registrarse ha de seleccionar el rol de Empleador o Profesional y este determinará el tipo de alta. Como Profesional estará obligado a dar de alta un primer servicio.

3. **Buscar Profesionales**. 
 * El usuario podrá realizar una búsqueda por profesionales y sus categorías de servicios, pudiendo acceder a sus fichas técnicas.

4. **friendly design** 
 * Como usuario queremos que la información sea clara, que la experiencia de navegación sea fácil e intuitiva


### Como Empleador:

1. **Editar perfil**. 
 * El usuario podrá editar en su perfil de usuario los siguientes campos:
  * añadir o editar teléfono,
  * avatar
  * nickName

2. **Solicitar servicio**. 
 * El empleador localiza el servicio que quiere y envía la solicitud al profesional, que tendrá que aceptarla o rechazarla.

3. **Gestionar solicitudes**. 
 * El empleador podrá cancelar la solicitud o modificar las condiciones (el calendario) y quedara otra vez pendiente de aprobación por parte del profesional

4. **Registro de servicios**. 
 * El empleador podrá revisar la relación de los servicios finalizados con sus respectivos profesionales
5. **Confirmación de servicio finalizado**. 
 * El empleador tendrá que dar su conformidad a la finalización del servicio liberando el pago.

6. **Contactar con Profesional**. 
 * Un empleador quiere tener más información de un servicio antes de solicitarlo o durante la ejecución del mismo 


### Como Profesional:

1. **Registrar Servicio**. 
 * Durante el registro como profesional el usuario debe de dar de alta un servicio con: un título, una descripción y seleccionar una tipología

2. **Editar estado de Servicio (activo / suspendido)**. 
 * El profesional podrá desactivar y reactivar voluntariamente el servicio sin eliminarlo del listado general para adecuarse a su disponibilidad laboral. 

3. **Editar Servicio**.
 * Como profesional, quiero poder editar la información de un servicio existente.
  
4. **Eliminar Servicio**.
 * Como profesional, quiero poder eliminar un servicio que ya no deseo ofrecer.

5. **Confirmación o rechazo de solicitud**. 

6. **Finalización de servicio**. 
 * El profesional una vez terminado el servicio solicita la conformidad del resultado al empleador.

7. **Registro de trabajos**. 
 * El profesional quiere consultar todos sus servicios realizados con sus empleadores y tiempos transcurridos.


## User Case

### Como Usuario
1. **Buscar servicios**.
 * Mediante los botones que agrupan las 3 categorías iniciales (_FrontEnd_, _BackEnd_ y _DevOps_)
2. **Solicitar servicios**.
 * Al intentar solicitar un servicio te pedirá loguearte o crear una cuenta, la cual tendrá el rol de empleador
3. **Buscar Profesionales**.
 * Mediante un botón aparecerá el listado de todos los profesionales con sus categorías de servicios. Al seleccionar un profesional se accederá a la ficha de ese profesional con el listado de todos sus servicios.
4. **friendly design** 
 * Botones con títulos descriptivos
 * Estilo y tamaño de las fonts friendly
 * Página con contraste de color
 * añadir Alt a los elementos que lo necesiten (img, input, video, area)

### Como Empleador

1. **Editar perfil**. 

2. **Solicitar servicio**. 

3. **Gestionar solicitudes**.

4. **Registro de servicios**.

5. **Confirmación de servicio finalizado**.

6. **Contactar con Profesional**.


### Como Profesional

1. **Registrar Servicio**.  
Como Profesional el botón de registrarse le llevará a dar de alta su primer servicio. Una vez dado de alta como profesional le aparecerá un apartado donde podrá dar de alta nuevos servicios.
2. **Editar estado de Servicio (activo / suspendido)**. 
En el lateral de cada servicio aparecerá un botón para activar o desactivar un servicio
4. **Eliminar Servicio**.
5. **Confirmación o rechazo de solicitud**. 
6. **Finalización de servicio**. 
7. **Registro de trabajos**. 


## Futures

Temas de color para tipos de usuarios (usuario, empleador, profesional) 
Buscador con filtros para servicios y profesionales.


