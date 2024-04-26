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
 * Como usuario queremos que la información sea clara, que la experiencia de navegación sea fácil e intuitiva y saber pare que sirve la aplicación.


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
 * Como profesional podre confirmar o rechazar una solicitud de un empleador.En caso de rechazo informar al empleador los motivos por los cuales se ha rechazado el servicio.

6. **Finalización de servicio**. 
 * El profesional una vez terminado el servicio solicita la conformidad del resultado al empleador 

7. **Registro de trabajos**. 
 * El profesional quiere consultar todos sus servicios realizados con sus empleadores y tiempos transcurridos.


## User Case

### Como Usuario:

#### Buscar servicios
  - **Actores:** Usuario
  - **Descripción:** El usuario busca servicios por categoría y accede a los detalles del servicio seleccionado.
  - **Curso normal:**
    1. El usuario selecciona una categoría de servicio.
    2. El sistema muestra una lista de servicios en la categoría seleccionada.
    3. El usuario selecciona un servicio para ver los detalles.
  - **Curso alternativo:** Ninguno

#### Registrarse como
  - **Actores:** Usuario
  - **Descripción:** El usuario se registra como Empleador o Profesional.
  - **Curso normal:**
    1. El usuario selecciona el tipo de registro (Empleador o Profesional).
    2. El sistema solicita la información necesaria según el tipo de registro seleccionado.
    3. El usuario proporciona la información requerida.
    4. El sistema registra al usuario.
  - **Curso alternativo:** Ninguno

#### Buscar Profesionales
  - **Actores:** Usuario
  - **Descripción:** El usuario busca profesionales y accede a sus fichas técnicas.
  - **Curso normal:**
    1. El usuario realiza una búsqueda de profesionales.
    2. El sistema muestra una lista de profesionales según los criterios de búsqueda.
    3. El usuario selecciona un profesional para ver su ficha técnica.
  - **Curso alternativo:** Ninguno

#### Friendly Design
  - **Actores:** Usuario
  - **Descripción:** El usuario espera que la aplicación tenga un diseño amigable, una navegación fácil e intuitiva, y una clara presentación de la información.
  - **Curso normal:** Ninguno
  - **Curso alternativo:** Ninguno

### Como Empleador:

#### Editar perfil
  - **Actores:** Empleador
  - **Descripción:** El empleador edita su perfil de usuario.
  - **Curso normal:**
    1. El empleador accede a la página de edición de perfil.
    2. El empleador edita los campos deseados (teléfono, avatar, nickName).
    3. El empleador guarda los cambios.
  - **Curso alternativo:** Ninguno

#### Solicitar servicio
  - **Actores:** Empleador, Profesional
  - **Descripción:** El empleador solicita un servicio a un profesional.
  - **Curso normal:**
    1. El empleador busca y selecciona un servicio.
    2. El empleador envía una solicitud al profesional.
    3. El profesional recibe la solicitud y la acepta o la rechaza.
  - **Curso alternativo:**
    - Si el profesional rechaza la solicitud, se notifica al empleador.

#### Gestionar solicitudes
  - **Actores:** Empleador, Profesional
  - **Descripción:** El empleador gestiona las solicitudes de servicio enviadas a los profesionales.
  - **Curso normal:**
    1. El empleador accede a la lista de solicitudes pendientes.
    2. El empleador cancela una solicitud o modifica las condiciones.
    3. La solicitud queda pendiente de aprobación por parte del profesional.
  - **Curso alternativo:** Ninguno

#### Registro de servicios
  - **Actores:** Empleador
  - **Descripción:** El empleador revisa la lista de servicios finalizados con sus respectivos profesionales.
  - **Curso normal:**
    1. El empleador accede al registro de servicios.
    2. El empleador revisa la lista de servicios finalizados.
  - **Curso alternativo:** Ninguno

#### Confirmación de servicio finalizado
  - **Actores:** Empleador, Profesional
  - **Descripción:** El empleador confirma la finalización del servicio, liberando el pago.
  - **Curso normal:**
    1. El empleador recibe la confirmación del profesional sobre la finalización del servicio.
    2. El empleador confirma la finalización del servicio, liberando el pago.
  - **Curso alternativo:** En caso de rechazar la finalización de servicio se envía el motivo de disconformidad y cambiara el estado a en curso

#### Contactar con Profesional
  - **Actores:** Empleador, Profesional
  - **Descripción:** El empleador desea tener más información sobre un servicio o durante su ejecución.
  - **Curso normal:**
    1. El empleador accede a la ficha técnica de un profesional.
    2. El empleador contacta al profesional para obtener más información.
  - **Curso alternativo:** Ninguno

### Como Profesional:

#### Registrar Servicio
  - **Actores:** Profesional
  - **Descripción:** El profesional da de alta un servicio con título, descripción y tipología.
  - **Curso normal:**
    1. El profesional accede a la página de registro de servicio.
    2. El profesional ingresa los datos del servicio (título, descripción, tipología).
    3. El profesional guarda el servicio.
  - **Curso alternativo:** Ninguno

#### Editar estado de Servicio (activo / suspendido)
  - **Actores:** Profesional
  - **Descripción:** El profesional activa o desactiva un servicio según su disponibilidad laboral.
  - **Curso normal:**
    1. El profesional accede a la lista de servicios.
    2. El profesional selecciona un servicio y lo activa o desactiva.
  - **Curso alternativo:** Ninguno

