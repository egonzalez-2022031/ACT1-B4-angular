# Proyecto Angular - NovaTech

## Descripción

Este proyecto fue desarrollado como parte de una práctica de Angular utilizando Angular CLI. El objetivo principal es familiarizarse con la creación de proyectos, organización de componentes y preparación de una estructura que posteriormente pueda comunicarse con un backend.

El proyecto representa una página web de una empresa ficticia llamada **NovaTech**, dedicada al desarrollo de soluciones tecnológicas.

## Creación del proyecto

El proyecto fue creado utilizando Angular CLI mediante el siguiente comando:

```bash
ng new nombre-del-proyecto
```

Durante la creación se configuraron las opciones iniciales indicadas para el proyecto.

Posteriormente, el proyecto fue abierto en Visual Studio Code para trabajar con los diferentes archivos y componentes.

## Estructura principal

La estructura principal del proyecto se encuentra dentro de la carpeta `src/app`.

```text
src/
└── app/
    ├── components/
    │   ├── header/
    │   ├── navbar/
    │   ├── body/
    │   ├── servicios/
    │   ├── nosotros/
    │   ├── contacto/
    │   └── footer/
    │
    ├── services/
    │   └── productos.service.ts
    │
    ├── app.component.html
    ├── app.component.css
    ├── app.component.ts
    ├── app.module.ts
    └── app-routing.module.ts
```

## Componentes creados

Para organizar la página se crearon los siguientes componentes:

### Header

El componente `HeaderComponent` contiene el encabezado principal de la página y la información de presentación de la empresa.

### Navbar

El componente `NavbarComponent` contiene el menú de navegación de la página, permitiendo organizar los diferentes apartados del sitio.

### Body

El componente `BodyComponent` contiene la información principal de bienvenida de la empresa, además de una imagen y una descripción general de NovaTech.

### Servicios

El componente `ServiciosComponent` presenta los principales servicios ofrecidos por la empresa, como desarrollo web, aplicaciones móviles y soporte técnico.

### Nosotros

El componente `NosotrosComponent` contiene información sobre la empresa, su objetivo y las actividades que realiza.

### Contacto

El componente `ContactoComponent` contiene los datos de contacto de la empresa, como correo electrónico, teléfono y ubicación.

### Footer

El componente `FooterComponent` contiene información adicional de la empresa y los derechos reservados del sitio.

## Creación de los componentes

Los componentes fueron creados utilizando Angular CLI.

Se utilizó la opción `--standalone=false` para trabajar con componentes no standalone y registrarlos dentro del `AppModule`.

Por ejemplo:

```bash
ng generate component components/header --standalone=false
```

También se crearon los siguientes componentes:

```bash
ng generate component components/navbar --standalone=false
ng generate component components/body --standalone=false
ng generate component components/servicios --standalone=false
ng generate component components/nosotros --standalone=false
ng generate component components/contacto --standalone=false
ng generate component components/footer --standalone=false
```

Los componentes generados fueron registrados en el `AppModule` y posteriormente utilizados desde la plantilla del componente principal mediante sus respectivos selectores.

## Organización de los componentes

El archivo `app.component.html` organiza los diferentes componentes de la aplicación de la siguiente manera:

```html
<app-header></app-header>

<app-navbar></app-navbar>

<app-body></app-body>

<app-servicios></app-servicios>

<app-nosotros></app-nosotros>

<app-contacto></app-contacto>

<app-footer></app-footer>
```

De esta manera, cada parte de la página se encuentra separada en un componente independiente, facilitando la organización, mantenimiento y futura ampliación del proyecto.


## Preparación para el backend

También se creó una carpeta `enviroments` dentro de `app` para preparar la futura comunicación con un backend.

La estructura es la siguiente:

```text
src/
└── app/
    └── enviroments/
        └── enviroments.ts
```

La idea es que posteriormente este servicio pueda utilizar `HttpClient` para realizar peticiones HTTP a una API.

Por ejemplo, en el futuro se podría utilizar una URL como:

```typescript
private apiUrl = 'http://localhost:3000/api';
```

De esta forma, Angular podría obtener, crear, actualizar y eliminar información almacenada en el backend.

## Ejecución del proyecto

Para ejecutar la aplicación se utiliza el siguiente comando:

```bash
ng serve
```

Después de ejecutar el comando, Angular proporciona una dirección local para visualizar la aplicación en el navegador.

El proyecto fue probado para verificar que compile correctamente y que los componentes creados se muestren dentro de la aplicación.

## Tecnologías utilizadas

- Angular
- Angular CLI
- TypeScript
- HTML
- CSS
- Visual Studio Code
- Node.js

## Conclusión

Durante esta práctica se aprendió a crear un proyecto utilizando Angular CLI, explorar su estructura principal y generar diferentes componentes mediante la terminal.

También se aprendió cómo organizar los componentes dentro de una aplicación Angular y cómo integrarlos desde el componente raíz.

Se crearon componentes para el encabezado, navegación, contenido principal, servicios, información de la empresa, contacto y pie de página.

Finalmente, se dejó preparada una estructura de servicios que permitirá conectar la aplicación con un backend en futuras etapas del proyecto.