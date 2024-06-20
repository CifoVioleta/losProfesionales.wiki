# Estructura de Proyecto

## Font End

Para maquetar estamos utilizando material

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
journey
    title Interacción entre Usuarios, Empleadores y Profesionales
    section Como Usuario
      Buscar Servicios: 3: User, Employer
      Registrarse: 5: User, Employer, Professional
      Buscar Profesionales: 3: User, Employer
      
    section Como Empleador
      Editar Perfil: 5: Employer, Professional
      Solicitar Servicio: 3: Employer
      Gestionar Solicitudes: 1: Employer
      Registro de Servicios: 5: Employer
      Confirmar Servicio Finalizado: 5: Employer
      Contactar con Profesional: 5: Employer, User
      
    section Como Profesional
      Registrar Servicio: 5: Professional
      Editar Estado de Servicio: 3: Professional
      Editar Servicio: 1: Professional
      Eliminar Servicio: 5: Professional
      Confirmar o Rechazar Solicitud: 5: Professional
      Finalización de Servicio: 5: Professional
      Registro de Trabajos: 5: Professional
```

```mermaid
├── public/
|   
├── src/
|   ├── main.jsx
|   ├── App.jsx
│   ├── assets/
│   │   ├── Style/
│   │   └── Image/ 
│   │   
│   ├── components/
│   │   ├── header/
│   │   │   ├── ResponsiveAppBar.jsx
│   │   │   ├── ServiceForm.jsx
│   │   │   └── avatar/
|   │   │   |   ├── Register.jsx  
│   │   │   |   ├── Login.jsx
│   │   │   |   ├── ErrorMessage.jsx
│   │   │   |   └── FieldValidator.jsx
│   │   │   |   
│   │   |   └── search/(Future)
│   │   │
│   │   ├── main/
│   │   │   ├── carrouselAvatar
|   |   |   |   ├── AvatarCarrousel.jsx
│   │   │   |   └── AvatarCard.jsx
│   │   │   |
│   │   │   ├── mainUser
│   │   │   │   ├── editProfile
|   │   │   │   │   └── EditProfile.jsx
│   │   │   │   ├── projects
|   │   │   │   │   └── Projects.jsx
│   │   │   │   ├── record
|   │   │   │   │   └── RecordUser.jsx
│   │   │   │   ├── request
|   │   │   │   │   ├── RequestItems.jsx
|   │   │   │   │   ├── RequestList.jsx
|   │   │   │   │   └── RequestUserView.jsx
│   │   │   │   └── services
|   │   │   │   │   ├── ServicesEmploye.jsx
|   │   │   │   │   └── ServicesProfessional.jsx
│   │   │   |
│   │   │   ├── navtabhome/
│   │   │   │   ├── AuthNavTabs.js
│   │   │   │   ├── BreadcrumbsComponent.js
│   │   │   │   ├── NavTabs.jsx
│   │   │   │   └── RouterBreadcrumbs.jsx
│   │   │   |
│   │   │   ├── slider
|   │   │   |   └── Slider.jsx 
│   │   │   |
│   │   │   ├── ButtonsSections.jsx
│   │   │   ├── EngagementSection.jsx
│   │   |   └── ControlledAccordions.jsx
│   │   │
│   │   └── footer/
│   │       └── Footer.jsx
│   │   
│   ├── config/
│   |   └── axiosConfig.js
│   ├── middleware/
│   |   ├── DialogContext.jsx
│   |   ├── UserContext.jsx
│   |   └── UserReducer.jsx
│   │
│   └── pages/
│       ├── HomePage.jsx
│       └── UserPage.jsx
│   
├── index.html  
├── .eslintrc.cjs
├── .gitignore
├── tests/
├── package-lock.json      
├── package.json
├── README.md
└── vite.config.js
```
Componentes CRUD

    Auth:
        UserRegistration: Componente para registrar nuevos usuarios.
        UserLogin: Componente para iniciar sesión de usuarios.
        PasswordReset: Componente para restablecer la contraseña de usuarios.

    Services:
        ServiceCreation: Componente para crear nuevos servicios.
        ServiceList: Componente para listar todos los servicios disponibles.
        ServiceUpdate: Componente para actualizar información de servicios.
        ServiceDelete: Componente para eliminar servicios.

    User Profile:
        ProfileUpdate: Componente para que los usuarios actualicen su información de perfil.
        ProfileDetails: Componente para mostrar los detalles del perfil de usuario.

future tree
```mermaid
├── public/
|   ├── index.html
├── src/
|   ├── index.js
|   ├── App.js
│   ├── assets/
│   │   ├── Style/
│   │   └── Image/ 
│   │   
│   ├── components/
│   │   ├── header/
│   │   │   ├── ResponsiveAppBar.jsx
│   │   │   └── avatar/
|   │   │   |   ├── Register.jsx  
│   │   │   |   ├── Login.jsx
│   │   │   |   ├── ErrorMessage.jsx
│   │   │   |   └── FieldValidator.jsx
│   │   │   |   
│   │   |   └── search/(Future)
│   │   │
│   │   ├── main/
│   │   │   ├── Slider.jsx
│   │   │   └── Testimonies.jsx
│   │   │
│   │   └── footer/
│   │   
│   ├── layouts/
│   │   ├── Header/
│   │   ├── Main/
│   │   └── Footer/
│   │
│   ├── pages/
│   │   ├── HomePage.jsx
│   │   ├── EmployerPage.jsx
│   │   └── ProfessionalPage.jsx
│   │       
│   └── middleware/
│       ├── auth/
│       │   ├── UserRegistration/
│       │   ├── UserLogin/
│       │   ├── PasswordReset/
│       │   └── AuthRegister/
│       │
│       ├── services/
│       │   ├── ServiceCreation/
│       │   ├── ServiceList/
│       │   ├── ServiceUpdate/
│       │   └── ServiceDelete/
│       │
│       └── userProfile/
│           ├── ProfileUpdate/
│           └── ProfileDetails/
│        
├── tests/
├── README.md
├── package.json
└── ...