#### Editar Servicio
  - **Actores:** Profesional
  - **Descripción:** El profesional edita la información de un servicio existente.
  - **Curso normal:**
    1. El profesional accede a la página de edición de servicio.
    2. El profesional edita los datos del servicio.
    3. El profesional guarda los cambios.
  - **Curso alternativo:** Ninguno

#### Eliminar Servicio
  - **Actores:** Profesional
  - **Descripción:** El profesional elimina un servicio que ya no desea ofrecer.
  - **Curso normal:**
    1. El profesional accede a la lista de servicios.
    2. El profesional selecciona un servicio y lo elimina.
  - **Curso alternativo:** Ninguno

#### Confirmación o rechazo de solicitud
  - **Actores:** Profesional, Empleador
  - **Descripción:** El profesional confirma o rechaza una solicitud de servicio.
  - **Curso normal:**
    1. El profesional recibe una solicitud de servicio.
    2. El profesional acepta o rechaza la solicitud.
  - **Curso alternativo:**
    - Si el profesional rechaza la solicitud, se notifica al empleador.

#### Finalización de servicio
  - **Actores:** Profesional, Empleador
 - **Descripción:** El profesional solicita la conformidad del empleador sobre la finalización del servicio.
  - **Curso normal:**
    1. El profesional finaliza el servicio.
    2. El profesional solicita la conformidad del empleador.
  - **Curso alternativo:** Ninguno

#### Registro de trabajos
  - **Actores:** Profesional
  - **Descripción:** El profesional consulta todos sus servicios realizados con sus empleadores y tiempos transcurridos.
  - **Curso normal:**
    1. El profesional accede al registro de trabajos.
    2. El profesional revisa la lista de servicios realizados.
  - **Curso alternativo:** Ninguno


## Futures

Temas de color para tipos de usuarios (usuario, empleador, profesional) 
Buscador con filtros para servicios y profesionales.

### Home

### Sección de ventajas de utilizar tu plataforma:
 - **Frases posibles:** (futures)

- **Conecta con los mejores profesionales:** Encuentra y contrata a los mejores talentos en DevOps, Frontend y Backend, listos para trabajar en tu proyecto.

- **Amplía tu red profesional:** Únete a una comunidad dinámica de profesionales de la tecnología y colabora en proyectos innovadores.

- **Simplifica tu búsqueda de talento:** Encuentra fácilmente los profesionales adecuados para tu proyecto, con habilidades verificadas y experiencias probadas.

- **Flexibilidad y control:** Encuentra trabajo freelance o contrata a profesionales a tiempo completo. Tú decides cómo y cuándo trabajas.

- **Calidad garantizada:** Todos los profesionales de nuestra plataforma son cuidadosamente seleccionados y verificados, asegurando la calidad y profesionalismo en cada proyecto.

- **Ahorra tiempo y dinero:** Encuentra rápidamente los servicios que necesitas, sin la complicación de buscar en múltiples plataformas o contratar a agencias costosas.

- **Colaboración sin fronteras:** Trabaja con profesionales de todo el mundo, ampliando tus horizontes y accediendo a talentos globales.

- **Soporte dedicado:** Nuestro equipo de soporte está aquí para ayudarte en cada paso del camino, asegurándose de que tu experiencia en nuestra plataforma sea siempre excelente.

- **Transparencia total:** Toma decisiones informadas con perfiles de profesionales detallados, valoraciones y reseñas de clientes anteriores, y precios claros y transparentes.

- **Crea equipos ágiles y eficientes:** Encuentra profesionales complementarios para formar equipos ágiles y eficientes, listos para llevar tus proyectos al siguiente nivel.

### Sistema de valoración de servicios:
 - **terminar de definir con el cliente**

### Búsqueda de servicios:
- **Lista de servicios destacados:** Muestra una lista de servicios destacados en cada categoría.
- **Botón de búsqueda:** Incluye un botón de búsqueda para que los usuarios puedan buscar servicios específicos y realizar filtrados por valoración, destacados, fechas y profesional.

### Sección de presentación de servicios:
- **División por categorías:** Divide la página en secciones para cada categoría de servicio (DevOps, Frontend, Backend).
- **Se paginaran los servicios**
- **Contactar con el profesional** en cada servicio habrá la posibilidad (como empleador) de contactar con el profesional que ofrece ese servicio.

### Sección de contacto:
- **Formulario de contacto:** Incluye un formulario de contacto para que los usuarios puedan enviar consultas o comentarios.
- **Información de contacto:** Proporciona información de contacto, como dirección de correo electrónico o número de teléfono.

### Sección de testimonios:
- **Testimonios de clientes:** Muestra testimonios de clientes satisfechos que han utilizado los servicios de tu plataforma.
- **Fotos y nombres:** Incluye fotos y nombres de los clientes para dar autenticidad a los testimonios.

### Sección de preguntas frecuentes (FAQ):
- **Respuestas a preguntas comunes:** Responde a preguntas frecuentes que los usuarios puedan tener sobre cómo funciona tu plataforma, cómo registrarse, cómo buscar servicios, etc.

### Sección de blog: (Futures)
- **Artículos relacionados:** Si es relevante para tu negocio, considera incluir una sección de blog donde puedas publicar artículos relacionados con el trabajo freelance, consejos para empleadores y profesionales, noticias del sector, etc.

## Estado de solicitudes (como empleador)
- **Listado de solicitudes**:
la solicitud del servicio una vez aceptada podrá ser anulada con un coste x del dinero retenido

## Solicitudes pendiente de aprobación (como profesional)
- **Listado de solicitudes**: 
a seleccionar otros aparecerá un modal donde se podrá exponer con mas detalle el porque se rechaza la solicitud.

## Carrito
