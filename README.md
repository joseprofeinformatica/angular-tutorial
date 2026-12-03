# Angular

## Índice de contenidos

- [1. Introducción a Angular](#1-introducción-a-angular)
- [2. Creación de un proyecto Angular](#2-creación-de-un-proyecto-angular)
  - [RETO 2.1: Creación del proyecto Planify](#reto-21-creación-del-proyecto-planify)
- [3. Estructura de un proyecto Angular](#3-estructura-de-un-proyecto-angular)
- [4. Instalación de Bootstrap en Angular](#4-instalación-de-bootstrap-en-angular)
  - [RETO 4.1: Instalación de Bootstrap](#reto-41-instalación-de-bootstrap)
- [5. Componentes](#5-componentes)
  - [5.1. Creación e importación de componentes](#51-creación-e-importación-de-componentes)
  - [RETO 5.1: Creación de los componentes de Planify](#reto-51-creación-de-los-componentes-de-planify)
  - [RETO 5.2: Configurando el Navbar y Footer de Planify](#reto-52-configurando-el-navbar-y-footer-de-planify)
  - [5.2. Ciclo de vida de un componente](#52-ciclo-de-vida-de-un-componente)
  - [RETO 5.3: Ciclo de vida del HomeComponent de Planify](#reto-53-ciclo-de-vida-del-homecomponent-de-planify)
- [6. Sintaxis de la plantilla (Template Syntax)](#6-sintaxis-de-la-plantillatemplate-syntax)
  - [6.1. Interpolación](#61-interpolación)
  - [6.2. Tipos de enlace de datos](#62-tipos-de-enlace-de-datos)
  - [6.3. Directivas](#63-directivas)
  - [RETO 6.1: Funcionalidad componente TaskList](#reto-61-funcionalidad-componente-tasklist)
  - [RETO 6.2: Información si no existen tareas](#reto-62-información-si-no-existen-tareas)
- [7. Pipes](#7-pipes)
  - [7.1. Pipes integrados en Angular](#71-pipes-integrados-en-angular)
  - [7.2. Pipe async](#72-pipes-con-el-pipe-async)
  - [7.3. Pipes personalizados](#73-pipes-personalizados)
  - [RETO 7.1: Pipes en la tabla de tareas de Planify](#reto-71-pipes-en-la-tabla-de-tareas-de-planify)
- [8. Event Binding](#8-event-binding)
  - [RETO 8.1: Buscador de tareas en Planify](#reto-81-buscador-de-tareas-en-planify)
  - [RETO 8.2: Funcionalidad iconos tasklist](#reto-82-funcionalidad-iconos-tasklist)
- [9. Two-Way Data Binding](#9-two-way-data-binding)
  - [RETO 9.1: Contador de caracteres en la descripción de una tarea](#reto-91-contador-de-caracteres-en-la-descripción-de-una-tarea)
- [10. Property Binding](#10-property-binding)
  - [RETO 10.1: Estilo visual dinámico de tareas en Planify](#reto-101-estilo-visual-dinámico-de-tareas-en-planify)
- [11. Comunicación entre componentes](#11-comunicación-entre-componentes)
  - [11.1. Padre a hijo (@Input)](#111-comunicación-entre-componentes-padre-a-hijo)
  - [11.2. Hijo a padre (@Output)](#112-comunicación-entre-componentes-hijo-a-padre)
  - [11.3. Sintaxis moderna: input() y output()](#113-sintaxis-moderna-input-y-output-angular-171)
  - [11.4. Two-way binding con model()](#114-two-way-binding-con-model-angular-171)
  - [RETO 11.1: Comunicación entre componentes en Planify](#reto-111-comunicación-entre-componentes-en-planify)
  - [RETO 11.2: Modal de confirmación al borrar una tarea](#reto-112-modal-de-confirmación-al-borrar-una-tarea)
- [12. Routing](#12-routing)
  - [12.1. Rutas simples](#121-configuración-de-rutas-simples)
  - [RETO 12.1: Configuración rutas simples de Planify](#reto-121-configuración-rutas-simples-de-planify)
  - [12.2. Rutas con parámetros](#122-configuración-de-rutas-con-parámetros)
  - [RETO 12.2: Configuración rutas con parámetros de Planify](#reto-122-configuración-rutas-con-parámetros-de-planify)
  - [12.3. Rutas anidadas](#123-rutas-anidadas)
  - [RETO 12.3: Configuración rutas anidadas en Planify](#reto-123-configuración-rutas-anidadas-en-planify)
  - [12.4. Redirección desde el controlador](#124-redirección-desde-el-controlador)
  - [RETO 12.4: Redirección desde el controlador en Planify](#reto-124-redirección-desde-el-controlador-en-planify)
- [13. Servicios](#13-servicios)
  - [13.1. Creación de un servicio](#131-creación-de-un-servicio)
  - [13.2. @Injectable e inyección de dependencias](#132-el-decorador-injectable-e-inyección-de-dependencias)
  - [13.3. Usar un servicio desde un componente](#133-usar-un-servicio-desde-un-componente)
  - [13.4. La función inject()](#134-la-función-inject-patrón-moderno-de-inyección-de-dependencias)
  - [RETO 13.1: Implementación del servicio TaskService](#reto-131-implementación-del-servicio-taskservice)
- [14. Signals](#14-signals)
  - [14.1. ¿Qué es un Signal?](#141-qué-es-un-signal)
  - [14.2. Crear y modificar Signals](#142-crear-y-modificar-signals)
  - [14.3. computed(): valores calculados](#143-computed-valores-calculados)
  - [14.4. effect(): reaccionar a cambios](#144-effect-reaccionar-a-cambios)
  - [14.5. Signals en servicios](#145-signals-en-servicios)
  - [14.6. Optimización: ChangeDetectionStrategy.OnPush](#146-optimización-changedetectionstrategyonpush)
  - [14.7. Caso práctico: Servicio de notificaciones (Toast)](#147-caso-práctico-servicio-de-notificaciones-toast)
  - [RETO 14.1: Contador de tareas con Signals](#reto-141-contador-de-tareas-con-signals)
  - [RETO 14.2: Filtros y ordenación de tareas con Signals](#reto-142-filtros-y-ordenación-de-tareas-con-signals)
  - [RETO 14.3: Dashboard de estadísticas de Planify](#reto-143-dashboard-de-estadísticas-de-planify)
  - [RETO 14.4: Integrar notificaciones Toast en Planify](#reto-144-integrar-notificaciones-toast-en-planify)
- [15. Formularios basados en plantillas](#15-formularios-basados-en-plantillas)
  - [RETO 15.1: Formulario de inicio de sesión](#reto-151-formulario-de-inicio-de-sesión)
- [16. Formularios reactivos](#16-formularios-reactivos)
  - [16.1. Configuración de la clase del componente](#161-configuración-de-la-clase-del-componente)
  - [16.2. Configuración de la plantilla](#162-configuración-de-la-plantilla-del-componente)
  - [16.3. Validaciones personalizadas](#163-validaciones-personalizadas)
  - [16.4. Visualización de validaciones con Bootstrap](#164-visualización-de-validaciones-con-bootstrap-en-la-plantilla)
  - [16.5. Implementación del método onSubmit](#165-implementación-del-método-onsubmit)
  - [16.6. Carga de datos en un formulario reactivo](#166-carga-de-datos-en-un-formulario-reactivo)
  - [RETO 16.1: Creación y edición de tareas](#reto-161-creación-y-edición-de-tareas)
- [17. Firebase](#17-firebase)
  - [17.1. Integración de Firebase](#171-integración-de-firebase-en-un-proyecto-angular)
  - [17.1.1. Configuración de archivos de entorno](#1711-configuración-de-los-archivos-de-entorno)
  - [17.1.2. Servicio de autenticación (AuthService)](#1712-servicio-de-autenticación-authservice)
  - [17.1.3. Servicio de usuarios (PersonService)](#1713-servicio-de-usuarios-personservice)
  - [17.2. Uso de Firebase Realtime Database](#172-uso-de-firebase-realtime-database)
  - [17.3. Estado de carga (Loading)](#173-estado-de-carga-loading)
  - [17.4. Integración de Signals con Observables: toSignal()](#174-integración-de-signals-con-observables-de-firebase-tosignal)
  - [17.5. Limpiar suscripciones con takeUntilDestroyed()](#175-limpiar-suscripciones-con-takeuntildestroyed)
  - [RETO 17.1: Integración de Firebase en Planify](#reto-171-integración-de-firebase-en-planify)
  - [RETO 17.2: CRUD de tareas con Firebase Realtime Database](#reto-172-crud-de-tareas-con-firebase-realtime-database)
  - [RETO 17.3: Integración Firebase Authentication + Realtime Database](#reto-173-integración-firebase-authentication--realtime-database)
- [18. Gestión de roles de un usuario](#18-gestión-de-roles-de-un-usuario)
  - [18.1. Modificación de la clase Person](#181-modificación-de-la-clase-person)
  - [18.2. Obtención del usuario autenticado](#182-obtención-del-usuario-autenticado)
  - [18.3. Implementación de un guard personalizado](#183-implementación-de-un-guard-personalizado)
  - [18.4. Uso del guard roleGuard en app.routes.ts](#184-uso-del-guard-roleguard-en-el-approutests)
  - [18.5. Mostrar opciones del menú según el rol](#185-mostrar-opciones-del-menú-según-el-rol-del-usuario-autenticado)
- [19. Depuración y herramientas de desarrollo](#19-depuración-y-herramientas-de-desarrollo)
  - [19.1. Herramientas del navegador (DevTools)](#191-herramientas-del-navegador-devtools)
  - [19.2. Angular DevTools](#192-angular-devtools)
  - [19.3. Puntos de interrupción (Breakpoints)](#193-puntos-de-interrupción-breakpoints)
  - [19.4. Errores frecuentes y soluciones](#194-errores-frecuentes-en-angular-y-cómo-resolverlos)
  - [19.5. Estrategia de depuración paso a paso](#195-estrategia-de-depuración-paso-a-paso)

---

## Resumen de retos

| Reto | Título | Dificultad | Conceptos clave |
|------|--------|-----------|-----------------|
| [2.1](#reto-21-creación-del-proyecto-planify) | Creación del proyecto Planify | Básica | Angular CLI, GitHub |
| [4.1](#reto-41-instalación-de-bootstrap) | Instalación de Bootstrap | Básica | angular.json, npm |
| [5.1](#reto-51-creación-de-los-componentes-de-planify) | Creación de los componentes de Planify | Básica | `ng generate component` |
| [5.2](#reto-52-configurando-el-navbar-y-footer-de-planify) | Configurando el Navbar y Footer | Básica | Componentes, Bootstrap Navbar |
| [5.3](#reto-53-ciclo-de-vida-del-homecomponent-de-planify) | Ciclo de vida del HomeComponent | Básica | `ngOnInit`, `ngOnDestroy` |
| [6.1](#reto-61-funcionalidad-componente-tasklist) | Funcionalidad componente TaskList | Media | `@for`, `@if`, interfaz `Task` |
| [6.2](#reto-62-información-si-no-existen-tareas) | Información si no existen tareas | Básica | `@if / @else`, `ng-template` |
| [7.1](#reto-71-pipes-en-la-tabla-de-tareas-de-planify) | Pipes en la tabla de tareas | Media | `date`, `titlecase`, pipe personalizado |
| [8.1](#reto-81-buscador-de-tareas-en-planify) | Buscador de tareas en Planify | Media | Event binding `(input)`, `filter` |
| [8.2](#reto-82-funcionalidad-iconos-tasklist) | Funcionalidad iconos tasklist | Media | Event binding `(click)`, arrays |
| [9.1](#reto-91-contador-de-caracteres-en-la-descripción-de-una-tarea) | Contador de caracteres en descripción | Básica | `[(ngModel)]`, interpolación |
| [10.1](#reto-101-estilo-visual-dinámico-de-tareas-en-planify) | Estilo visual dinámico de tareas | Básica | `[class]`, `[style]`, `[disabled]` |
| [11.1](#reto-111-comunicación-entre-componentes-en-planify) | Comunicación entre componentes | Alta | `@Input()`, `@Output()`, `EventEmitter` |
| [11.2](#reto-112-modal-de-confirmación-al-borrar-una-tarea) | Modal de confirmación al borrar | Alta | `@Input()`, `@Output()`, Bootstrap Modal |
| [12.1](#reto-121-configuración-rutas-simples-de-planify) | Configuración rutas simples | Media | `app.routes.ts`, `routerLink` |
| [12.2](#reto-122-configuración-rutas-con-parámetros-de-planify) | Rutas con parámetros | Media | `ActivatedRoute`, `paramMap` |
| [12.3](#reto-123-configuración-rutas-anidadas-en-planify) | Rutas anidadas en Planify | Media | `children`, `<router-outlet>` |
| [12.4](#reto-124-redirección-desde-el-controlador-en-planify) | Redirección desde el controlador | Media | Servicio `Router`, `navigate()` |
| [13.1](#reto-131-implementación-del-servicio-taskservice) | Implementación del servicio TaskService | Alta | `@Injectable`, singleton, DI |
| [14.1](#reto-141-contador-de-tareas-con-signals) | Contador de tareas con Signals | Media | `signal()`, `computed()` |
| [14.2](#reto-142-filtros-y-ordenación-de-tareas-con-signals) | Filtros y ordenación de tareas | Alta | `signal()`, `computed()`, `filter`, `sort` |
| [14.3](#reto-143-dashboard-de-estadísticas-de-planify) | Dashboard de estadísticas | Alta | `computed()`, Bootstrap cards |
| [14.4](#reto-144-integrar-notificaciones-toast-en-planify) | Integrar notificaciones Toast | Alta | `signal()`, `effect()`, servicio compartido |
| [15.1](#reto-151-formulario-de-inicio-de-sesión) | Formulario de inicio de sesión | Media | `FormsModule`, `[(ngModel)]`, `ngSubmit` |
| [16.1](#reto-161-creación-y-edición-de-tareas) | Creación y edición de tareas | Alta | `FormGroup`, `Validators`, `patchValue()` |
| [17.1](#reto-171-integración-de-firebase-en-planify) | Integración de Firebase en Planify | Media | Firebase Console, `AngularFire` |
| [17.2](#reto-172-crud-de-tareas-con-firebase-realtime-database) | CRUD con Firebase Realtime Database | Alta | `DatabaseService`, `Observable`, `toSignal()` |
| [17.3](#reto-173-integración-firebase-authentication--realtime-database) | Firebase Authentication + Database | Alta | `AuthService`, `PersonService`, login real |

---

# 1. Introducción a Angular:

Angular es un framework que permite desarrollar aplicaciones web donde el cliente asuma la mayor parte de la lógica y descargue al servidor, con la finalidad de que las aplicaciones ejecutadas a través de Internet sean más rápidas.

Está mantenido por Google lo que favorece su desarrollo, mantenimiento y tiene una fuerte comunidad.

Angular permite crear aplicaciones web de una sola página (**SPA, Single Page Application**), realizando la carga de datos de forma asíncrona.

Las aplicaciones en Angular se encuentran modularizadas en **Componentes** con el objetivo de independizar las diferentes funcionalidades de la aplicación. Cada uno de los **Componentes** se encuentran conformados por una **Plantilla**, una hoja de estilos y un **Controlador** que representa a dicho componentes y desde dónde se manejará su comportamiento.

Tomando como ejemplo una app tipo to-do list: La carcasa que engloba toda la app, la barra de navegación, un listado de tareas, cada una de las tareas, o un editor de tareas… son todo vistas controladas por componentes.

![Component Structure](https://raw.githubusercontent.com/josearodriguezdaw/angular-tutorial/refs/heads/main/readme-images/component-structure.png)

Durante este curso vamos a desarrollar una aplicación web llamada Planify dónde pondremos en práctica todos lo aprendido.

## Planify

Planify es una aplicación web desarrollada con Angular cuyo objetivo es facilitar la gestión personal de tareas de manera intuitiva, organizada y visualmente atractiva.

Planify permitirá al usuario crear, visualizar, editar y eliminar tareas, asignándoles distintos niveles de prioridad y estado de progreso. Además, se implementarán funcionalidades adicionales que fomenten la productividad y la planificación diaria, como resúmenes de tareas, filtrado por estado o prioridad, y una interfaz adaptada a diferentes dispositivos (diseño responsive gracias a Bootstrap).


# 2. Creación de un proyecto Angular.

Para poder crear un proyecto en Angular previamente necesitamos tener instalado node y typescript. Además, es necesario instalar Angular CLI, herramienta que nos permitirá crear la estructura de un proyecto Angular.

```jsx
npm install -g  @angular/cli@19.2.19
```

Una vez instalado Angular CLI podremos crear un nuevo proyecto mediante el siguiente comando:

```jsx
ng new <nombre_proyecto>
```

Tras lanzar el comando nos pedirá que indiquemos el lenguaje que usaremos para los estilos CSS y si deseamos usar routing en nuestra aplicación.

Una vez creado nuestro proyecto podemos lanzarlo con el siguiente comando:

```jsx
ng serve
```

Desde este momento todos los cambios que realicemos en nuestra aplicación se desplegarán de manera automática en el servidor.

---

## RETO 2.1: Creación del proyecto Planify

**Dificultad:** Básica

### Objetivo
Crear la estructura base del proyecto Planify configurando correctamente el entorno de desarrollo y conectando el proyecto a un repositorio de control de versiones como es GitHub.

### Conocimientos previos necesarios
- Instalación de Angular CLI (sección 1)
- Creación de un proyecto Angular (sección 2)

### Pasos sugeridos
1. Ejecuta `ng new planify` y selecciona el preprocesador CSS de tu preferencia.
2. Desactiva el SSR (Server-Side Rendering) cuando el CLI te lo pregunte.
3. Verifica que la aplicación arranca correctamente con `ng serve`.
4. Crea un repositorio en GitHub y sube el proyecto realizando el primer commit.
5. Comprueba que el `.gitignore` excluye `node_modules` y los archivos de entorno.

### Resultado esperado
La aplicación arranca en `http://localhost:4200` y el proyecto está subido a GitHub con al menos un commit inicial.

### Ampliación (opcional)
Configura Render para desplegar automáticamente la aplicación en cada push a `main`.

# 3. Estructura de un proyecto Angular

***public/*** :  carpeta que almacena los archivos estáticos como imágenes, fuentes, etc.

***src/** :* carpeta donde se encuentra el código fuente de la aplicación.

***app/***: contiene los componentes, servicios, modelos y otras funcionalidades de la aplicación.

***components/*** : carpeta que contiene los diferentes componentes de la aplicación, mediante la definición de constantes, variables de configuración o parámetros que se usarán en diferentes partes.

***services/*** : carpeta que contiene los servicios que gestionan la lógica de negocio y la comunicación con las APIs.

***models/*** : contiene las interfaces y las clases que definen el modelo de datos.

***pipes/*** : carpeta que almacena los pipes personalizados.

**app.config.ts :** archivo donde se centraliza la configuración de la aplicación.

**app.routes.ts :** archivo que contiene las configuraciones de las rutas. Básicamente una routa o route se usa para mapear un componente a una URL específica.

**index.html** : archivo HTML principal donde se carga la aplicación.

**main.ts** : el punto de entrada de la aplicación, dónde se inicializa el componente principal.

**styles.css** : archivo que contiene los estilos globales de la aplicación.

**angular.json :** archivo de configuración de Angular CLI dónde se definen las opciones del proyecto, cómo, por ejemplo, rutas, estilos, scripts, etc.

**package.json :** contiene las dependencias del proyecto, scripts para ejecutar tareas y metadatos del proyecto.

**tsconfig.json :** archivo de configuración de TypeScript dónde se especifican las opciones para el compilador.

**node_modules/** :  carpeta que contiene las dependencias npm que han sido instaladas.

Dentro de la carpeta src/app se encuentra el componente principal de la aplicación. Cada componente está formado por los siguientes archivos:

- **app.component.ts** → clase dónde se implementará los diferentes métodos y atributos para dotar de funcionalidad a un componente.
    
    Todo componente tiene una clase Controlador decorada con @Component donde se definen propiedades y métodos que están disponibles en su template.
    
    ```ts
    @Component({
    selector: 'app-root',
    imports: [RouterOutlet],
    templateUrl: './app.component.html',
    styleUrl: './app.component.css'
    })
    ```
    
    ¿Qué opciones de configuración estoy pasando en los metadatos?
    
    - selector: etiqueta que será usada para importar el componente en un documento HTML. En este ejemplo, cuando se use la etiqueta <app-root> <app-root/> se reemplazará por todo el contenido del componente indicado.
    - imports: se emplea para especificar otros módulos que necesita el componente. Esto es útil cuando el componente necesita funcionalidades de otros módulos.
    - templateURL: la ruta dónde se encuentra el template que quieres vincular al componente.
    - styleURL: ruta donde se encuentra el archivo que contiene los estilos del componente.
- **app.component.html** → plantilla HTML asociada al componente.
- **app.component.css** → archivo de estilos asociado al componente.
- **app.component.spec.ts** → archivo donde se implementarán las pruebas funcionales del componente.

![Proyect Structure](https://raw.githubusercontent.com/josearodriguezdaw/angular-tutorial/refs/heads/main/readme-images/structure.png)

# 4. Instalación de Bootstrap en Angular

Bootstrap es un popular **framework** que facilita el desarrollo de aplicaciones web con diseños modernos, adaptativos y consistentes. Proporciona una serie de **estilos predefinidos**, **componentes** y **utilidades** para la creación rápida de interfaces atractivas y responsive, es decir, que se adaptan automáticamente a diferentes tamaños de pantalla (escritorios, tablets, móviles, etc.).

## 4.1. ¿Cómo funciona Bootstrap?

Boostrap se basa en un sistema de rejilla o grid. El sistema de **rejilla** (grid) de Bootstrap permite organizar y alinear contenido en una página dividiéndola en hasta **12 columnas** por fila. Este sistema es adaptable y responsive, lo que significa que las columnas se ajustan automáticamente según el tamaño de la pantalla del dispositivo.

La configuración de cada una de las filas y las columnas de la aplicación la realizaremos estableciendo clases a cada uno de los componentes. 

## 4.2. Principios de Bootstrap.

1. Contenedores : 
    - Los contenedores .container o .container-fluid es el elemento principal dónde vamos a introducir las filas y las columnas.
    - `.container` tiene un ancho fijo que se adapta a diferentes tamaños de pantalla, mientras que `.container-fluid` se extiende a todo el ancho de la pantalla.

2. Filas: 

- Dentro de un contenedor, se usa la clase `.row` para crear una fila. Las filas dividen el contenido horizontalmente y organizan las columnas dentro de ellas.
1. Columnas
    - Dentro de cada fila, se agregan columnas usando clases como `.col`, `.col-md-6`, `.col-lg-4`, etc.
    - La rejilla de Bootstrap se basa en un sistema de 12 columnas, así que se pueden combinar diferentes tamaños para lograr distribuciones variadas (por ejemplo, `.col-6` ocupa 6 de las 12 columnas, es decir, la mitad del ancho).
    - Bootstrap incluye clases específicas para diferentes tamaños de pantalla: `.col-sm-` para móviles, `.col-md-` para tabletas, `.col-lg-` para pantallas grandes y `.col-xl-` para pantallas extra grandes.
    - Estas clases permiten que las columnas cambien de tamaño o se reorganicen según el dispositivo, haciendo que el diseño sea responsive.

## 4.3. Instalación de Bootstrap en un proyecto Angular:

Existen varias formas de instalar Bootstrap en un proyecto Angular. La forma en la que nosotros lo realizaremos será instalando la dependencia de node en nuestro proyecto e importando los archivos de Boostrap en el archivo de configuración de `angular.json`.

Para instalar el módulo de Boostrap desde node tenemos que lanzar el siguiente comando desde la terminal de nuestro proyecto:

```ts
npm install bootstrap@5.3.3
npm install bootstrap-icons
```

Tener en cuenta que mediante `@5.3.3` estamos definiendo la versión que deseamos instalar. También podemos lanzar este mismo comando sin usar `@5.3.3` y se instalará la última versión.

Podemos observar cómo se ha añadido dicha dependencia al archivo `package.json` de nuestro proyecto:

```json
    "bootstrap": "^5.3.3",
```

Una vez instalado el módulo de node, tenemos que indicarle a Angular dónde se encuentra el archivo que contiene los estilos del framework y el archivo de funcionalidades .js. Para ello, modificaremos el archivo `angular.json` y añadiremos las siguientes líneas dentro de `build`.

```json
"styles": [
  "src/styles.css",
  "node_modules/bootstrap/dist/css/bootstrap.min.css",
  "node_modules/bootstrap-icons/font/bootstrap-icons.min.css"
],
"scripts": [
  "node_modules/bootstrap/dist/js/bootstrap.bundle.min.js"
]
```
Para poder probar que Bootstrap funciona correctamente podemos hacer uso de uno de sus iconos en la plantilla de nuestro componente principal. Si aparece el icono del avión tendremos instalado y configurado correctamente Bootstrap.
`<i class="bi bi-airplane-engines"></i>`

Ya tendríamos Boostrap listo para ser usado en nuestro proyecto Angular.

## 4.4. Ejemplo básico:

```html
<div class="container">
<div class="row">
<div class="col-md-4">Columna 1</div>
<div class="col-md-4">Columna 2</div>
<div class="col-md-4">Columna 3</div>
</div>
</div>
```

En este ejemplo las columnas se dividen en partes iguales de 4 columnas cada una (3x4=12 columnas)

En dispositivos medianos y más grandes estas columnas se mostrarán en una sola fila. En dispositivos más pequeños se ajustarán automáticamente en filas de una sola columna.

---

## RETO 4.1: Instalación de Bootstrap

**Dificultad:** Básica

### Objetivo
Instalar Bootstrap y Bootstrap Icons en el proyecto Planify y verificar que ambas librerías funcionan correctamente antes de comenzar a maquetar los componentes.

### Conocimientos previos necesarios
- Estructura de un proyecto Angular (sección 3)
- Instalación de Bootstrap (sección 4)

### Pasos sugeridos
1. Instala Bootstrap con `npm install bootstrap bootstrap-icons`.
2. Añade las rutas de los estilos en el array `styles` del archivo `angular.json`:
   - `node_modules/bootstrap/dist/css/bootstrap.min.css`
   - `node_modules/bootstrap-icons/font/bootstrap-icons.css`
3. Añade el script de Bootstrap en el array `scripts` de `angular.json`:
   - `node_modules/bootstrap/dist/js/bootstrap.bundle.min.js`
4. Borra el contenido de `app.component.html` y añade un botón de Bootstrap para comprobar los estilos.
5. Comprueba que Bootstrap Icons funciona añadiendo `<i class="bi bi-check-circle"></i>`.

### Resultado esperado
La aplicación muestra un botón con los estilos de Bootstrap aplicados y un icono de Bootstrap Icons correctamente renderizado.

### Ampliación (opcional)
Explora la documentación de Bootstrap y añade una `card` y un `badge` para familiarizarte con los componentes que usarás a lo largo de Planify.



# 5. Componentes.

> [!NOTE]
> En Angular 19 los componentes son **standalone** por defecto. No es necesario declarar `standalone: true` explícitamente en el decorador `@Component`. Si ves esta propiedad en código de versiones anteriores de Angular, puedes ignorarla.

En Angular un componente es una de las piezas fundamentales de la aplicación. Los componentes son bloques de funcionalidades independientes y reutilizables que controlan una parte de la interfaz gráfica de usuario. Como hemos mencionado anteriormente, cada componente tiene su controlador, su plantilla HTML, su hoja de estilos y su archivo de pruebas.

Toda aplicación en Angular cuenta con un componente principal AppComponent, desde donde arranca la aplicación. Sin embargo, se pueden añadir nuevos componentes.

## 5.1. Creación e importación de componentes.

La forma más sencilla que tenemos de crear un componente es usando la consola de Angular, mediante el siguiente comando:

```bash
# Sintaxis para genera un nuevo componente
ng generate component <ubicación>/<nombre_componente>

# Ejemplo de cómo crear un componente navbar dentro de un contenedor llamado components
ng generate component components/navbar
```

Para mantener una organización adecuada de nuestro proyecto, todos los componentes se crearán dentro del contenedor *components*.

Como vimos anteriormente, los componentes tienen un selector que nos permitirá utilizarlo dentro de otro componente, por ejemplo, dentro del componente principal *app.component*. El selector establece es el nombre de la etiqueta HTML que se deberá usar para poder importarlo en otro componente. Cuando se renderice el componente se reemplazará la etiqueta del selector por todo el contenido del componente al que hace referencia. 

Por ejemplo, si accedemos a la clase del componente *navbar* que hemos creado en el ejemplo anterior, podemos  observar que el selector de dicho componente es *app-navbar*.

```ts
//navbar.component.ts

import { Component } from '@angular/core';
@Component({
  selector: 'app-navbar',
  imports: [],
  templateUrl: './navbar.component.html',
  styleUrl: './navbar.component.css'
})
export class NavbarComponent {
}
```

Para poder visualizar el componente *navbar*, primeramente, será necesario importarlo en la clase del componente principal *app.component y posteriormente utilizaremos la etiqueta *<app-navbar></app-navbar>* dentro del HTML de la plantilla del mismo componente, para que sea remplazada por el contenido del navbar.

```ts
//app.component.ts

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [RouterOutlet,NavbarComponent],
  templateUrl: './app.component.html',
  styleUrl: './app.component.css',
  
})
```

```html
<!-- app.component.html -->
<app-navbar></app-navbar>
```

---

## RETO 5.1: Creación de los componentes de Planify

**Dificultad:** Básica

### Objetivo
Crear la estructura completa de componentes que conformará la aplicación Planify, organizándolos en carpetas según su dominio funcional.

### Conocimientos previos necesarios
- Creación e importación de componentes (sección 5.1)
- Angular CLI: `ng generate component`

### Pasos sugeridos
1. Genera los componentes de navegación y estructura base:
   ```bash
   ng generate component components/navbar
   ng generate component components/home
   ng generate component components/footer
   ```
2. Genera los componentes de autenticación:
   ```bash
   ng generate component components/auth/signin
   ng generate component components/auth/login
   ```
3. Genera los componentes de gestión de tareas:
   ```bash
   ng generate component components/task/tasklist
   ng generate component components/task/taskform
   ng generate component components/task/taskresume
   ```
4. Genera los componentes del dashboard:
   ```bash
   ng generate component components/dashboard
   ng generate component components/dashboard/profile
   ng generate component components/dashboard/stats
   ```
5. Verifica que la estructura de carpetas resultante en `src/app/components/` coincide con la imagen siguiente.

### Resultado esperado
La estructura de carpetas generada debe ser la siguiente:

![EstructuraComponentes](https://raw.githubusercontent.com/joseprofeinformatica/angular-tutorial/refs/heads/main/readme-images/reto-estructura-componentes.png)

### Ampliación (opcional)
Añade una ruta temporal para cada componente en `app.routes.ts` y verifica que Angular puede cargar cada uno navegando manualmente a su ruta.


---

## RETO 5.2: Configurando el Navbar y Footer de Planify

**Dificultad:** Básica

### Objetivo
Maquetar la barra de navegación y el pie de página de Planify usando componentes de Bootstrap e integrarlos en el componente raíz de la aplicación.

### Conocimientos previos necesarios
- Creación e importación de componentes (sección 5.1)
- Documentación de Bootstrap: Navbar y Footer

### Pasos sugeridos
1. En la plantilla de `NavbarComponent`, añade una barra de navegación de Bootstrap con el nombre de la aplicación ("Planify") y las siguientes opciones de menú: Home, Tasks, Dashboard (desplegable que debe contener las opciones: Profile y Stats), Signin, Login, Logout.
2. En la plantilla de `FooterComponent`, añade un pie de página de Bootstrap con el texto de copyright.
3. Importa ambos componentes y el `TaskListComponent`  en `AppComponent` y añádelos a la plantilla de `app.component.html`, dejando el `TaskListComponent` entre medias.
4. Verifica que la estructura de componentes en `app.component.html` es la siguiente:

![OrganizacionComponentes](https://raw.githubusercontent.com/joseprofeinformatica/angular-tutorial/refs/heads/main/readme-images/reto-organizacion-componentes.png)

### Resultado esperado
La aplicación muestra la barra de navegación en la parte superior, el footer en la inferior y el componente Home en el centro, con el siguiente aspecto:

![NavbarFooter](https://raw.githubusercontent.com/joseprofeinformatica/angular-tutorial/refs/heads/main/readme-images/reto-navbar-footer.png)

### Ampliación (opcional)
Haz que el navbar sea responsivo activando el botón de menú hamburguesa de Bootstrap para pantallas pequeñas.

## 5.2. Ciclo de vida de un componente.

Como hemos visto en los apartados anteriores los componentes son una parte de la aplicación que estamos construyendo. Por ejemplo, en Planify, vamos a desarrollar diferentes componentes: 
- TaskListComponent: componente que se encargará de mostrar el listado de tareas.
- TaskFormComponent: componente que se encargará de mostrar el formulario para añadir nuevas tareas.
- NavbarComponent: contiene toda la lógica de la barra de navegación
...

Cada uno de estos componentes nace, cambia y muere durante la ejecución de nuestra aplicación.

### ¿Qué es el ciclo de vida de un componente?

El ciclo de vida de un componente es el conjunto de etapas que atraviesa un componentes desde que se crea hasta que se destruye. Angular nos permite intervenir en cada una de estas etapas mediante métodos especiales denominados **hooks del ciclo de vida**, los cuales Angular activa automáticamente en momentos claves.

### Etapas principales de un componente.

| Etapa | Método | Cuándo se ejecuta | Qué hace |
|-----------|-----------|----------------------|--------------|
| **Creación** | `constructor()` | Cuando Angular crea la instancia del componente | Se inicializan variables e inyectan dependencias. No se debe acceder aún al DOM ni a datos de entrada (`@Input`). |
| **Inicialización** | `ngOnInit()` | Una vez creada la vista y cargados los datos de entrada. Se ejecuta una sola vez. | Se inicializan datos, se hacen peticiones HTTP y se preparan suscripciones. |
| **Cambios en datos de entrada** | `ngOnChanges(changes: SimpleChanges)` | Cada vez que cambia un valor de entrada (`@Input`) | Permite reaccionar ante cambios en propiedades que el componente recibe de su padre. |
| **Detección de cambios** | `ngDoCheck()` | Cada vez que Angular ejecuta el detector de cambios. | Permite detectar cambios más profundos. |
| **Renderizado de la vista** | `ngAfterViewInit()` | Cuando la vista y los elementos hijos (`@ViewChild`) ya se han renderizado | Ideal para acceder al DOM o manipular elementos ya cargados en pantalla. |
| **Destrucción** | `ngOnDestroy()` | Justo antes de que Angular elimine el componente de la vista. Angular destruye un componente cuando ya no se muestra en la página. | Se liberan recursos como suscripciones a observables. |

![CicloComponente](https://raw.githubusercontent.com/joseprofeinformatica/angular-tutorial/refs/heads/main/readme-images/ciclo-componente.png)


### Implementación

Para poder implementar los hooks es necesario que la clase del componente implemente a la interfaz de dicho hook y realizar la implementación del método correspondiente. Es muy importante destacar que el constructor no forma parte de los hooks del ciclo de vida de un componente. Un uso muy adecuado de los constructores es inyectar servicios.

  En el siguiente fragmento de código se muestra un ejemplo:

```ts
export class TaskListComponent implements OnInit, OnDestroy {
  tasks: Task[] = [];
  subscription: any;

  constructor(private taskService: TaskService) {
    console.log('Constructor: componente creado');
  }

  ngOnInit() {
    console.log('ngOnInit: cargando tareas...');
    this.subscription = this.taskService.getTasks().subscribe(data => {
      this.tasks = data;
    });
  }

  ngOnDestroy() {
    console.log('ngOnDestroy: limpiando recursos');
    this.subscription.unsubscribe();
  }
}

```

---

## RETO 5.3: Ciclo de vida del HomeComponent de Planify

**Dificultad:** Básica

### Objetivo
Practicar los hooks del ciclo de vida implementándolos en el `HomeComponent` de Planify para inicializar y limpiar datos de tareas de forma correcta.

### Conocimientos previos necesarios
- Componentes en Angular (sección 5.1)
- Ciclo de vida de un componente (sección 5.2)

### Pasos sugeridos
1. Declara en `HomeComponent` un array `tareas` con al menos tres tareas de ejemplo (objetos con `id`, `title`, `status` y `priority`).
2. Implementa `ngOnInit`: asigna el array de tareas a la propiedad `tareas` y muestra en consola el mensaje `"HomeComponent iniciado: X tareas cargadas"`.
3. Implementa `ngOnChanges`: muestra en consola `"HomeComponent: cambio detectado en las propiedades de entrada"` (aunque no tenga inputs todavía, el hook debe estar presente).
4. Implementa `ngOnDestroy`: muestra en consola `"HomeComponent destruido: limpiando recursos"`.
5. Muestra en la plantilla un listado con el título de cada tarea usando `@for`.

### Resultado esperado
Al navegar al componente `/home`, la consola muestra los mensajes de `ngOnInit` con el número de tareas cargadas. Al salir de la ruta, se muestra el mensaje de `ngOnDestroy`.

### Ampliación (opcional)
Añade `ngDoCheck` y muestra en consola cuántas veces se ejecuta al interactuar con la página. Reflexiona sobre por qué no es recomendable usarlo para lógica costosa.

# 6. Sintaxis de la plantilla(Template Syntax).

Cada componente tiene una plantilla asociada dónde se visualizará la información de este. Estas plantillas son archivos .html en cuyo interior encontraremos principalmente código HTML, sin embargo, también se puede usar una sintaxis especial que permitirá añadirle un comportamiento dinámico al contenido de la misma.

La sintaxis de las plantillas nos permitirá vincular el HTML con la lógica del componente (TypeScript) creando una interfaz dinámica y reactiva.

## 6.1. Interpolación.

La interpolación es una técnica que se utiliza en Angular para enlazar datos desde el controlador a la vista o plantilla HTML, lo que nos permitirá mostrar valores de las propiedades de un componente de manera dinámica. 

Para poder indicarle al framework que evalué una expresión de controlador usaremos dobles llaves ``{{ expresión }}``

Supongamos que tenemos una propiedad llamada titulo en el controlador del componente Home:

```ts
// home.component.ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-home',
  imports: [],
  templateUrl: './home.component.html',
  styleUrl: './home.component.css'
})
export class HomeComponent {

  title = '@joseprofeinformatica';

  obtenerMensaje(){
    return "Hola, soy @joseprofeinformatica"
  }
}

```

En la plantilla interpolaremos el valor de title de la siguiente forma:

```html
<h1>Hola! {{title}}</h1>
```

Al ejecutar este código, el navegador renderizará así:

![Interpolation](https://raw.githubusercontent.com/joseprofeinformatica/angular-tutorial/refs/heads/main/readme-images/interpolation.png)

### 6.1.1. Características de la interpolación:

- Permite evaluar expresiones simples de TypeScript:
    
    ```html
    <p>El año es: {{ 2024 }}</p>
    <p>La suma es: {{ 2 + 3 }}</p>
    ```
    
- Permite realizar llamadas a métodos:
    
    ```html
    <p>Mensaje: {{ obtenerMensaje() }}</p>
    ```

## 6.2. Tipos de enlace de datos.

Angular ofrece cuatro mecanismos para vincular datos entre el controlador y la plantilla. Es útil conocerlos de un vistazo antes de profundizar en cada uno:

| Tipo | Dirección | Sintaxis | Ejemplo |
|------|-----------|----------|---------|
| **Interpolación** | Componente → Vista | `{{ expresión }}` | `{{ task.title }}` |
| **Property Binding** | Componente → Vista | `[propiedad]="expresión"` | `[disabled]="loading"` |
| **Event Binding** | Vista → Componente | `(evento)="método()"` | `(click)="deleteTask()"` |
| **Two-way Binding** | Componente ↔ Vista | `[(ngModel)]="propiedad"` | `[(ngModel)]="search"` |

Los tres primeros tipos se estudian en detalle en las secciones 6.1, 10 y 8 respectivamente. El enlace bidireccional se cubre en la sección 9.

> [!NOTE]
> En Angular moderno se recomienda usar **Signals** (`signal()`, `computed()`) en lugar de propiedades simples para el estado del componente. Con Signals la actualización de la vista es más eficiente porque Angular solo repinta exactamente el elemento que cambió.

## 6.3. Directivas.

Las directivas son instrucciones que le indican al framework cómo renderizar los diferentes elementos. Esto permitirá modificar la estructura del DOM: aplicar estilos, añadir comportamientos, realizar operaciones condicionales, etc.

Las directivas se dividen en tres categorías:

- Directivas Estructurales.
- Directivas de Atributo.
- Directivas Personalizadas.

> [!IMPORTANT]
> Para poder emplear las directivas es necesario importar el módulo `CommonModule` en la clase del componente donde se vayan a usar.

Para explicar las directivas incluiremos en la clase del componente TaskList la siguiente información:

```ts
import { CommonModule } from '@angular/common';
import { Component } from '@angular/core';

@Component({
  selector: 'app-tasklist',
  imports: [],
  templateUrl: './tasklist.component.html',
  styleUrl: './tasklist.component.css'
})
export class HomeComponent {

  tasks = [
  {
    id: 'task-001',
    title: 'Preparar presentación de Angular',
    description: 'Crear diapositivas sobre componentes, servicios y rutas.',
    priority: 'high',
    status: 'in-progress',
    createdAt: '2026-04-07T09:00:00',
    dueAt: '2026-04-10T18:00:00'
  },
  {
    id: 'task-002',
    title: 'Corregir prácticas de alumnos',
    description: 'Revisar los ejercicios de Angular entregados por el grupo.',
    priority: 'high',
    status: 'pending',
    createdAt: '2026-04-07T10:30:00',
    dueAt: '2026-04-09T23:59:00'
  },
  {
    id: 'task-003',
    title: 'Comprar material escolar',
    description: 'Adquirir cuadernos, rotuladores y carpetas.',
    priority: 'medium',
    status: 'completed',
    createdAt: '2026-04-06T17:00:00',
    dueAt: '2026-04-08T14:00:00'
  },
  {
    id: 'task-004',
    title: 'Preparar examen trimestral',
    description: 'Diseñar preguntas sobre componentes, servicios y formularios reactivos.',
    priority: 'high',
    status: 'pending',
    createdAt: '2026-04-07T11:15:00',
    dueAt: '2026-04-15T09:00:00'
  },
  {
    id: 'task-005',
    title: 'Actualizar contenido de Planify',
    description: 'Añadir módulo de categorías y pruebas de visualización.',
    priority: 'low',
    status: 'completed',
    createdAt: '2026-04-05T08:45:00',
    dueAt: '2026-04-12T20:00:00'
  }
  ];
}

```

### 6.3.1. Directivas estructurales:

Son aquellas que cambian la estructura del DOM, es decir, añaden o eliminan elementos según una condición o una lógica determinada. Estas directivas se identifican por el prefijo `*` que indica que Angular debe manejar el DOM de forma especial.

Ejemplos de directivas estructurales:

- `*ngIf`: renderiza un elemento del DOM si se cumple una determinada expresión booleana.

- `*ngFor:` renderiza un conjunto de elementos de forma repetida en función de una colección de objetos.

- **`*ngSwitch`, `*ngSwitchCase`, y `*ngSwitchDefault`**: Permiten una lógica de control similar a `switch`, donde se evalúa una expresión y se muestra un bloque específico.

```html
<div class="container">
    <table class="table table-striped" *ngIf="tasks.length > 0">
        <thead>
            <tr>
                <th scope="col">TITLE</th>
                <th scope="col">DESCRIPTION</th>
                <th scope="col">PRIORITY</th>
                <th scope="col">STATUS</th>
                <th scope="col">DUE AT</th>
            </tr>
        </thead>
        <tbody>
            <tr *ngFor="let task of tasks">
                <td>{{task.title}}</td>
                <td>{{task.description}}</td>
                <td>
                    <span [ngSwitch]="task.priority">
                        <span *ngSwitchCase="'high'">Alta</span>
                        <span *ngSwitchCase="'medium'">Media</span>
                        <span *ngSwitchDefault="'low'">Baja</span>
                    </span>
                </td>
                <td>
                    <span [ngSwitch]="task.status">
                        <span *ngSwitchCase="'pending'">Pendiente</span>
                        <span *ngSwitchCase="'in-progress'">En progreso</span>
                        <span *ngSwitchDefault="'completed'">Completada</span>
                    </span>
                </td>
                <td>{{task.dueAt}}</td>
            </tr>
        </tbody>
    </table>
</div>
```


### 6.3.2. Nueva sintaxis para el flujo de control (New Control Flow Syntax).
A partir de Angular 17 se introduce una nueva sintaxis para controlar el flujo de nuestros elementos. La principal diferencia es que no es necesario introducirlas dentro de ninguna etiqueta HTML y que usan el caracter `@`. A continuación se muestran varios ejemplos:

- `@if` → nos permitirá controlar si se añadirán bloques de código HTML según si se cumple o no una determinada condición:

- `@for` → nos permitirá generar muchos elementos HTML a partir del recorrido de un conjunto de elementos:

- `@switch/@case/@default` → nos permitirá mostrar una estructura de código u otra según la expresión evaluada, así como mostrar una estructura por defecto en el supuesto que no se cumpla ninguna condición. A continuación se muestra un ejemplo de cómo se evalúa la ejecución de una función que genera números aleatorios entre 1 y 3:

```html
<div class="container">

  @if (tasks.length > 0) {
    <table class="table table-striped">
      <thead>
        <tr>
          <th scope="col">TITLE</th>
          <th scope="col">DESCRIPTION</th>
          <th scope="col">PRIORITY</th>
          <th scope="col">STATUS</th>
          <th scope="col">DUE AT</th>
        </tr>
      </thead>
      <tbody>

        @for (task of tasks; track task.id) {
          <tr>
            <td>{{ task.title }}</td>
            <td>{{ task.description }}</td>

            <td>
              @switch (task.priority) {
                @case ('high') {
                  <span>Alta</span>
                }
                @case ('medium') {
                  <span>Media</span>
                }
                @default {
                  <span>Baja</span>
                }
              }
            </td>

            <td>
              @switch (task.status) {
                @case ('pending') {
                  <span>Pendiente</span>
                }
                @case ('in-progress') {
                  <span>En progreso</span>
                }
                @default {
                  <span>Completada</span>
                }
              }
            </td>

            <td>{{ task.dueAt }}</td>
          </tr>
        }

      </tbody>
    </table>
  } @else {
    <div class="alert alert-info">
      No hay tareas disponibles
    </div>
  }

</div>
```
### 6.3.3 `ng-container`

`<ng-container>` es un contenedor lógico que no se renderiza en el DOM.
Sirve para agrupar elementos o aplicar directivas estructurales (*ngIf, *ngFor, @if, @for, etc.) sin añadir nodos extra al HTML.

En el siguiente fragmento de código se ha tenido que añadir una etiqueta `<span>`,que se mostrará en el DOM, para controlar la visibilidad de un conjunto de subetiquetas.

```html
<span [ngSwitch]="task.status">
  <span *ngSwitchCase="'pending'"">Pendiente</span>
  <span *ngSwitchCase="'in-progress'"">En progreso</span>
  <span *ngSwitchDefault="'completed'"">Completada</span>
</span>
```

Para evitar esta casuística se podría usar la etiqueta `<ng-container>`:

```html
<ng-container [ngSwitch]="task.status">
  <span *ngSwitchCase="'pending'"">Pendiente</span>
  <span *ngSwitchCase="'in-progress'"">En progreso</span>
  <span *ngSwitchDefault="'completed'"">Completada</span>
</ng-container>
```
### 6.3.4 `ng-template`
`<ng-template>` define un bloque de código HTML que Angular no renderiza de inmediato, sino que guarda como una plantilla, pudiéndose controlar su visibilidad según determinadas acciones.

En el siguiente ejemplo se muestra cómo controlar la visibilidad del bloque `#noTask`. Si el listado de tareas no está vacío, se mostrará una tabla con estas, de lo contrario, se mostrará el bloque `#noTask` que mostrará un mensaje indicando que no existen tareas.

```html
<ng-template #noTasks>
  <p>No existen tareas.</p>
</ng-template>

<ng-container *ngIf="tasks.length > 0; else noTasks">
  <table>...</table>
</ng-container>
```

### 6.3.5. Directivas de atributo.

Son aquellas que modifican la apariencia o el comportamiento de un elemento en el DOM. A diferencia de las directivas estructurales, estas no cambian la estructura del DOM.

Ejemplos de directivas de atributo:

- **`ngClass`**: Añade o elimina clases CSS en un elemento de acuerdo con una expresión.

```html
<!--EJEMPLO 1: Cambia el color del badge según la prioridad de la tarea -->

<span class="badge" [ngClass]="{
  'bg-danger': task.priority === 'high',
  'bg-warning text-dark': task.priority === 'medium',
  'bg-info': task.priority === 'low'
}">
  @switch (task.priority) {
    @case ('high') { Alta }
    @case ('medium') { Media }
    @default { Baja }
  }
</span>

<!-- RESULTADO del HTML renderizado -->
<span class="badge" class="bg-danger">Alta</span>
<span class="badge" class="bg-warning">Media</span>
<span class="badge" class="bg-info">Baja</span>

```

- **`ngStyle`**: Cambia estilos en línea de un elemento basados en una expresión.

```html
<!--EJEMPLO 1: Tacha la fila si la tarea está completada y reduce la opacidad -->

<tr [ngStyle]="{
        'text-decoration': task.status === 'completed' ? 'line-through' : 'none',
        'opacity': task.status === 'completed' ? '0.6' : '1'}">

<!-- RESULTADO: HTML renderizado para tarea completada-->
<tr style="text-decoration:line-through;opacity:0.6">...</tr>

<!--EJEMPLO 2: Pone en rojo la fecha si la tarea tiene una prioridad alta -->

<td [ngStyle]="{'color': task.priority === 'high' ? 'red' : 'inherit'}">
          {{ task.dueAt }}
    </td>

<!-- RESULTADO: HTML renderizado para tarea con prioridad alta-->
<td style="color:red">{{ task.dueAt }}</td>
```

---

## RETO 6.1: Funcionalidad componente TaskList

**Dificultad:** Media

### Objetivo
Implementar la funcionalidad básica del componente `TaskListComponent`: definir el modelo de datos `Task`, inicializar un listado de tareas de ejemplo y mostrarlo en una tabla de Bootstrap con colores según prioridad y estado.

### Conocimientos previos necesarios
- Interpolación y directivas `@for` / `@if` (secciones 6.1 y 6.3)
- Sintaxis de plantillas (sección 6)

### Pasos sugeridos
1. Crea el archivo `src/app/models/task.model.ts` con la siguiente interfaz:
   ```ts
    export type TaskPriority = 'low' | 'medium' | 'high';
    export type TaskStatus = 'pending' | 'in-progress' | 'completed';

    export interface Task {
      id: string;
      title: string;
      description: string;
      priority: TaskPriority;
      status: TaskStatus;
      createdAt: string;
      dueAt: string;
    }
   ```

2. En el controlador de `TaskListComponent`, declara la propiedad `tasks: Task[]` e inicialízala con al menos cinco tareas de ejemplo. Puedes utilizar las proporcionadas en los ejemplos anteriores. Muy imporante indicar el tipo de dato del array.

3. En la plantilla, añade una tabla de Bootstrap con las columnas: **Title**, **Description**, **Priority**, **Status**, **Due At**, **Actions**. Puedes utilizar como base la tabla indicada como ejemplo en la sección 6.3.2.

4. La prioridad de las tareas se debe mostar como un span de tipo badge. Investiga como insertar un badge de Bootstrap.

5. Según la prioridad de la tarea, el badge será de un tipo diferente, por lo que será necesario cambiar su clase usando una directiva de clase [ngClass]:
   - `'low'`  → `bg-info`
   - `'medium'`  → `bg-warning text-dark`
   - `'high'`  → `bg-danger`

6. Según el estado de la tarea, se mostrará un estilo diferente para la etiqueta span que muestra su estado, utilizando para ello la directiva de estilo [ngClass]:
    - `'pending'`  → `text-danger fw-bold`
    - `'in-progress'`  → `text-primary fw-bold`
    - `'completed'`  → `text-success fw-bold`

7. Si la tarea tiene una prioridad alta, se mostrará el color de la celda `Due At` en color rojo, de lo contrario, se le establecerá `inherit`.

8. Cuando una tarea tenga el estado `Completed` se tachará (text-decoration:line-through) toda la fila dónde se muestra la información de esta y se cambiará la opacidad (opacity) del texto a 0.6. Todo ello usando se deberá implementar usando la directiva de estilo `[ngStyle]`.

9. Añade los iconos de Bootstrap Icons en las columnas de priority y status:
   - `bi-arrow-up-circle-fill` → visible si priority es `'low'` o `'medium'` y la tarea no está completada
   - `bi-arrow-down-circle-fill` → visible si priority es `'high'` o `'medium'` y la tarea no está completada
   - `bi-play-fill` → visible si status es `'pending'`
   - `bi-check-lg` → visible si status es `'in-progress'`
   - `bi-arrow-return-right` → visible si status es `'completed'`

10. En la columna **Acciones**, añade los iconos `bi-pencil-square` y `bi-trash`.

### Resultado esperado
La tabla muestra las tareas con colores de fondo diferenciados por prioridad y estado, e iconos de acción en cada fila:

![TaskList Component](https://raw.githubusercontent.com/josearodriguezdaw/angular-tutorial/refs/heads/main/readme-images/tasklist-component.png)

### Ampliación (opcional)
La tabla no se adapta bien a pantallas pequeñas. Busca en la documentación de Bootstrap un componente alternativo como las tarjetas, para que sea más responsivo.


---

## RETO 6.2: Información si no existen tareas

**Dificultad:** Básica

### Objetivo
Mejorar la experiencia de usuario en `TaskListComponent` mostrando un mensaje informativo cuando el array de tareas está vacío, en lugar de una tabla vacía.

### Conocimientos previos necesarios
- Directiva `@if` / `@else` (sección 6.3)

### Pasos sugeridos
1. En la plantilla de `TaskListComponent`, envuelve la tabla en un bloque `@if (tasks.length > 0)`.
2. Añade un bloque `@else` que muestre un mensaje del estilo: `"No tienes tareas creadas. ¡Crea tu primera tarea!"`.
3. Opcional: añade un icono de Bootstrap Icons y un botón "Nueva tarea" dentro del bloque vacío.
4. Comprueba el comportamiento vaciando temporalmente el array `tasks` en el controlador.

### Resultado esperado
Cuando el array de tareas está vacío, la plantilla muestra el mensaje informativo en lugar de la tabla. Cuando hay tareas, se muestra la tabla con normalidad.


# 7. Pipes.

Los **pipes** son funciones que se usan directamente en la plantilla HTML para transformar o formatear datos antes de mostrarlos. No modifican el valor original en el controlador, solo cambian cómo se muestra.

La sintaxis es: `{{ valor | nombrePipe }}` o con parámetros: `{{ valor | nombrePipe:parametro }}`

## 7.1. Pipes integrados en Angular.

Angular incluye una colección de pipes listos para usar. Los más útiles para Planify son:

| Pipe | Uso | Ejemplo | Resultado |
|------|-----|---------|-----------|
| `date` | Formatea fechas | `{{ fecha \| date:'dd/MM/yyyy' }}` | `01/04/2026` |
| `uppercase` | Texto en mayúsculas | `{{ 'hola' \| uppercase }}` | `HOLA` |
| `lowercase` | Texto en minúsculas | `{{ 'HOLA' \| lowercase }}` | `hola` |
| `titlecase` | Primera letra en mayúscula | `{{ 'hola mundo' \| titlecase }}` | `Hola Mundo` |
| `number` | Formato numérico | `{{ 1234.5 \| number:'1.2-2' }}` | `1,234.50` |
| `currency` | Formato moneda | `{{ 9.99 \| currency:'EUR' }}` | `€9.99` |
| `json` | Convierte a JSON legible | `{{ objeto \| json }}` | `{ "id": 1, ... }` |
| `slice` | Recorta arrays o strings | `{{ tareas \| slice:0:3 }}` | primeras 3 tareas |
| `async` | Desuscribe Observables automáticamente | `{{ observable$ \| async }}` | valor del observable |

> [!NOTE]
> Para usar los pipes integrados (`DatePipe`, `UpperCasePipe`, etc.) es necesario importarlos en el componente. Puedes importarlos individualmente o importar `CommonModule` que los incluye todos.

```ts
import { DatePipe, UpperCasePipe } from '@angular/common';

@Component({
  imports: [DatePipe, UpperCasePipe],
  ...
})
```

**Ejemplo con fechas en Planify:**

```html
<!-- tasklist.component.html -->
<td>{{ task.expirationDate | date:'dd/MM/yyyy' }}</td>
<td>{{ task.title | titlecase }}</td>
```

**Encadenamiento de pipes:** se pueden usar varios pipes seguidos:

```html
{{ task.description | slice:0:50 | uppercase }}
```

## 7.2. Pipes con el pipe `async`.

El pipe `async` es especialmente útil con Firebase u Observables porque se suscribe automáticamente al Observable y se desuscribe al destruir el componente, evitando fugas de memoria:

```html
<!-- En lugar de suscribirse en el controlador -->
@for (tarea of tareas$ | async; track tarea.id) {
  <tr>...</tr>
}
```

## 7.3. Pipes personalizados.

Cuando los pipes integrados no son suficientes, puedes crear uno propio. Por ejemplo, un pipe que trunca un texto si supera un número de caracteres:

```bash
ng generate pipe pipes/truncate
```

```ts
// truncate.pipe.ts
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({
  name: 'truncate'
})
export class TruncatePipe implements PipeTransform {
  transform(value: string, limit: number = 50): string {
    if (!value) return '';
    return value.length > limit ? value.substring(0, limit) + '...' : value;
  }
}
```

Uso en la plantilla:

```html
<td>{{ task.description | truncate:40 }}</td>
```

---

## RETO 7.1: Pipes en la tabla de tareas de Planify

**Dificultad:** Media

### Objetivo
Aplicar pipes integrados y un pipe personalizado en el componente `TaskList` para mejorar la presentación de los datos de las tareas.

### Conocimientos previos necesarios
- Interpolación y directivas (sección 6.1 y 6.3)
- Pipes integrados de Angular (sección 7.1)
- Pipes personalizados (sección 7.3)

### Pasos sugeridos
1. Aplica el pipe `date:'dd/MM/yyyy'` a la columna de fecha de expiración de la tabla de tareas.
2. Aplica `titlecase` al nombre de cada tarea.
3. Genera un pipe personalizado llamado `truncate` con `ng generate pipe pipes/truncate`.
4. Implementa el pipe para que recorte la descripción de una tarea a 50 caracteres y añada `...` si se supera ese límite.
5. Aplica el pipe `truncate` a la columna de descripción de la tabla.

### Resultado esperado
La tabla de tareas muestra las fechas formateadas en `dd/MM/yyyy`, los nombres con la primera letra en mayúscula, y las descripciones largas recortadas a 50 caracteres con puntos suspensivos.

### Ampliación (opcional)
Añade un parámetro al pipe `truncate` para que el número máximo de caracteres sea configurable desde la plantilla: `{{ task.description | truncate:30 }}`.

---

# 8. Event Binding.

Angular permite enlazar eventos del DOM a métodos o funciones del componentes. Para enlazar eventos se usa la sintaxis `(evento)=”accion()”` en la etiqueta del elemento en cuestión al que queremos enlazar dicho evento.

- evento → es el tipo de evento que será capturado. Algunos de los posibles eventos son:
    - `click`: Se dispara cuando se hace clic en un elemento.
    - `dblclick`: Se dispara cuando se hace doble clic en un elemento.
    - `mouseenter`: Se dispara cuando el cursor del ratón entra en el área de un elemento.
    - `mouseleave`: Se dispara cuando el cursor del ratón sale del área de un elemento.
    - `mousemove`: Se dispara cuando el cursor del ratón se mueve sobre un elemento.
    - `mousedown`: Se dispara cuando se presiona un botón del ratón sobre un elemento.
    - `mouseup`: Se dispara cuando se suelta un botón del ratón sobre un elemento.
    - `keydown`: Se dispara cuando se presiona una tecla.
    - `keyup`: Se dispara cuando se suelta una tecla.
    - `keypress`: Se dispara cuando se presiona una tecla que genera un carácter (menos común en versiones recientes).
    - `change`: Se dispara cuando el valor de un elemento de formulario cambia.
    - `input`: Se dispara cuando el valor de un elemento de entrada se modifica (incluye el evento `keyup`).
- accion() → método del controlador que se ejecutará cuando se capture el evento.

## 8.1. Ejemplo de cómo capturar un evento click:

```ts
// app.component.ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  mensaje: string = '';

  mostrarMensaje() {
    this.mensaje = '¡Botón clicado!';
  }
}
```

```html
<!-- app.component.html -->
<button (click)="mostrarMensaje()">Haz clic aquí</button>
<p>{{ mensaje }}</p>
```

Cuando el usuario hace clic en el botón, el método mostrarMensaje() se ejecuta y cambia el valor de mensaje, que luego se muestra en la vista.



## 8.2. Obtener el elemento que ha desencadenado el evento.

En Angular, puedes capturar el elemento que ha desencadenado un evento pasándole el objeto $event al método del componente. Este objeto $event contiene información detallada sobre el evento, incluido el elemento DOM que fue clicado.

```html
<button (click)="capturarElemento($event)">Haz clic aquí</button>
```

```ts
capturarElemento(event: Event) {
	const elementoClicado = event.target as HTMLElement;  // Convertir el target a un elemento HTML

	console.log('Elemento clicado:', elementoClicado);
	console.log('Texto del elemento:', elementoClicado.innerText);  // Ejemplo: texto del elemento
	console.log('ID del elemento:', [elementoClicado.id](http://elementoclicado.id/));  // Ejemplo: ID del elemento
}
```

## 8.3. Ejemplo de cómo capturar un evento de teclado keyup:

```ts
// app.component.ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  mensaje: string = '';

  mostrarTexto(event:Event){
    const element = event.target as HTMLInputElement;
    console.log(element.value)
  }
}

```

```html
<!-- app.component.html -->
<div>
  <input type="text" placeholder="Introduce un texto aquí!" (keyup)="mostrarText($event)"/>
</div>
```
---

## RETO 8.1: Buscador de tareas en Planify

**Dificultad:** Media

### Objetivo
Añadir un buscador en tiempo real al componente `TaskList` que filtre las tareas según el texto introducido por el usuario y muestre cuántos resultados se han encontrado.

### Conocimientos previos necesarios
- Interpolación (sección 6.1)
- Directivas `@for` e `@if` (sección 6.3)
- Event Binding (sección 8)

### Pasos sugeridos
1. Añade en el controlador de `TaskList` una propiedad `filtro: string = ''` y un getter `tareasFiltradas` que devuelva las tareas cuyo título o descripción contenga el texto de `filtro` (usa `filter` y `includes`).
2. En la plantilla, añade encima de la tabla un `<input>` de tipo texto con el evento `(input)` apuntando a un método `onFiltro($event)` que actualice la propiedad `filtro`.
3. Muestra debajo del input el número de resultados: `{{ tareasFiltradas.length }} tarea(s) encontrada(s)`.
4. Sustituye el `@for` de la tabla para que itere sobre `tareasFiltradas` en lugar del array completo.
5. Añade un bloque `@if` que muestre el mensaje `"No se han encontrado tareas"` cuando `tareasFiltradas.length === 0`.

### Resultado esperado
Al escribir en el buscador, la tabla se actualiza instantáneamente mostrando solo las tareas que coinciden con el texto introducido. El contador de resultados refleja el número de tareas visibles.

### Ampliación (opcional)
Añade un botón "Limpiar" que vacíe el filtro y restaure la lista completa de tareas.

---

## RETO 8.2: Funcionalidad iconos tasklist

**Dificultad:** Media

### Objetivo
Dar funcionalidad a los iconos de la tabla del componente `TaskList` para que el usuario pueda cambiar la prioridad, el estado y borrar tareas directamente desde la lista.

### Conocimientos previos necesarios
- Event Binding con `(click)` (sección 8)
- Directiva `@if` (sección 6.3)
- Manipulación de arrays en TypeScript

### Pasos sugeridos
1. Implementa el método `increasePriority(task: Task)` que suba la prioridad: `'low'` → `'medium'` → `'high'`. Enlázalo al icono `bi-arrow-up-circle-fill`.
2. Implementa el método `decreasePriority(task: Task)` que baje la prioridad: `'high'` → `'medium'` → `'low'`. Enlázalo al icono `bi-arrow-down-circle-fill`.
3. Implementa el método `changeStatus(task: Task)` que avance el estado según el flujo: `'pending'` → `'in-progress'` → `'completed'` → `'pending'`. Enlázalo a los iconos de estado.
4. Implementa el método `deleteTask(task: Task)` que elimine la tarea del array con `filter`. Enlázalo al icono `bi-trash`.
5. Para el icono `bi-pencil-square`, implementa un método que muestre por consola `”Editando tarea: [title]”`. Esta funcionalidad se completará en secciones posteriores.

### Resultado esperado
Al hacer clic en los iconos, la prioridad y el estado de cada tarea se actualizan en la tabla de forma inmediata. Al hacer clic en el icono de borrar, la fila desaparece de la tabla.

### Ampliación (opcional)
Muestra un mensaje de confirmación en consola antes de borrar una tarea, indicando el título de la tarea que va a eliminarse.


# 9. Two-Way Data Binding.

El **two-way data binding** o enlace de datos bidireccional combina el **property binding** `[]` y el **event binding** `()` en una sola sintaxis. Permite que los cambios en la vista se reflejen automáticamente en el controlador y viceversa.

La sintaxis para el two-way binding es `[()]` — conocida informalmente como **"banana in a box"** por la forma de los corchetes y los paréntesis.

```html
<input [(ngModel)]="nombreVariable" />
```

Esto es equivalente a escribir:

```html
<input [value]="nombreVariable" (input)="nombreVariable = $event.target.value" />
```

## 9.1. Ejemplo: campo de texto con vista en vivo.

Supongamos que queremos que al escribir en un `<input>`, el texto aparezca inmediatamente en un `<p>` debajo:

```ts
// ejemplo.component.ts
export class EjemploComponent {
  nombre: string = '';
}
```

```html
<!-- ejemplo.component.html -->
<input type="text" [(ngModel)]="nombre" placeholder="Escribe tu nombre" />
<p>Hola, {{ nombre }}!</p>
```

Cada vez que el usuario escribe en el campo, `nombre` se actualiza en el controlador y la interpolación `{{ nombre }}` lo muestra en tiempo real.

## 9.2. Requisito: importar `FormsModule`.

> [!IMPORTANT]
> Para usar `[(ngModel)]` es obligatorio importar `FormsModule` en el componente donde se vaya a utilizar.

```ts
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-ejemplo',
  imports: [FormsModule],
  templateUrl: './ejemplo.component.html',
})
export class EjemploComponent {
  nombre: string = '';
}
```

---

## RETO 9.1: Contador de caracteres en la descripción de una tarea

**Dificultad:** Básica

### Objetivo
Añadir un contador de caracteres en tiempo real al campo de descripción del formulario de creación/edición de tareas de Planify, con un aviso visual cuando el usuario se acerca al límite permitido.

### Conocimientos previos necesarios
- Interpolación (sección 6.1)
- Event Binding (sección 8)
- Two-Way Data Binding (sección 9.1 y 9.2)

### Pasos sugeridos
1. En el controlador del componente de formulario de tareas, declara la constante `maxCaracteres: number = 200` y la propiedad `descripcion: string = ''`.
2. Enlaza el `<textarea>` de descripción con `[(ngModel)]="descripcion"`.
3. Muestra debajo del `<textarea>` el contador: `{{ descripcion.length }} / {{ maxCaracteres }}`.
4. Añade un estilo condicional que muestre el contador en color naranja cuando supere el 80 % del límite y en rojo cuando lo supere.
5. Deshabilita el botón de guardar con `[disabled]` cuando `descripcion.length > maxCaracteres`.

### Resultado esperado
Al escribir en el campo de descripción, el contador se actualiza al instante. Al acercarse al límite el texto cambia a naranja, y al superarlo cambia a rojo y el botón de guardar queda deshabilitado.

### Ampliación (opcional)
Muestra también una barra de progreso de Bootstrap (`progress-bar`) que refleje el porcentaje de caracteres usados respecto al máximo.

---

# 10. Property Binding.

El property binding o enlace de propiedades es una técnica que nos permitirá enlazar las propiedades del controlador con las propiedades del DOM. Esto significa que podremos vincular datos del controlador a las propiedades de un elemento HTML, lo que permite que el DOM se actualice cuando se actualice automáticamente los datos del controlador.

El property binding se utiliza en la plantilla HTML empleando la sintaxis de corchetes `[]` . La expresión dentro del corchete se evalúa y el valor resultante se asigna a la propiedad del elemento del DOM correspondiente.

![Property Binding Scheme](https://raw.githubusercontent.com/josearodriguezdaw/angular-tutorial/refs/heads/main/readme-images/property-binding.png)

Fuente: [https://zainulebadd.medium.com/property-binding-in-angular-explained-6eebf850e1be](https://zainulebadd.medium.com/property-binding-in-angular-explained-6eebf850e1be)

A continuación se muestra un ejemplo de cómo usar property binding en Angular.

```ts
// archivo: app.component.ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  // Propiedad del componente
  titulo: string = 'Hola, mundo!';
  imagenUrl: string = 'https://example.com/imagen.jpg';
  habilitarBoton: boolean = true;
}
```

```html
<!-- archivo: app.component.html -->
<h1 [textContent]="titulo"></h1> <!-- Binding a la propiedad textContent -->
<img [src]="imagenUrl" alt="Descripción de la imagen"> <!-- Binding a la propiedad src -->
<button [disabled]="!habilitarBoton">Enviar</button> <!-- Binding a la propiedad disabled -->
```

- **`[textContent]="titulo"`**: Vincula la propiedad `textContent` del elemento `<h1>` al valor de la propiedad `titulo` del componente. Cada vez que `titulo` cambia, el contenido del `<h1>` se actualiza automáticamente.
- **`[src]="imagenUrl"`**: Vincula la propiedad `src` de la etiqueta `<img>` a `imagenUrl`. Esto permite que la imagen mostrada cambie según el valor de `imagenUrl`.
- **`[disabled]="!habilitarBoton"`**: Vincula la propiedad `disabled` del botón al valor booleano de `habilitarBoton`. Si `habilitarBoton` es `false`, el botón estará deshabilitado.

A continuación se muestra algunas de las propiedades que se pueden usar:
- **`[hidden]`**: Muestra u oculta un elemento (es similar a `*ngIf`, pero mantiene el elemento en el DOM).
- **`textContent`**: Establece el contenido de texto de un elemento.
- **`innerHTML`**: Establece el contenido HTML de un elemento.
- **`value`**: Utilizado con elementos de formulario como `<input>` o `<textarea>`, establece el valor del campo.
- **`src`**: Establece la fuente de una imagen (`<img>`).
- **`href`**: Establece el destino de un enlace (`<a>`).
- **`disabled`**: Habilita o deshabilita un elemento, como un botón o un campo de entrada.
- **`checked`**: Establece si un checkbox o un radio button está seleccionado.
- **`selected`**: Establece si una opción en un `<select>` está seleccionada.
- **`placeholder`**: Establece un texto de marcador de posición en campos de entrada.

También existen propiedades de estilo:

- `style.color`
- `style.backgroundColor`
- `style.fontSize`
- `style.border`

Otro de los aspectos interesantes es que se puede agregar o quitar clases CSS de un elemento usando la sintaxis de enlace de clases:

```html
<div [class.active]="isActive"></div>
```

`isActive` hace referencia a una propiedad del controlador, si este es `true` se añadirá la clase active quedando de esta forma:

```html
<div class="active">
```

### 10.1. Beneficios del Property Binding

- **Actualización Automática**: Cualquier cambio en la propiedad del componente se refleja automáticamente en la vista, lo que simplifica la gestión del estado.
- **Interactividad**: Permite crear interfaces de usuario interactivas que responden a los cambios en los datos.
- **Claridad**: Hace que el código sea más legible y mantenible al separar la lógica del componente de la presentación.

---

## RETO 10.1: Estilo visual dinámico de tareas en Planify

**Dificultad:** Básica

### Objetivo
Usar Property Binding para aplicar clases CSS y estilos dinámicos a las filas o tarjetas de tareas según su prioridad y estado, mejorando la legibilidad visual de la lista.

### Conocimientos previos necesarios
- Interpolación (sección 6.1)
- Directiva `@for` (sección 6.3)
- Property Binding (sección 10)

### Pasos sugeridos
1. Define en la hoja de estilos del componente `TaskList` las clases `priority-high`, `priority-medium` y `priority-low` con colores de fondo distintos (p. ej. rojo claro, amarillo claro, verde claro).
2. En la plantilla, aplica la clase correspondiente a cada fila `<tr>` usando la sintaxis de enlace de clases:
   ```html
   <tr [class.priority-high]="task.priority === 'high'"
       [class.priority-medium]="task.priority === 'medium'"
       [class.priority-low]="task.priority === 'low'">
   ```
3. Deshabilita los botones de edición y borrado cuando el estado de la tarea sea `'completed'` usando `[disabled]="task.status === 'completed'"`.
4. Usa `[title]` para añadir un tooltip descriptivo a los iconos de acción: `[title]="'Editar tarea: ' + task.title"`.

### Resultado esperado
Las filas de la tabla muestran colores de fondo distintos según la prioridad de cada tarea. Los botones de edición y borrado aparecen deshabilitados en las tareas completadas.

### Ampliación (opcional)
Añade también un enlace de estilo `[style.opacity]="task.status === 'completed' ? '0.5' : '1'"` para reducir la opacidad de las tareas completadas y distinguirlas visualmente del resto.

# 11. Comunicación entre componentes.

**En esta sección aprenderás a:**
- Pasar datos de un componente padre a un hijo con `@Input()`.
- Emitir eventos desde un hijo hacia el padre con `@Output()` y `EventEmitter`.
- Comprender cuándo usar cada mecanismo de comunicación.

> [!NOTE]
> **Prerequisitos:** Debes tener creados y funcionando los componentes de Planify (sección 5) y haber practicado con Event Binding (sección 8) y Property Binding (sección 10).

## 11.1. Comunicación entre componentes: padre a hijo.

Para pasar datos de un componente padre a un componente hijo se usa el decorador `@Input()` dentro de la clase hijo, concretamente, en una de sus propiedades. Por ejemplo, supongamos que tenemos un componentes NavBar que recibe como dato de entrada un listado de los diferentes elementos que tendrá.

En el componente hijo NavBar tendremos la siguiente propiedad:

```ts
//navbar.component.ts
 @Input()
  listaOpciones:string[]=[];
```

Para poder pasarle desde el componente padre el listado de opciones tendremos que añadir a la etiqueta del componente hijo lo siguiente:

```html
<!--app.component.html-->
<app-navbar [listaOpciones]="opciones"></app-navbar>
```

Mediante property binding estamos mapeando la propiedad listaOpciones del hijo con la propiedad opciones del padre. Si nos fijamos en la clase padre, esta deberá contar con una propiedad llamada opciones.

```ts
//app.component.ts
export class AppComponent {
  opciones=["Inicio","Perfil","Acerca de"]
}
```

Si en el template del componente hijo usamos @for para mostrar todos los elementos recibidos del padre de la siguiente forma:

```html
   <!--navbar.component.html-->
    @for (opcion of listaOpciones; track opcion){
        <p>{{opcion}}</p>
    }
```

## 11.2. Comunicación entre componentes: hijo a padre.

Para enviar datos desde un componente hijo a su padre usaremos el decorador `@Output()` junto con `EventEmiiter`.

Siguiendo con el ejemplo anterior, supongamos que queremos enviarle al componente padre la opción del menú en la que hacen clic nuestros usuarios. Para ello, primeramente capturaremos dicho click en las opciones añadiendo la captura del evento en el HTML.

```html
<!--navbar.component.html-->
    @for (opcion of listaOpciones; track opcion){
        <p (click)="opcionClick($event)">{{opcion}}</p>
    }
```

En la clase del componente hijo tendremos lo siguiente:

```ts
//navbar.component.ts
export class NavbarComponent {

  @Input() listaOpciones:string[]=[];
  
  // Inicializamos el evento que le enviaremos al componente padre.
  @Output() opcionSeleccionada = new EventEmitter<string>();  // Evento de salida

	// Implementamos el método que se lanzará cuando se capture el clic en algunas de las opciones
  opcionClick(event:Event): void {
  
    //Obtenemos el elemento sobre el que se ha hecho clic.
    let elemento = event.target as HTMLElement;
    
    // Le enviamos un evento al padre con el texto del menú sobre el que se ha hecho click.
    this.opcionSeleccionada.emit(elemento.innerText);
  }
}
```

Una vez que se ha emitido el evento al componente padre es necesario capturarlo y definir qué función se ejecutará. Para capturar dicho evento usaremos lo visto en el apartado Event Binding. Concretamente, añadiremos lo siguiente en el template del componente padre:

```html
<!--app.component.html-->
<app-navbar [listaOpciones]="opciones" (opcionSeleccionada)="muestraOpcionSeleccionada($event)"></app-navbar>

```

- `(opcionSeleccionada)="muestraOpcionSeleccionada($event)"` → En este fragmento de código se captura el evento del hijo y se llama al método `muestraOpcionSeleccionada` que está definido en la clase padre, pasándole el mensaje del evento que ha ocurrido, que en este caso es un string.

En la clase padre se ha implementado la lógica del método anterior:

```ts
// app.component.ts
export class AppComponent {
  opciones=["Inicio","Perfil","Acerca de"];
  opcionSeleccionada="";
  
  muestraOpcionSeleccionada(opcion:string):void{
    this.opcionSeleccionada=opcion;
  }
}
```

Por último, para poder visualizar la opción seleccionada, se ha modificado la plantilla del componente padre y se ha añadido la siguiente línea:

```html
<!--app.component.html-->
<p>{{opcionSeleccionada}}</p>
```


## 11.3. Sintaxis moderna: `input()` y `output()` (Angular 17.1+)

Angular 17.1 introdujo las funciones `input()` y `output()` como alternativa más concisa a los decoradores `@Input()` y `@Output()`. Ambos enfoques son válidos en Angular 19, pero la nueva sintaxis es la recomendada en proyectos modernos.

```ts
import { Component, input, output } from '@angular/core';
import { Task } from '../models/task.model';

@Component({ ... })
export class TaskResumeComponent {

  // Equivale a @Input() task!: Task;
  task = input.required<Task>();

  // Equivale a @Output() onDelete = new EventEmitter<Task>();
  onDelete = output<Task>();
  onIncreasePriority = output<Task>();
}
```

En la plantilla del padre el uso es idéntico:

```html
<app-task-resume
  [task]="tarea"
  (onDelete)="eliminarTarea($event)">
</app-task-resume>
```

Para acceder al valor de un `input()` en el controlador se llama como función (es un Signal):

```ts
// Dentro del controlador hijo
ngOnInit() {
  console.log(this.task()); // ← se llama como signal
}
```

> [!NOTE]
> `input.required<T>()` es el equivalente a `@Input({ required: true })`. Si el padre no pasa el valor, Angular lanza un error en compilación.

## 11.4. Two-way binding con `model()` (Angular 17.1+)

`model()` simplifica el patrón de two-way binding entre componentes. Elimina la necesidad de declarar un `@Input()` y un `@Output()` con el sufijo `Change` manualmente.

```ts
import { Component, model } from '@angular/core';

@Component({ ... })
export class TaskFormComponent {

  // Equivale a @Input() description + @Output() descriptionChange
  description = model('');
}
```

En la plantilla del padre se puede usar la sintaxis banana-in-a-box:

```html
<app-task-form [(description)]="tareaDescripcion"></app-task-form>
```

Y dentro del componente hijo, se actualiza con `.set()`:

```ts
onInput(event: Event) {
  const value = (event.target as HTMLInputElement).value;
  this.description.set(value);
}
```

> [!TIP]
> Usa `model()` cuando el componente hijo necesita notificar al padre de cambios en un dato concreto (típico en campos de formulario reutilizables). Para eventos más complejos (borrar, guardar) sigue usando `output()`.

---

## RETO 11.1: Comunicación entre componentes en Planify

**Dificultad:** Alta

### Objetivo
Sustituir la tabla de tareas por un sistema de tarjetas usando comunicación entre `TaskListComponent` (padre) y `TaskResumeComponent` (hijo) mediante `@Input()` y `@Output()`.

### Conocimientos previos necesarios
- `@Input()` para pasar datos de padre a hijo (sección 11.1)
- `@Output()` y `EventEmitter` para comunicar eventos del hijo al padre (sección 11.2)

### Pasos sugeridos
1. En `TaskResumeComponent`, declara un `@Input() task: Task` para recibir la tarea del padre.
2. En la plantilla de `TaskResumeComponent`, diseña una tarjeta Bootstrap (`card`) que muestre el título, descripción, prioridad, estado y fecha de expiración de la tarea.
3. Declara en `TaskResumeComponent` los siguientes `@Output()`: `onDelete`, `onIncreasePriority`, `onDecreasePriority`, `onChangeStatus`, todos de tipo `EventEmitter<Task>`.
4. Enlaza cada botón o icono de la tarjeta al `EventEmitter` correspondiente.
5. En `TaskListComponent`, usa `@for` para renderizar un `<app-task-resume>` por cada tarea, pasando la tarea con `[task]` y capturando los eventos con `(onDelete)`, `(onIncreasePriority)`, etc.
6. Implementa en el controlador de `TaskListComponent` los métodos que gestionan cada acción sobre el array de tareas.

La estructura de componentes debe quedar así:

![Task List Structure](https://raw.githubusercontent.com/joseprofeinformatica/angular-tutorial/refs/heads/main/readme-images/tasklist-structure.png)

### Resultado esperado
La lista de tareas se muestra como tarjetas individuales. Las acciones realizadas en cada tarjeta (borrar, cambiar prioridad, cambiar estado) se propagan al padre y actualizan la lista correctamente.

### Ampliación (opcional)
Añade una animación CSS sencilla que haga que la tarjeta se desvanezca al ser eliminada antes de desaparecer de la lista.

---

## RETO 11.2: Modal de confirmación al borrar una tarea

**Dificultad:** Alta

### Objetivo
Evitar borrados accidentales mostrando un modal de confirmación de Bootstrap antes de eliminar una tarea. El modal se gestiona mediante comunicación entre componentes.

### Conocimientos previos necesarios
- `@Input()` y `@Output()` (sección 11.1 y 11.2)
- Componentes Bootstrap: modal
- Event Binding (sección 8)

### Pasos sugeridos
1. Crea un componente `confirm-modal` con dos `@Input()`: `mensaje: string` y `visible: boolean`.
2. Añade dos `@Output()`: `confirmado` y `cancelado`, ambos de tipo `EventEmitter<void>`.
3. En la plantilla del modal usa `[class.show]` y `[style.display]` para mostrarlo u ocultarlo según `visible`.
4. En `TaskResume`, al hacer clic en el icono de borrar, en lugar de borrar directamente, emite un evento al padre con la tarea a eliminar y activa la visibilidad del modal.
5. En `TaskList`, gestiona los eventos `confirmado` (borra la tarea) y `cancelado` (cierra el modal sin hacer nada).

### Resultado esperado
Al hacer clic en el icono de borrar de una tarea, aparece un modal con el mensaje "¿Seguro que quieres borrar esta tarea?" y dos botones: Confirmar y Cancelar. Solo si el usuario confirma, la tarea se elimina.

### Ampliación (opcional)
Reutiliza el componente `confirm-modal` en cualquier otra acción destructiva del proyecto (por ejemplo, al cerrar sesión).

---

# 12. Routing.

Angular cuenta con un módulo encargado de gestionar las rutas de nuestra aplicación, decidiendo qué pantalla cargar en cada momento. Mediante Routing nuestra aplicación se comportará como una SPA (Single Page Application), donde no se realizan recargas completas del navegador.

Tomando como referencia nuestra app Planify, algunas de las posibles rutas de nuestra aplicación pueden ser:

- [http://localhost:4200/](http://localhost:4200/)login
- [http://localhost:4200/](http://localhost:4200/)singin
- [http://localhost:4200/](http://localhost:4200/)home
- [http://localhost:4200/](http://localhost:4200/)tasks
- [http://localhost:4200/](http://localhost:4200/)new
- [http://localhost:4200/](http://localhost:4200/)edit/{id}
- [http://localhost:4200/](http://localhost:4200/)dashboard


Cada vez que se acceda a algunas de las anteriores rutas Angular cargará un componente específico.

Lo ideal sería contar con un componente dedicado para cada una de las rutas de primer nivel, es decir, siguiendo con el ejemplo anterior deberíamos tener los siguientes componentes: `login, singin, home, tasks, new, dashboard`. Estos componentes los crearemos dentro del directorio `src/app/pages`. 

![pages-structure](https://raw.githubusercontent.com/josearodriguezdaw/angular-tutorial/refs/heads/main/readme-images/pages-structure.png)

Fuente: [https://www.ganatan.com/tutorials/routing-with-angular](https://www.ganatan.com/tutorials/routing-with-angular)

Cada uno de estos componentes serán inyectados en el componente principal de nuestra aplicación `app-componet` , concretamente, se reemplazará la etiqueta `<router-outlet />` por el módulo en cuestión que sea cargado según la ruta indicada. Dentro de estos módulos “padres” se podrán cargar otros componentes hijos, así como usar rutas anidadas, lo cual lo veremos más adelante. A continuación se muestra un gráfico del funcionamiento:

![angular-routing](https://raw.githubusercontent.com/josearodriguezdaw/angular-tutorial/refs/heads/main/readme-images/angular-routing.png)


Fuente: [https://www.ganatan.com/tutorials/routing-with-angular](https://www.ganatan.com/tutorials/routing-with-angular)

## 12.1. Configuración de rutas simples.

1. **Modificación del archivo `src/app/app.routes.ts` :**
    
    Lo primero que vamos a realizar será definir las diferentes rutas que tendrá nuestra aplicación y los componentes asociados a dichas rutas:
    
    ```ts
    //app.routes.ts

    export const routes: Routes = [
        {path:'home', component:HomeComponent},
        {path:'login', component:LoginComponent},
        {path:'notfound', component:NotFoundComponent},
        {path:'',redirectTo:'/home',pathMatch:'full'},
        {path:'**',redirectTo:'/home',pathMatch:'full'}];
    ```
    
    En el archivo anterior hemos asociado las rutas /home y /login a los componentes HomeComponent y LoginComponent. Además, hemos aplicado una redireción para que cada vez que el usuario acceda a la ruta raiz del proyecto, es decir, a / , se le redireccione a /home. 
    
    Además, hemos configurado la página 404 de nuestra aplicación para que cada vez que el usuario acceda a una ruta no existente se cargue dicho componente. Para realizar esto, lo primero que hemos realizado a sido asociar el path /notfound al componente mediante `{path:'notfound', component:NotFoundComponent}` , y posteriormente, al final del arreglo de rutas (importante que se el último valor del arreglo), hemos indicado que todas aquellas rutas que coincidan con “**” sean redireccionadas a notfound.
    
2. **Configuración del controlador del componente app.component.ts**
    
    Para que el componente sea compatible con el Routing es necesario importar las siguientes clases dentro del decorador `@componente` . Esta configuración será necesaria realizarla en todos los componentes que vayan a inyectar algún otro componente hijo mediante routing. En nuestro caso solo realizaremos dicha configuración en el componente app.componente ya que será aquí donde se cargarán los diferentes componentes según la ruta seleccionada.
    

```ts
//app.component.ts

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [CommonModule, RouterOutlet, RouterLink, RouterLinkActive],
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
}
```

> [!NOTE]
> `RouterLinkActive` permite añadir clases CSS automáticamente al enlace que coincide con la ruta activa. Es especialmente útil en la barra de navegación para resaltar la opción del menú seleccionada:
> ```html
> <a routerLink="/tasks" routerLinkActive="active">Tasks</a>
> ```

1. **Configuración de la plantilla app.component.html**

Para que un hipervínculo use una ruta configurada en el routing de nuestra aplicación es necesario utilizar el atributo routerLink=”/ruta”, tal y como se muestra a continuación:

```
<div id="menu">
  <a routerLink="/home">Home</a> -
  <a routerLink="/profile">Profile</a>
</div>

<router-outlet />
```

Es importante que dicha plantilla cuente con la etiqueta `<router-outlet />` ya que será aquí dónde se inyecten los componentes asociados a la ruta en la que haga clic el usuario, por ejemplo, el componente `/home` o `/profile`, en el caso anterior.

---

## RETO 12.1: Configuración rutas simples de Planify

**Dificultad:** Media

### Objetivo
Configurar las rutas simples de Planify en `app.routes.ts` y enlazar las opciones del menú y los botones de la aplicación a sus rutas correspondientes.

### Conocimientos previos necesarios
- Configuración de rutas simples (sección 12.1)
- `routerLink` y `<router-outlet>` en plantillas

### Pasos sugeridos
1. Define las siguientes rutas en `app.routes.ts`:
   - `/home` → `HomeComponent`
   - `/tasks` → `TaskListComponent`
   - `/dashboard` → `DashboardComponent`
   - `/login` → `LoginComponent`
   - `/signin` → `SigninComponent`
   - `/new` → `TaskFormComponent`
2. Añade `<router-outlet />` en `app.component.html` entre el navbar y el footer.
3. Enlaza cada opción del menú del `NavbarComponent` a su ruta usando `routerLink`.
4. Configura los siguientes botones para que naveguen a su ruta:
   - `TaskListComponent` → botón "Crear tarea": `/new`
   - `StatsComponent` → botón "Nueva tarea": `/new`
   - `TaskFormComponent` → botón "Cancelar": `/tasks`
   - `HomeComponent` → botón "Comenzar": `/tasks` · botón "Iniciar sesión": `/login`
5. Añade una redirección por defecto: la ruta vacía `''` debe redirigir a `/home`.

### Resultado esperado
Al hacer clic en las opciones del menú y los botones de la aplicación, el componente correspondiente se carga en el `<router-outlet>` sin recargar la página.

### Ampliación (opcional)
Usa la directiva `routerLinkActive="active"` en el navbar para resaltar automáticamente el enlace de la ruta activa.

## 12.2. Configuración de rutas con parámetros.

Angular también permite que se pase algún parámetro en la ruta para que pueda ser recuperado desde el controlador y modificar la lógica del componente asociado a dicha ruta según el valor del parámetro recibido.

Por ejemplo, nuestra aplicación sobre gestión de tareas puede tener una ruta que sea la siguiente [http://localhost:4200/edit/323](http://localhost:4200/edit/323) que nos permita modificar una tarea en concreto, en este caso, la tareas con identificador 323. 

Para lograr esto, será necesario modificar el componente asociado a la ruta /task para capturar el valor del parámetro pasado y el archivo app.routes.ts para indicarle que dicha ruta recibirá un parámetro.

1. **Modificación del archivo app.routes.ts**

```ts
//app.routes.ts
export const routes: Routes = [
{path: "task/:id", component: TaskComponent}
];
```

En el código anterior hemos definido el path y mediante `:id` hemos indicado que el primer parámetro tendrá el identificador `id` 

Si necesitásemos pasarle a una ruta más de un parámetro es tan sencillo como seguir la estructura anterior. Por ejemplo: `"tasklist/:id1/:id2/id3"` .

1. **Acceso al parámetro desde el controlador:**

> [!WARNING]
> Los parámetros de ruta siempre se reciben como `string`, aunque sean números. Recuerda convertirlos con `Number()` o `parseInt()` antes de usarlos como identificadores numéricos.

Para que nuestro controlador pueda acceder al parámetro indicado en la ruta, debemos modificar nuestro constructor para que reciba un objeto `ActivatedRoute` quedando de la siguiente forma:

```ts
export class TaskformComponent implements OnInit{

  constructor(private route: ActivatedRoute) {}

  ngOnInit() {
    this.route.paramMap.subscribe(params => {
    var id = params.get('id');
    console.log(id);
    });
  }
}
```

Mediante el código anterior hemos obtenido una ruta con la que operaremos usando la implementación del ngOnInit (función que se ejecuta justo después de recibir todos los parámetros y antes de renderizar la plantilla). 

Dentro de ngOnInit() nos estamos suscribiendo a los parámetros de nuestra ruta, lo que nos permitirá reaccionar a cambios dinámicos si la ruta cambia sin necesidad de recargar la página.

---

## RETO 12.2: Configuración rutas con parámetros de Planify

**Dificultad:** Media

### Objetivo
Configurar la ruta de edición de tareas en Planify usando parámetros de ruta, y capturar el identificador de la tarea desde el controlador de `TaskFormComponent`.

### Conocimientos previos necesarios
- Rutas simples en Angular (sección 12.1)
- Configuración de rutas con parámetros (sección 12.2)
- `ActivatedRoute` y `paramMap`

### Pasos sugeridos
1. Añade la ruta `/edit/:id` → `TaskFormComponent` en `app.routes.ts`.
2. En el controlador de `TaskFormComponent`, inyecta `ActivatedRoute` en el constructor.
3. En `ngOnInit`, suscríbete a `this.route.paramMap` y extrae el parámetro `id`.
4. Muestra el identificador recibido en la plantilla dentro de un `<p>` o `<h2>`.
5. En `TaskResumeComponent`, enlaza el botón de editar para que navegue a `/edit/[task.id]` usando `routerLink`.

### Resultado esperado
Al hacer clic en el botón de editar de una tarea, la aplicación navega a `/edit/[id]` y el componente `TaskFormComponent` muestra el identificador de la tarea recibido por parámetro.

### Ampliación (opcional)
Usa el parámetro `id` para buscar la tarea en el array y mostrar todos sus datos en el formulario de edición, preparando el terreno para el reto de formularios reactivos (sección 15).

## 12.3. Rutas anidadas.

Las rutas anidadas nos permitirán organizar los componentes de nuestra aplicación de manera jerárquica, lo que nos facilitará la construcción de aplicaciones complejas. Se suelen utilizar cuando un componente tiene sus propias subrutas para cargar componentes hijos dentro del componente padre de manera dinámica.

Imaginemos que nuestra aplicación tiene un componente padre llamado DashboardComponent con las siguientes secciones: Estadísticas y Configuración. Para poder cargar dentro de dicho componente la sección específica en la que haga clic el usuario, se deben usar rutas anidadas.

Para llevar a cabo esto es necesario realizar la siguiente configuración:

1. **Configuración del archivo app.routes.ts:**

```ts
**#app.routes.ts**
export const routes: Routes = [
  {
    path: 'dashboard',
    component: DashboardComponent,
    children: [
      {
        path: 'stats',
        component: StatsComponent
      },
      {
        path: 'configuration',
        component: ConfigurationComponent
      }
    ]
  }
]
```

A la ruta del componente padre le hemos añadido dos rutas anidadas empleando la propiedad `children` el cual recibe un arreglo de rutas anidadas.

1. **Configuración del controlador del componente DashboardComponent:**

Será necesario importar en el decorador de nuestro componente los módulos de routing, tal y como hemos explicado en el ejemplo anterior:

```ts
  imports: [CommonModule, RouterOutlet, RouterLink],
```

1. **Configuración de la plantilla del componente DashboardComponent:**

```ts
<!-- dashboard.component.html -->
<h1>Dashboard</h1>
<nav>
  <a routerLink="stats">Estadísticas</a> |
  <a routerLink="settings">Configuración</a>
</nav>

<!-- Aquí se renderizarán los componentes hijos -->
<router-outlet></router-outlet>
```

---

## RETO 12.3: Configuración rutas anidadas en Planify

**Dificultad:** Media

### Objetivo
Configurar rutas anidadas dentro de `/dashboard` para que `DashboardComponent` muestre dinámicamente `ProfileComponent` o `StatsComponent` según la subruta activa.

### Conocimientos previos necesarios
- Rutas simples y con parámetros (sección 12.1 y 12.2)
- Rutas anidadas con `children` (sección 12.3)
- `<router-outlet>` en componentes intermedios

### Pasos sugeridos
1. En `app.routes.ts`, añade la ruta `/dashboard` con un array `children`:
   - `/dashboard/profile` → `ProfileComponent`
   - `/dashboard/stats` → `StatsComponent`
2. Importa `RouterOutlet` y `RouterLink` en `DashboardComponent`.
3. En la plantilla de `DashboardComponent`, añade dos enlaces de navegación (`routerLink="profile"` y `routerLink="stats"`) y el `<router-outlet>` donde se cargarán los hijos.
4. Verifica que al navegar a `/dashboard/profile` se muestra `ProfileComponent` y al navegar a `/dashboard/stats` se muestra `StatsComponent`.

### Resultado esperado
Al hacer clic en los enlaces del dashboard, el componente hijo correspondiente se carga dentro del layout del dashboard sin recargar la página:

![reto-rutas-anidadas1](https://raw.githubusercontent.com/josearodriguezdaw/angular-tutorial/refs/heads/main/readme-images/reto-rutas-anidadas1.png)

![reto-rutas-anidadas2](https://raw.githubusercontent.com/josearodriguezdaw/angular-tutorial/refs/heads/main/readme-images/reto-rutas-anidadas2.png)

### Ampliación (opcional)
Añade una redirección por defecto dentro del array `children` para que `/dashboard` redirija automáticamente a `/dashboard/stats`.


## 12.4. Redirección desde el controlador.

Para poder realizar una redirección a una ruta específica desde el controlador de un componente es necesario usar el servicio Router, el cual, proporciona un conjunto de métodos para navegar entre rutas.

Supongamos que tenemos un componente llamado LoginComponente que es el encargado de mostrar un formulario de inicio de sesión. En el caso de que el login del usuario sea correcto será necesario redirigir al usuario a la página principal. Para ello, realizaremos los siguientes pasos:

1. **Inyectar el servicio Router en la clase/controlador del componente LoginComponent:**

```
export class LoginComponent {

  constructor(private routerService:Router){}
}

```

1. **Usar servicio Router:**

```ts
export class LoginComponent {

  constructor(private routerService:Router){}

  login(){
    //TODO: Comprobamos que el login es correcto

    //Redirección sin parámetros
    this.routerService.navigate(['/home']);
  }
```

En el ejemplo anterior se realiza una redirección sin parámetros, pero también podría ser necesario redireccionar a una ruta usando algún parámetro. Para ello, debemos usar el servicio Router de la siguiente forma:

```ts
this.router.navigate(['/taskform', taskId]);
```

---

## RETO 12.4: Redirección desde el controlador en Planify

**Dificultad:** Media

### Objetivo
Implementar redirecciones programáticas desde el controlador en los componentes `LoginComponent` y `SigninComponent`, simulando el flujo de autenticación de Planify.

### Conocimientos previos necesarios
- Inyección de dependencias (sección 13.2)
- Redirección con el servicio `Router` (sección 12.4)

### Pasos sugeridos
1. En `LoginComponent`, inyecta el servicio `Router` en el constructor.
2. Implementa el método `onLogin()` y enlázalo al botón "Entrar" con `(click)`.
3. Dentro de `onLogin()`, simula una validación de credenciales hardcodeadas. Si son correctas, redirige a `/tasks` con `this.router.navigate(['/tasks'])`. Si no, muestra un mensaje de error en la plantilla.
4. En `SigninComponent`, repite el proceso: implementa `onSignin()` y, tras simular el registro, redirige a `/tasks`.
5. Verifica que la redirección funciona navegando manualmente al componente y pulsando el botón.

### Resultado esperado
Al pulsar "Entrar" en el login con las credenciales correctas, la aplicación navega automáticamente a `/tasks`. Al pulsar "Registrarse" en el registro, también navega a `/tasks`.

### Ampliación (opcional)
Guarda el email del usuario en una variable del servicio `AuthService` tras el login y muéstralo en el navbar como texto de bienvenida.


# 13. Servicios.

**En esta sección aprenderás a:**
- Crear servicios en Angular con `ng generate service`.
- Separar la lógica de negocio de los componentes.
- Inyectar un servicio en varios componentes mediante inyección de dependencias.

> [!NOTE]
> **Prerequisitos:** Asegúrate de tener el modelo `Task` creado (sección 6) y los componentes `TaskList` y `TaskForm` funcionando (secciones 5–10).

Un servicio es una clase en la que se implementarán todas la lógica de negocio de nuestra aplicación así como el acceso y envío de datos de una API. De esta forma los servicios nos permitirán compartir datos, lógica de negocio o funcionalidades entre diferentes componentes que se encuentren relacionados.

Pongamos un ejemplo tomando como referencia nuestra aplicación Planify, la cual cuenta con diferentes componentes relacionados con el listado, visualización y edición de una tarea. Toda la lógica de nuestra aplicación  relacionada con la gestión de las tareas (obtener las tareas del usuario de la base de datos, guardar una nueva tarea, editar una tarea, etc) la implementaremos en un servicio que será consumido por cada componente, según lo necesite. 

Los servicios cuentan con las siguientes características:

- Son reutilizables: pueden ser llamados desde distintos componentes de la aplicación.
- Son singleton: solo se crea una instancia del servicio para toda la aplicación, por lo que todos los componentes comparten la misma información.
- Centralización: toda la lógica estará en un solo lugar, si necesidad de ser repetida por los componentes.
- Pruebas: es más fácil probar un servicio a tener que probar la lógica de varios componentes.

## 13.1. Creación de un servicio.

Para generar un nuevo servicio usaremos Angular CLI, ejecutando el siguiente comando en la terminal de nuestro IDE:

```bash
ng generate service services/task
```

## **13.2. El decorador `@Injectable` e inyección de dependencias.**

El decorador `@Injectable` marca una clase como disponible para ser inyectada como dependencia en otros componentes o servicios. La propiedad `providedIn: 'root'` indica que Angular crea **una única instancia** del servicio para toda la aplicación (patrón Singleton).

> [!NOTE]
> Si conoces Spring (Java), el comportamiento es equivalente al de un bean anotado con `@Service` y `@Autowired`. Angular se encarga de crear el servicio y pasárselo a quien lo solicite — tú no lo instancias con `new`.

```ts
@Injectable({
  providedIn: 'root'  // Una sola instancia compartida por toda la app
})
export class TaskService { ... }
```

Para usar el servicio en un componente, decláralo como parámetro del constructor o inyéctalo con `inject()`:

```ts
// Opción 1: mediante constructor (estilo clásico)
constructor(private taskService: TaskService) {}

// Opción 2: mediante inject() (estilo moderno, Angular 14+)
taskService = inject(TaskService);
```

## **13.2.1. Implementar la lógica del servicio.**

Dentro de nuestro servicio podemos añadir diferentes funciones para gestionar toda la lógica relacionada con la gestión de tareas de nuestra aplicación:

```ts
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root'
})
export class TaskService {
  private tasks: Task[] = [];
  
  getTasks(): Task[] {
    //TODO: lógica para obtener el listado completo de tareas.
  }
  
  addTask(task: Task): void {
    //TODO: lógica para añadir una nueva tarea al listado.
  }
}
```

## 13.3. Usar un servicio desde un componente.

Una vez implementado el servicio este ya puede ser usado desde cualquier componente. Para ello, lo primero que debemos hacer es inyectar dicho servicio en el la clase del componente donde queremos usarlo. A continuación se muestra un ejemplo de cómo se inyectaría este servicio en el componente TaskList:

```ts
export class TaskListComponent implements OnInit {
  tasks: string[] = [];

  constructor(private taskService: TaskService) {} // Inyecta el servicio

  ngOnInit(): void {
    this.tasks = this.taskService.getTasks(); // Obtén las tareas del servicio
  }
}
```

Como se ha podido observar, para inyectar un servicio lo que hemos realizado ha sido pasárselo como parámetro en el constructor de nuestro componente.

## 13.4. La función `inject()`: patrón moderno de inyección de dependencias.

Angular 14+ introdujo la función `inject()` como alternativa al constructor para inyectar dependencias. En Angular 19 es el patrón preferido porque produce código más conciso y facilita la composición de lógica reutilizable.

```ts
import { Component, inject, OnInit } from '@angular/core';
import { TaskService } from '../services/task.service';
import { Router } from '@angular/router';

@Component({ ... })
export class TaskListComponent implements OnInit {

  // Patrón moderno con inject()
  private taskService = inject(TaskService);
  private router = inject(Router);

  ngOnInit() {
    console.log(this.taskService.getTasks());
  }
}
```

Comparado con el patrón tradicional de constructor:

```ts
// Patrón tradicional — sigue siendo válido
export class TaskListComponent {
  constructor(
    private taskService: TaskService,
    private router: Router
  ) {}
}
```

Ventajas de `inject()`:
- Código más limpio cuando se inyectan varios servicios
- Permite extraer lógica de inyección a funciones reutilizables fuera de clases
- Es la base de los **functional guards** y **functional interceptors** de Angular moderno

> [!WARNING]
> `inject()` solo puede llamarse en un **contexto de inyección activo**: al definir propiedades de clase o dentro del constructor. No funciona dentro de métodos como `ngOnInit()` o `ngOnChanges()`.

---

## RETO 13.1: Implementación del servicio TaskService

**Dificultad:** Alta

### Objetivo
Extraer toda la lógica de gestión de tareas a un servicio centralizado `TaskService`, de forma que los componentes `TaskList` y `TaskResume` dejen de manejar datos directamente y los deleguen al servicio.

### Conocimientos previos necesarios
- Creación de componentes (sección 5)
- Directivas estructurales y listados (sección 6)
- Creación de servicios con `@Injectable` (sección 13.1–13.2)

### Pasos sugeridos
1. Genera el servicio con `ng generate service services/task`.
2. Mueve el array `tareas` del componente `TaskList` al servicio `TaskService`.
3. Implementa en el servicio los métodos: `getTasks()`, `addTask(task)`, `deleteTask(id)`, `updatePriority(id, direction)`, `updateStatus(id)`.
4. Inyecta `TaskService` en el componente `TaskList` y reemplaza las referencias directas al array por llamadas al servicio.
5. Repite el proceso para `TaskResume`.

### Resultado esperado
Los componentes `TaskList` y `TaskResume` ya no declaran ni modifican el array de tareas directamente. Toda la lógica de datos reside en `TaskService`. La interfaz de usuario debe funcionar igual que antes.

### Ampliación (opcional)
Inyecta el mismo `TaskService` en el componente `TaskResume` y verifica que los cambios realizados desde `TaskList` (añadir, borrar) se reflejan automáticamente en `TaskResume`.

---

# 14. Signals.

**En esta sección aprenderás a:**
- Entender qué son los Signals y por qué Angular los introdujo.
- Crear y actualizar estado reactivo con `signal()`.
- Derivar valores calculados con `computed()`.
- Reaccionar a cambios con `effect()`.

> [!NOTE]
> Los Signals se introdujeron de forma estable en Angular 17 y son el modelo de reactividad recomendado en Angular 19. Son más eficientes que la detección de cambios clásica y su sintaxis es más explícita y predecible.

## 14.1. ¿Qué es un Signal?

Un **Signal** es un contenedor de un valor que notifica automáticamente a Angular cuando ese valor cambia, actualizando únicamente las partes de la vista que dependen de él.

La diferencia con una propiedad normal es que Angular no necesita revisar toda la aplicación para detectar el cambio — el Signal le avisa directamente.

```ts
// Propiedad normal (Angular tiene que "adivinar" cuándo cambió)
contador: number = 0;

// Signal (Angular sabe exactamente cuándo y dónde cambió)
contador = signal(0);
```

Para **leer** el valor de un signal, se invoca como una función:

```html
<!-- En la plantilla -->
<p>{{ contador() }}</p>
```

```ts
// En el controlador
console.log(this.contador()); // 0
```

## 14.2. Crear y modificar Signals.

```ts
import { signal } from '@angular/core';

export class ContadorComponent {
  // Crear un signal con valor inicial
  contador = signal(0);

  incrementar() {
    // set() reemplaza el valor completamente
    this.contador.set(this.contador() + 1);
  }

  incrementarConUpdate() {
    // update() recibe el valor anterior y devuelve el nuevo
    this.contador.update(valor => valor + 1);
  }

  reiniciar() {
    this.contador.set(0);
  }
}
```

```html
<p>Contador: {{ contador() }}</p>
<button (click)="incrementar()">+1</button>
<button (click)="reiniciar()">Reiniciar</button>
```

> [!TIP]
> Usa `update()` cuando el nuevo valor depende del anterior (como en un contador). Usa `set()` cuando el nuevo valor es independiente (como al limpiar un formulario).

## 14.3. `computed()`: valores calculados.

`computed()` crea un Signal cuyo valor se calcula automáticamente a partir de otros Signals. Se recalcula solo cuando alguno de sus Signals dependientes cambia.

```ts
import { signal, computed } from '@angular/core';

export class TasksComponent {
  tasks = signal<Task[]>([]);

  // Se recalcula automáticamente cuando 'tasks' cambia
  totalTasks = computed(() => this.tasks().length);

  completedTasks = computed(() =>
    this.tasks().filter(t => t.status === 'completed').length
  );

  pendingTasks = computed(() =>
    this.tasks().filter(t => t.status === 'pending').length
  );
}
```

```html
<p>Total: {{ totalTasks() }}</p>
<p>Completed: {{ completedTasks() }}</p>
<p>Pending: {{ pendingTasks() }}</p>
```

> [!IMPORTANT]
> Un `computed()` es de **solo lectura** — no puedes llamar a `.set()` ni `.update()` sobre él. Su valor solo cambia cuando cambian los signals de los que depende.

## 14.4. `effect()`: reaccionar a cambios.

`effect()` ejecuta una función cada vez que alguno de los Signals que usa dentro cambia. Es útil para efectos secundarios como guardar en `localStorage`, hacer logs, o sincronizar datos.

```ts
import { signal, effect } from '@angular/core';

export class TareasComponent {
  filtro = signal('todas');

  constructor() {
    // Se ejecuta cada vez que 'filtro' cambia
    effect(() => {
      console.log('Filtro cambiado a:', this.filtro());
    });
  }
}
```

> [!WARNING]
> No modifiques Signals dentro de un `effect()` — puede provocar bucles infinitos. Los `effect()` deben usarse solo para efectos secundarios (logs, localStorage, llamadas a APIs externas).

> [!IMPORTANT]
> `effect()` **debe crearse dentro del constructor** o como inicializador de una propiedad de clase, nunca dentro de `ngOnInit()`. Angular requiere un contexto de inyección activo para registrar el effect, y ese contexto solo existe durante la construcción del componente. Llamarlo fuera del constructor lanzará un error en tiempo de ejecución.
>
> ```ts
> // ✅ Correcto: dentro del constructor
> constructor() {
>   effect(() => console.log(this.filtro()));
> }
>
> // ❌ Incorrecto: dentro de ngOnInit()
> ngOnInit() {
>   effect(() => console.log(this.filtro())); // Error en runtime
> }
> ```

## 14.5. Signals en servicios.

Los Signals son especialmente potentes en servicios, porque permiten compartir estado reactivo entre componentes sin necesidad de Subjects de RxJS:

```ts
@Injectable({ providedIn: 'root' })
export class TaskService {
  private _tareas = signal<Task[]>([]);

  // Exponemos el signal como solo lectura para los componentes
  tareas = this._tareas.asReadonly();

  totalTareas = computed(() => this._tareas().length);

  addTask(tarea: Task) {
    this._tareas.update(lista => [...lista, tarea]);
  }

  deleteTask(id: string) {
    this._tareas.update(lista => lista.filter(t => t.id !== id));
  }
}
```

En el componente que consume el servicio:

```ts
export class TaskListComponent {
  taskService = inject(TaskService);
  // No hace falta ngOnInit ni suscripción
}
```

```html
@for (tarea of taskService.tareas(); track tarea.id) {
  <tr>...</tr>
}
<p>Total: {{ taskService.totalTareas() }}</p>
```

## 14.6. Optimización: `ChangeDetectionStrategy.OnPush`.

Por defecto, Angular comprueba si debe re-renderizar un componente ante cualquier evento del navegador (click, petición HTTP, timer…). Esto funciona bien, pero en componentes con listas largas o árboles de componentes complejos puede ser ineficiente.

`ChangeDetectionStrategy.OnPush` le indica a Angular que **solo re-renderice el componente** cuando:
- Una de sus propiedades `@Input()` / `input()` cambia por referencia.
- Un Signal del que depende cambia.
- El componente emite un evento manualmente.

```ts
import { Component, ChangeDetectionStrategy, input } from '@angular/core';
import { Task } from '../models/task.model';

@Component({
  selector: 'app-task-resume',
  templateUrl: './task-resume.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush  // ← añadir esto
})
export class TaskResumeComponent {
  task = input.required<Task>();
}
```

> [!TIP]
> `ChangeDetectionStrategy.OnPush` y Signals son la combinación ideal en Angular 19. Cuando el componente usa Signals (`signal()`, `computed()`), Angular detecta automáticamente los cambios sin necesidad de comprobaciones adicionales, lo que hace que `OnPush` sea prácticamente gratuito en rendimiento.

> [!NOTE]
> Si usas `@Input()` con `OnPush`, recuerda que Angular solo detecta cambios cuando la referencia del objeto cambia, no sus propiedades internas. Por eso los Signals encajan tan bien: cada `.set()` o `.update()` genera una nueva referencia y Angular lo detecta automáticamente.

## 14.7. Caso práctico: Servicio de notificaciones (Toast).

Una de las funcionalidades más comunes en aplicaciones web es mostrar mensajes de confirmación o error después de realizar una acción. Un **servicio de notificaciones Toast** es un ejemplo ideal de Signals en servicios: el servicio mantiene el estado de las notificaciones activas en un Signal y los componentes reaccionan automáticamente a sus cambios.

```bash
ng generate service services/toast
ng generate component components/toast
```

El servicio mantiene un Signal con la lista de notificaciones activas:

```ts
// toast.service.ts
export interface Toast {
  mensaje: string;
  tipo: 'success' | 'danger' | 'warning' | 'info';
  id: number;
}

@Injectable({ providedIn: 'root' })
export class ToastService {
  private _toasts = signal<Toast[]>([]);
  toasts = this._toasts.asReadonly();
  private nextId = 0;

  show(mensaje: string, tipo: Toast['tipo'] = 'info', duracion = 3000) {
    const id = this.nextId++;
    this._toasts.update(lista => [...lista, { mensaje, tipo, id }]);
    setTimeout(() => this.dismiss(id), duracion);
  }

  dismiss(id: number) {
    this._toasts.update(lista => lista.filter(t => t.id !== id));
  }
}
```

El componente `ToastComponent` se coloca en `app.component.html` (una sola vez) y muestra todos los toasts activos:

```html
<!-- toast.component.html -->
<div class="toast-container position-fixed bottom-0 end-0 p-3">
  @for (toast of toastService.toasts(); track toast.id) {
    <div class="toast show align-items-center text-bg-{{ toast.tipo }} border-0">
      <div class="d-flex">
        <div class="toast-body">{{ toast.mensaje }}</div>
        <button type="button" class="btn-close btn-close-white me-2 m-auto"
                (click)="toastService.dismiss(toast.id)"></button>
      </div>
    </div>
  }
</div>
```

Para mostrar una notificación desde cualquier servicio o componente basta con inyectar `ToastService` y llamar a `show()`:

```ts
// En TaskService, después de borrar una tarea:
this.toastService.show('Tarea eliminada correctamente', 'success');

// Después de un error:
this.toastService.show('Error al guardar la tarea', 'danger');
```

---

## RETO 14.1: Contador de tareas con Signals

**Dificultad:** Media

### Objetivo
Añadir en el componente `TaskList` un resumen estadístico de tareas usando Signals y `computed()`, que se actualice automáticamente al añadir, borrar o cambiar el estado de una tarea.

### Conocimientos previos necesarios
- Servicios e inyección de dependencias (sección 12)
- Signals: `signal()`, `computed()` (secciones 13.1–13.3)

### Pasos sugeridos
1. En `TaskService`, convierte el array `tasks` a un `signal<Task[]>([])`.
2. Adapta los métodos `addTask`, `deleteTask`, `updateStatus` y `updatePriority` para usar `update()` en lugar de modificar el array directamente.
3. Añade tres `computed()` en el servicio: `totalTasks`, `completedTasks` y `pendingTasks`.
4. En `tasklist.component.html`, añade una fila de resumen encima de la tabla que muestre los tres valores.
5. Verifica que el resumen se actualiza automáticamente al cambiar el status de una tarea o al borrarla.

### Resultado esperado
Encima de la tabla de tareas aparece un resumen con el total de tareas, cuántas están `completed` y cuántas están `pending`. Los valores se actualizan instantáneamente con cada acción del usuario.

### Ampliación (opcional)
Añade un `effect()` en el componente que guarde el listado de tareas en `localStorage` cada vez que cambie, y lo recupere al iniciar la aplicación.

---

---

## RETO 14.2: Filtros y ordenación de tareas con Signals

**Dificultad:** Alta

### Objetivo
Permitir al usuario filtrar y ordenar el listado de tareas en tiempo real usando Signals y `computed()`, sin modificar el array original en la base de datos.

### Conocimientos previos necesarios
- `signal()`, `computed()` (sección 14.1–14.3)
- Two-way binding con `[(ngModel)]` (sección 9)
- Property Binding (sección 10)

### Pasos sugeridos
1. En `TaskService`, añade dos signals: `filterStatus = signal<string>('all')` y `sortOrder = signal<'asc'|'desc'>('asc')`.
2. Añade un `computed()` llamado `filteredTasks` que aplique el filtro y la ordenación sobre el signal `tasks`:
   ```ts
   filteredTasks = computed(() => {
     let result = [...this.tasks()];
     if (this.filterStatus() !== 'all') {
       result = result.filter(t => t.status === this.filterStatus());
     }
     return result.sort((a, b) =>
       this.sortOrder() === 'asc'
         ? new Date(a.expirationDate).getTime() - new Date(b.expirationDate).getTime()
         : new Date(b.expirationDate).getTime() - new Date(a.expirationDate).getTime()
     );
   });
   ```
3. En la plantilla de `TaskList`, añade un `<select>` con `[(ngModel)]` enlazado a `filterStatus` con las opciones: `all`, `pending`, `in-progress`, `completed`.

> [!IMPORTANT]
> El `<select>` con `[(ngModel)]` requiere importar `FormsModule` en el componente `TaskListComponent`. Sin esta importación Angular lanzará un error en tiempo de compilación.
> ```ts
> imports: [CommonModule, FormsModule, ...]
> ```

4. Añade un botón que alterne `sortOrder` entre `'asc'` y `'desc'`.
5. Reemplaza `tasks()` por `filteredTasks()` en el `@for` de la plantilla.

### Resultado esperado
Al seleccionar un valor en el desplegable, la tabla se actualiza instantáneamente mostrando solo las tareas con ese status. Al hacer clic en el botón de ordenación, las tareas se reordenan por `expirationDate`.

### Ampliación (opcional)
Añade un segundo filtro por prioridad y combínalo con el filtro de estado (ambos activos al mismo tiempo).

---

---

## RETO 14.3: Dashboard de estadísticas de Planify

**Dificultad:** Alta

### Objetivo
Implementar el componente `StatsComponent` del dashboard mostrando estadísticas en tiempo real de las tareas del usuario usando `computed()`.

### Conocimientos previos necesarios
- `computed()` (sección 14.3)
- Signals en servicios (sección 14.5)
- Routing y rutas anidadas (sección 12.3)
- Pipes: `number` (sección 7)

### Pasos sugeridos
1. En `TaskService`, añade los siguientes `computed()`:
   - `totalTasks`: número total de tareas.
   - `completedTasks`: tareas con `status === 'completed'`.
   - `pendingTasks`: tareas con `status === 'pending'`.
   - `inProgressTasks`: tareas con `status === 'in-progress'`.
   - `completionPercentage`: `(completedTasks / totalTasks) * 100`, devuelve 0 si no hay tareas.
   - `overdueTasks`: tareas cuya `expirationDate` es anterior a hoy y `status !== 'completed'`.
2. En `StatsComponent`, inyecta `TaskService` y muestra las estadísticas usando Bootstrap cards.
3. Añade una barra de progreso Bootstrap que refleje `completionPercentage()`.
4. Muestra las tareas vencidas resaltadas en rojo con `ngClass`.

### Resultado esperado
El dashboard muestra tarjetas con: total de tareas, `completed`, `in-progress`, `pending` y vencidas. La barra de progreso avanza automáticamente conforme el usuario marca tareas como `completed`. Todos los valores se actualizan en tiempo real sin recargar la página.

### Ampliación (opcional)
Añade una tarjeta que muestre la tarea con `expirationDate` más próxima ("Next to expire") usando `computed()` con `.sort()` y `.find()`.

---

## RETO 14.4: Integrar notificaciones Toast en Planify

**Dificultad:** Alta

### Objetivo
Añadir feedback visual al usuario mostrando un Toast tras cada acción relevante de la aplicación: crear, editar y borrar tareas, así como en los errores.

### Conocimientos previos necesarios
- Servicios e inyección de dependencias (sección 14.1–14.3)
- Signals: `signal()`, `asReadonly()`, `update()` (sección 14.1–14.5)
- Caso práctico Toast (sección 14.7)

### Pasos sugeridos
1. Genera `ToastService` y `ToastComponent` con los comandos indicados arriba.
2. Implementa el servicio con un `signal<Toast[]>` y los métodos `show()` y `dismiss()`.
3. Implementa la plantilla de `ToastComponent` usando `@for` sobre `toastService.toasts()`.
4. Añade `<app-toast>` en `app.component.html`.
5. Inyecta `ToastService` en `TaskService` y llama a `show()` tras cada operación exitosa y en los `.catch()` de errores.

### Resultado esperado
Al crear, editar o borrar una tarea, aparece un mensaje de confirmación en la esquina inferior derecha que desaparece automáticamente a los 3 segundos. Si ocurre un error de Firebase, se muestra un toast rojo con el mensaje de error.

### Ampliación (opcional)
Añade una animación de entrada/salida al toast usando las clases de Bootstrap `fade` y `show`, o mediante una transición CSS.

---

# 15. Formularios basados en plantillas.

Los formularios basados en plantillas o Template-driven Forms son una manera declarativa de crear formularios HTML vinculados a los datos (data binding). Son declarativos porque la mayoría de la lógica del formulario se configura directamente en la plantilla HTML.

Este enfoque se suele emplear en formularios sencillos donde no es necesario implementar mucha lógica en el controlador.

Para poder hacer uso de este tipo de formularios es necesario importar el módulo `FormsModule` en el controlador del componente donde será implementado.

El objetivo de este tipo de formularios es crear un enlace bidireccional entre las propiedades del controlador y los campos del formulario, de tal forma que cuando se modifique un dato en el formulario se actualice el valor en el controlador y viceversa. Para pode realizar dicho enlace se usará la directiva `[(ngModel)]` . Un ejemplo básico sería el siguiente:

Vamos a crear en el controlador un objeto usuario con tres propiedades:

```ts
import { Component } from '@angular/core';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-form',
  standalone: true,
  imports: [FormsModule],
  templateUrl: './form.component.html',
  styleUrl: './form.component.css'
})
export class FormComponent {

  usuario = {
    nombre : '',
    apellidos: '',
    edad: ''
  }
}
```

En la plantilla vamos un formulario con tres campos, dos de texto y uno numérico y los vamos a enlazar de manera bidireccional con las propiedades del controlador usando la directiva `[(ngModel)]` . Además, añadiremos la interpolación de las propiedades del controlador para ver cómo cambian.

```html
<form>
    <input type="text" [(ngModel)]="usuario.nombre" name="nombre" placeholder="Indique el nombre del usuario"/>
    <input type="text" [(ngModel)]="usuario.apellidos" name="apellidos" placeholder="Indique los apellidos del usuario"/>
    <input type="number" [(ngModel)]="usuario.edad" name="edad" placeholder="Indique la edad del usuario"/>
    <input type="submit" >
</form>

<p>{{usuario.nombre}}</p>
<p>{{usuario.apellidos}}</p>
<p>{{usuario.edad}}</p>
```

Si implementamos dicho código podemos observar cómo cuando cambiamos el valor de los inputs se actualiza el valor del controlador y se muestra por pantalla el valor actualizado.

---

## RETO 15.1: Formulario de inicio de sesión

**Dificultad:** Media

### Objetivo
Implementar un formulario basado en plantillas en el componente `LoginComponent` que capture las credenciales del usuario y las valide antes de redirigir a la ruta `/tasks`.

### Conocimientos previos necesarios
- Two-Way Data Binding con `[(ngModel)]` (sección 9)
- Formularios basados en plantillas con `FormsModule` (sección 14)

### Pasos sugeridos
1. Importa `FormsModule` en el controlador de `LoginComponent`.
2. Declara en el controlador las propiedades `email: string = ''` y `password: string = ''`.
3. Añade en la plantilla un `<form>` con dos campos `<input>` vinculados con `[(ngModel)]`: uno de tipo `email` y otro de tipo `password`.
4. Añade un botón de tipo `submit` y enlaza el evento `(ngSubmit)` del formulario a un método `onLogin()`.
5. En `onLogin()`, verifica que los campos no estén vacíos. Por ahora, usa credenciales hardcodeadas (p. ej. `admin@planify.com` / `1234`) para simular la validación.
6. Si las credenciales son correctas, redirige al usuario a `/tasks` con `Router.navigate`.
7. Si son incorrectas, muestra un mensaje de error en la vista.

### Resultado esperado
Al introducir las credenciales correctas y hacer clic en "Iniciar sesión", el usuario es redirigido a la ruta `/tasks`. Con credenciales incorrectas, se muestra un aviso de error.

> [!NOTE]
> En la sección 16 (Firebase) reemplazaremos la validación hardcodeada por autenticación real. Por ahora el objetivo es practicar la captura de datos del formulario.

### Ampliación (opcional)
Añade validación de formato de email en la plantilla usando el atributo `required` y `type="email"`, y muestra el botón deshabilitado si el formulario no es válido.

# 16. Formularios reactivos.

**En esta sección aprenderás a:**
- Crear formularios con `FormGroup` y `FormControl` desde el controlador.
- Añadir validaciones síncronas con `Validators` y asíncronas personalizadas.
- Precargar datos en un formulario para edición.

> [!NOTE]
> **Prerequisitos:** Haber completado la sección 14 (formularios basados en plantillas). Los formularios reactivos son más complejos pero ofrecen mayor control sobre validaciones y estado del formulario.

Los formularios reactivos o Reactive Forms nos permitirán crear formularios dinámicos y complejos utilizando el enfoque de la programación reactiva, la cual se basa en gestionar estos formularios desde el controlador donde se declarará el modelo del formulario como un grupo de controles. 

Este tipo de formularios es ideal cuando se quiere un mayor control sobre la lógica del formulario, las validaciones y los datos.


A continuación veremos cómo implementar un formulario reactivo en nuestro proyecto Planify. Concretamente, implementaremos el formulario de registro. Para ello, debemos incluir el siguiente fragmento de código HTML en la plantilla del componente SinginComponent.

```html
<!--signin.component.html-->

<div class="container py-5">
    <div class="row justify-content-center">
        <div class="col-12 col-sm-10 col-md-8 col-lg-8">
            <div class="card shadow-sm">
                <div class="card-body p-4">
                    <h3 class="card-title text-center mb-3">Create a Planify Account</h3>
                    <form>
                        <div class="mb-2 mt-2">
                            <input class="form-control"  placeholder="Username" />
                        </div>
                        <div class="row mt-2 g-2">
                            <div class="col-12 col-md-6 mb-2">
                                <input class="form-control" placeholder="First Name" />
                            </div>
                            <div class="col-12 col-md-6 mb-2">
                                <input class="form-control"placeholder="Last Name" />
                            </div>
                        </div>
                        <div class="mb-2 mt-2">
                            <input class="form-control" placeholder="Email" />
                        </div>
                        <div class="row mt-2 g-2">
                            <div class="col-12 col-md-6 mb-3">
                                <input class="form-control" type="password"
                                    placeholder="Password" />
                            </div>
                            <div class="col-12 col-md-6 mb-3">
                                <input class="form-control" type="password"
                                    placeholder="Confirm Password" />
                            </div>
                        </div>
                        <button class="btn btn-success w-100" type="submit">Sign In</button>
                    </form>
                </div>
            </div>
        </div>
    </div>
</div>
```

Nuestro componente deberá tener hasta el momento el siguiente aspecto:
![singin-planify](https://raw.githubusercontent.com/josearodriguezdaw/angular-tutorial/refs/heads/main/readme-images/singin-planify.png)



## 16.1 Configuración de la clase del componente.
Una vez creado el formulario con HTML, lo siguiente que debemos hacer es crear un objeto en la clase del componente que será el encargado de representar al formulario y con el cual interactuaremos posteriormente. 

Lo primero de todo es importar las siguientes clases en los `imports` de `@Component`: `CommonModule,FormsModule, ReactiveFormsModule`

```ts
//signin.component.ts

@Component({
  selector: 'app-singin',
  imports: [CommonModule,FormsModule, ReactiveFormsModule],
  templateUrl: './singin.component.html',
  styleUrl: './singin.component.css'
})
```
Lo siguiente que realizaremos será definir una propiedad llamada `registerForm` que inicializaremos en el constuctor de nuestro componente y que será el encargado de representar a nuestro formulario de HMTL.

```ts
//signin.component.ts

export class SinginComponent {
registerForm:FormGroup;

constructor (formBuilder:FormBuilder){
  this.registerForm = formBuilder.group({
    'username': ['', [Validators.required,Validators.minLength(10)]],
    'firstName': ['', [Validators.required]],
    'lastName': ['', [Validators.required]],
    'email': ['', [Validators.required,Validators.email]],
    'password': ['', [Validators.required]],
    'confirmPassword': ['', [Validators.required]]
  });
 }
}

```
Vamos a detenernos en analizar el código anterior y a explicar cada uno de los pasos seguidos:

1. Se ha modificado el constructor del componente y se le ha pasado un  parámetro llamado `formBuilder` que es un objeto de tipo `FormBuilder`.

2. Se ha inicializado la propiedad `registerForm`. Para ello, hemos usado el método `group`. En este método hemos creado un objeto donde hemos incluido cada uno de los campos que tendrá nuestro formulario. Para ello, se debe seguir la siguiente estructura:

```json
{
  'id_campo_formulario1': ['valor_inicial',[Validaciones]],
  'id_campo_formulario2': ['valor_inicial',[Validaciones]],
  ...
}
```

Algunas de las validaciones que nos proporciona la clase `Validators` son:

- **`required`**: Campos obligatorios.
- **`min` y `max`**: Validar rango numérico.
- **`minLength` y `maxLength`**: Limitar el número de caracteres.
- **`email`**: Validar formato de email.
- **`pattern`**: Validar expresiones regulares personalizadas.
- **`compose` y `composeAsync`**: Combinar validaciones.



## 16.2. Configuración de la plantilla del componente.

Una vez que hemos declarado e inicializado el objeto que va a representar a nuestro formulario en la clase del constructor es el momento de vincular dicho objeto con la planitlla usando `Property Binding` en las siguientes etiquetas HTML:

1. En la etiqueta `form` se incluirá lo siguiente: `[formGroup]="registerForm"`. De esta forma estamos vinculando el formulario a la propiedad `registerForm` inicializada anteriormente.

2. En cada uno de los campos del formulario donde el usuario introducirá información se incluirá lo siguiente `formControlName="id_campo"`, siendo necesario reemplazar `id_campo` por el identificador de cada uno de los campos que hemos definidos en la propiedad `registerForm`. De esta forma estamos vinculando los campos del formulario HTML con los del objeto de la clase del componente `registerForm`.

Una de las características que tienen los formularios reactivos es que de forma automática validarán los datos introducidos por los usuarios. Una configuración común es deshabilitar el botón de registro si los datos introducidos en los campos no cumple con alguna validación. Para ello mediante `Property Binding` mostaremos el atributo `disabled` si los datos del formulario no son válidos:

```html
<button class="btn btn-success w-100" type="submit" [disabled]="registerForm.invalid">Sign In</button>
```

El objeto ``registerForm`` tiene una propiedad llamada ``invalid`` que devolverá un booleano cuyo valor variará según si los datos introducidos en el formulario son o no válidos 

El código HTML resultante es el siguiente:


```html
<!--signin.component.html-->

<div class="container py-5">
    <div class="row justify-content-center">
        <div class="col-12 col-sm-10 col-md-8 col-lg-8">
            <div class="card shadow-sm">
                <div class="card-body p-4">
                    <h3 class="card-title text-center mb-3">Create a Planify Account</h3>
                    <form [formGroup]="registerForm">
                        <div class="mb-2 mt-2">
                            <input class="form-control" formControlName="username" placeholder="Username" />
                        </div>
                        <div class="row mt-2 g-2">
                            <div class="col-12 col-md-6 mb-2">
                                <input class="form-control" formControlName="firstName" placeholder="First Name" />
                            </div>
                            <div class="col-12 col-md-6 mb-2">
                                <input class="form-control" formControlName="lastName" placeholder="Last Name" />
                            </div>
                        </div>
                        <div class="mb-2 mt-2">
                            <input class="form-control" formControlName="email" placeholder="Email" />
                        </div>
                        <div class="row mt-2 g-2">
                            <div class="col-12 col-md-6 mb-3">
                                <input class="form-control" formControlName="password" type="password"
                                    placeholder="Password" />
                            </div>
                            <div class="col-12 col-md-6 mb-3">
                                <input class="form-control" formControlName="confirmPassword" type="password"
                                    placeholder="Confirm Password" />
                            </div>
                        </div>
                        <button class="btn btn-success w-100" type="submit" [disabled]="registerForm.invalid">Sign In</button>
                    </form>
                </div>
            </div>
        </div>
    </div>
</div>
```

## 16.3. Validaciones personalizadas:

Como hemos estudiado en los apartados anteriores, podemos validar los campos de un formulario usando las validaciones proporcionadas por la clase `Validators` , pero además, también podemos realizar la implementación de validaciones personalizadas, cómo, por ejemplo, una validación para verificar que el DNI de un usuario cumple con el formato y letra correcta.

### 16.3.1 Validaciones a un campo.

Para poder implementar una nueva validación es necesario implementar una función que devuelva un objeto con errores o  con un `null` si la validación es exitosa. Dicha función la implementaremos en un archivo diferente llamada `signin.validator.ts` que ubicaremos en el contenedor `validations` dentro de `src/app`. La estructura que debe tener la función de validación es la siguiente

```ts
//signin.validator.ts
import { AbstractControl, ValidationErrors, ValidatorFn } from '@angular/forms';

//Ejemplo estructura función
export function customValidator(control: AbstractControl): ValidationErrors | null {

  let valorCampo = control.value
  const isValid = true /* condición para validar el valor */;
  return isValid ? null : { customErrorKey: true }; // Error si no es válido

}
```
La función de validación anterior recibirá un parámetro `control` de tipo `AbstractControl` que representa el campo del formulario dónde estamos usando dicha validación. Dentro de dicha función se obtendrá el valor del campo mediante un `control.value` y se realizarán las comprobaciones necesarias. Si la validación es correcta, es decir, no hay errores, se devolverá null, de lo contrario, se devolverá un objeto con los errores producidos. Dicho objeto tendrá la siguiente estructura: `{nombreError1:true, nombreError2:true}` 

A continuación se muestra un ejemplo de una función para realizar la validación del campo `password` del formulario de registro. Con esta función se está comprobando si la contraseña contiene una letra mayúscula y un número:

```ts
//signin.validation.ts

export function strongPasswordValidator(control: AbstractControl): ValidationErrors | null {
  
    const value = control.value;

    if (!value) {
      // Si el campo está vacío, dejamos que el validador muestre el error
      return null;
    }

    const hasUpperCase = /[A-Z]+/.test(value);
    const hasNumeric = /[0-9]+/.test(value);

    // Si falta la mayúscula o el número, devolvemos el error
    const passwordValid = hasUpperCase && hasNumeric;

    return passwordValid ? null : { weakPassword: true };
}
```

Para poder usar dichas validaciones personalizadas en el controlador, tendremos que modificar la definición de nuestro FormGroup:

```ts
//signin.component.ts
  this.registerForm = formBuilder.group({
    'username': ['', [Validators.required,Validators.minLength(10)]],
    'firstName': ['', [Validators.required]],
    'lastName': ['', [Validators.required]],
    'email': ['', [Validators.required,Validators.email]],
    'password': ['', [Validators.required,strongPasswordValidator]],
    'confirmPassword': ['', [Validators.required]]
  });
```

### 16.3.2 Validaciones a un campo con parámetros.
En ocasiones es necesario pasarle datos a la función de validación personalizada para modificar su comportamiento. Por ejemplo, un longitud mínima o una lista de palabras prohibidas.

Para ello, la función de validación tendrá una estructura un poco diferente al anterior caso:

```ts
//login.validator.ts
export function restrictedWordsValidator(words: string[]): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    const isRestricted = words.includes(control.value?.toLowerCase());
    return isRestricted ? { restrictedWord: true } : null;
  };
}
```

Para usar esta validación será necesario llamarla de la siguiente forma en la clase del componente:

```ts
//signin.component.ts
  this.registerForm = formBuilder.group({
    'username': ['', [Validators.required,Validators.minLength(10),restrictedWordsValidator(['admin','superadmin'])]],
    'firstName': ['', [Validators.required]],
    'lastName': ['', [Validators.required]],
    'email': ['', [Validators.required,Validators.email]],
    'password': ['', [Validators.required]],
    'confirmPassword': ['', [Validators.required]]
  },{ validators: matchPasswordValidator}
  );
```

### 16.3.3 Validaciones a nivel de grupo.
En el punto anterior hemos visto cómo aplicarle una validación personalizada a un campo concreto, pero, también puede darse el caso de querer aplicar una validación a dos campos al mismo tiempo, por ejemplo a dos campos llamados `password` y `confirmPassword`. Lo interesante sería aplicar una validación personalizada para validar que ambos campos contienen la misma contraseña. A continuación se muestra un ejemplo:

```ts
//signin.validator.ts
export function matchPasswordValidator(control: AbstractControl): ValidationErrors | null {
    
  // 1. Obtenemos el valor del campo campo "confirmPassword" (que es el 'control' actual)
    const confirmValue = control.value;

    // 2. Subimos al padre (el FormGroup) para buscar el otro campo
    // Es importante verificar si existe el parent para evitar errores al inicio
    const formGroup = control.parent; 
    
    if (!formGroup) {
      return null; // Aún no está listo el formulario
    }

    const passwordControl = formGroup.get('password'); // Buscamos al hermano
    const passwordValue = passwordControl?.value;

    // 3. Comparamos
    if (!passwordValue || !confirmValue) {
        return null; // Dejamos que el 'required' haga su trabajo si están vacíos
    }

    return passwordValue === confirmValue ? null : { mismatch: true };
}
```

Añadimos la función de validación sobre el campo `confirmPassword`:

```ts

  this.registerForm = formBuilder.group({
    'username': ['', [Validators.required,Validators.minLength(10),restrictedWordsValidator(['admin','superadmin'])]],
    'firstName': ['', [Validators.required]],
    'lastName': ['', [Validators.required]],
    'email': ['', [Validators.required,Validators.email]],
    'password': ['', [Validators.required]],
    'confirmPassword': ['', [Validators.required,matchPasswordValidator]]
  }
  );
```

## 16.4. Visualización de validaciones con Bootstrap en la plantilla.

Una vez que hemos realizado las validaciones en el controlador, vamos a ver cómo configurar la plantilla de nuestro proyecto para que tenga un estilo visual parecido al de la siguiente imagen:

![Bootstrap Form Validators](https://raw.githubusercontent.com/josearodriguezdaw/angular-tutorial/refs/heads/main/readme-images/bootstrap-form.png)

Para lograr esto, debemos controlar lo siguiente:

1. Se le deberá añadir a los campos del formulario la clase `is-valid` o `is-invalid` para que muestren el tick verde [**✅**](https://emojipedia.org/es/bot%C3%B3n-de-marca-de-verificaci%C3%B3n) o en rojos con el símbolo de exclamación **❗**. Para lograr esto, usaremos la directiva vista en el apartado anterior `[ngClass]` . Por ejemplo:
    ```html
    <input type="text" class="form-control" id="username" 
    [ngClass]="{'is-valid': this.registerForm.get('username')?.valid,'is-invalid':this.registerForm.get('username')?.invalid}" />
    ```
El problema que tiene lo realizado en el fragmento de código anterior es que en cuanto el usuario entre al formulario de creación se mostrarán todos los errores. Una mejora que se puede aplicar es que únicamente se muestren los errores si el usuario ha interactuado con el campo. De esta forma evitaremos que por defecto en el formulario aparezcan todos los errores. Para ello, será necesario añadir la siguiente conción: `registerForm.get('username')?.touched`. El código quedaría así:
   
    ```html
    <input type="text" class="form-control" id="username" 
    [ngClass]="{'is-valid': this.registerForm.get('username')?.valid && this.registerForm.get('username')?.touched,'is-invalid':this.registerForm.get('username')?.invalid && this.registerForm.get('username')?.touched }" />
   
    ```


- Para mostrar los textos con la información sobre los errores debajo de cada campo usaremos un divisor que tendrá la clase `valid-feedback` o `invalid-feedback` para mostrar el texto en color verde o rojo, respectivamente. Dentro de este divisor usaremos la etiqueta <small> para mostrar los errores específicos:

```html
 <div class="invalid-feedback">
   <small> Please choose a username.</small>
 </div>
```

- Será necesario implementar en nuestra plantilla toda la lógica para poder controlar qué mensaje de error se mostrará en cada momento. Para ello, usaremos la directiva `*ngIf` para mostrar un mensaje de error concreto:

> [!IMPORTANT]
> La directiva `*ngIf` requiere importar `CommonModule` en el componente. Los componentes **standalone** (por defecto en Angular 19) no lo incluyen automáticamente. Añádelo al array `imports` del decorador:
> ```ts
> imports: [CommonModule, FormsModule, ReactiveFormsModule]
> ```
> Alternativamente, puedes usar la nueva sintaxis `@if` (Angular 17+) que no requiere ninguna importación adicional.

```html
<div class="invalid-feedback">
 <small *ngIf="registerForm.get('username')?.errors?.['required']"> Please choose a username.</small>
</div>
```

El HTML de nuestro componente Signin quedará así:

```html
<div class="container py-5">
    <div class="row justify-content-center">
        <div class="col-12 col-sm-10 col-md-8 col-lg-8">
            <div class="card shadow-sm">
                <div class="card-body p-4">
                    <h3 class="card-title text-center mb-3">Create a Planify Account</h3>
                    <form [formGroup]="registerForm">
                        <div class="mb-2 mt-2">
                            <input class="form-control" formControlName="username" placeholder="Username"
                                [ngClass]="{'is-valid': this.registerForm.get('username')?.valid && this.registerForm.get('username')?.touched,'is-invalid':this.registerForm.get('username')?.invalid && this.registerForm.get('username')?.touched }" />
                            <div class="invalid-feedback">
                                <small *ngIf="registerForm.get('username')?.errors?.['required']"> Please enter a username.</small>
                            </div>
                        </div>
                        <div class="row mt-2 g-2">
                            <div class="col-12 col-md-6 mb-2">
                                <input class="form-control" formControlName="firstName" placeholder="First Name"
                                    [ngClass]="{'is-valid': this.registerForm.get('firstName')?.valid && this.registerForm.get('firstName')?.touched,'is-invalid':this.registerForm.get('firstName')?.invalid && this.registerForm.get('firstName')?.touched }" />
                                <div class="invalid-feedback">
                                    <small *ngIf="registerForm.get('firstName')?.errors?.['required']"> Please enter a first name</small>
                                </div>
                            </div>
                            <div class="col-12 col-md-6 mb-2">
                                <input class="form-control" formControlName="lastName" placeholder="Last Name"
                                    [ngClass]="{'is-valid': this.registerForm.get('lastName')?.valid && this.registerForm.get('lastName')?.touched,'is-invalid':this.registerForm.get('lastName')?.invalid && this.registerForm.get('lastName')?.touched }" />
                                <div class="invalid-feedback">
                                    <small *ngIf="registerForm.get('lastName')?.errors?.['required']"> Please enter a last name</small>
                                </div>
                            </div>
                        </div>
                        <div class="mb-2 mt-2">
                            <input class="form-control" formControlName="email" placeholder="Email"
                                [ngClass]="{'is-valid': this.registerForm.get('email')?.valid && this.registerForm.get('email')?.touched,'is-invalid':this.registerForm.get('email')?.invalid && this.registerForm.get('email')?.touched }" />
                            <div class="invalid-feedback">
                                <small *ngIf="registerForm.get('email')?.errors?.['required']"> Please enter a valid email.</small>
                            </div>
                        </div>
                        <div class="row mt-2 g-2">
                            <div class="col-12 col-md-6 mb-3">
                                <input class="form-control" formControlName="password" type="password"
                                    placeholder="Password"
                                    [ngClass]="{'is-valid': this.registerForm.get('password')?.valid && this.registerForm.get('password')?.touched,'is-invalid':this.registerForm.get('password')?.invalid && this.registerForm.get('password')?.touched }" />
                                <div class="invalid-feedback">
                                    <small *ngIf="registerForm.get('password')?.errors?.['required']"> Please enter a password.</small>
                                </div>
                            </div>
                            <div class="col-12 col-md-6 mb-3">
                                <input class="form-control" formControlName="confirmPassword" type="password"
                                    placeholder="Confirm Password"
                                    [ngClass]="{'is-valid': this.registerForm.get('confirmPassword')?.valid && this.registerForm.get('confirmPassword')?.touched,'is-invalid':this.registerForm.get('confirmPassword')?.invalid && this.registerForm.get('confirmPassword')?.touched }" />
                                <div class="invalid-feedback">
                                    <small *ngIf="registerForm.get('confirmPassword')?.errors?.['required']">Please confirm your password</small>
                                </div>
                            </div>
                        </div>
                        <button class="btn btn-success w-100" type="submit" [disabled]="registerForm.invalid">Sign
                            In</button>
                    </form>
                </div>
            </div>
        </div>
    </div>
</div>
```

## 16.5. Implementación del método `onSubmit`.

Una vez que el campo ha sido validado y el botón `Guardar` se ha habilitado es el momento de obtener la información desde el controlador y procesar la información del formulario para su posterior guardado en base de datos. 

Para poder realizar el envío de los datos al controlador es fundamental que el formulario de la plantilla se haya capturado el evento submit de la siguiente forma: `(ngSubmit)="onSubmit()"`. Además, debe existir dentro del formulario un botón de tipo `submit` que será el que desencadene el evento: `<button type="submit" [disabled]="registroForm.invalid">Registrarse</button>`.

Cuando el usuario pulse el botón `Registrarse` se realizará una llamada al método `onSubmit()` definido en el controlador. Desde este método podremos acceder a los valores del formulario de la siguiente forma:

```ts
  onSubmit(){
    // Comprobamos que el formulario sea válido
    if(this.registerForm.valid){
        let name = this.taskForm.get('name')?.value;
        let surname = this.taskForm.get('surname')?.value;
        let email = this.taskForm.get('email')?.value;
        let password = this.taskForm.get('password')?.value;
        let confirmPassword = this.taskForm.get('confirmPassword')?.value;
        
        //Operamos con los datos obtenidos
    }
  }
```
En el código anterior se puede observar cómo se puede acceder a los valores de cada uno de los campos del formulario reactivo `registerForm` que ha sido definido. Una vez que se han obtenido todos los valores del formulario se pueden operar con ellos.


Para ello, será necesario configurar el formulario de nuestra plant en la etiqueta del formulario el siguiente evento

## 16.6. Carga de datos en un formulario reactivo.

En ocasiones es necesario realizar la precarga de los datos de un formulario, por ejemplo, cuando se está editando una de las tareas. En el momento que el usuario acceda al formulario es necesario que este se encuentre relleno con los datos de la tarea que desea editar. 

![task-editing](https://raw.githubusercontent.com/joseprofeinformatica/angular-tutorial/refs/heads/main/readme-images/task-editing.png)

En la anterior ilustración se puede observar como se está editando la tarea con identificador `1` y cómo los campos del formulario se han rellenado con los datos de dicha tarea.

Para inicializar un formulario es necesario que nuestro controlador implemente la interfaz `OnInit` y dentro del método de la interfaz se realizará lo siguiente:
```ts
  ngOnInit(): void {
    //1. Obtención del identificador pasado por parámetro
    this.route.paramMap.subscribe((params) => {
      const id = params.get('id');
      if (id) {
        // 2. Obtener la tarea del servicio a partir del id
        const task = this.taskService.getTaskById(id);

        // 3. Verificar que la tarea existe y precargar el formulario
        if (task) {
          //4. Se precarga el formulario con los datos de la tarea usando patchValue
          this.taskForm.patchValue({
            title: task.title,
            description: task.description,
            priority: task.priority,
            status: task.status,
            expirationDate: task.expirationDate
          });
        }
      }
    });
  }
```

> [!WARNING]
> Usa siempre `patchValue()` para precargar datos en un formulario reactivo, **nunca `setValue()`**. La diferencia es importante:
> - `setValue()` exige que el objeto tenga **exactamente** los mismos campos que el `FormGroup`. Si falta cualquier campo lanza un error en tiempo de ejecución.
> - `patchValue()` acepta objetos **parciales**: solo actualiza los campos que recibe e ignora el resto.
>
> En la edición de tareas es especialmente relevante porque normalmente no se editan todos los campos a la vez (por ejemplo, el `id` no es editable).

En el código anterior se ha mostrado cómo precargar un formulario con los datos de una tarea existente. Los campos del objeto pasado a `patchValue()` deben coincidir con las claves del `FormGroup` y con los nombres de la interfaz `Task`.


---

## RETO 16.1: Creación y edición de tareas

**Dificultad:** Alta

### Objetivo
Implementar el formulario reactivo del componente `TaskFormComponent` para crear nuevas tareas y editar las existentes, con validaciones estándar y personalizadas.

### Conocimientos previos necesarios
- Formularios reactivos con `FormGroup` y `FormControl` (sección 16.1 y 16.2)
- Validaciones estándar con `Validators` (sección 16.2)
- Validaciones personalizadas (sección 16.3)
- Precarga de datos con `patchValue()` (sección 16.6)
- Rutas con parámetros y `ActivatedRoute` (sección 12.2)

### Pasos sugeridos
1. Maqueta el formulario HTML con Bootstrap para los campos: título, descripción, prioridad, estado y fecha de expiración. El formulario debe tener el siguiente aspecto:
   ![new-task-form](https://raw.githubusercontent.com/joseprofeinformatica/angular-tutorial/refs/heads/main/readme-images/new-task-form.png)
2. Convierte el formulario HTML en un formulario reactivo creando un `FormGroup` en el controlador con los `FormControl` correspondientes.
3. Añade las siguientes validaciones estándar:
   - `title`: requerido, máximo 50 caracteres.
   - `description`: requerido, máximo 250 caracteres.
   - `priority`, `status`, `expirationDate`: requeridos.
4. Añade las siguientes validaciones personalizadas:
   - `priority`: debe ser un valor válido (`'low'`, `'medium'`, `'high'`).
   - `status`: debe ser un valor válido (`'pending'`, `'in-progress'`, `'completed'`).
   - `expirationDate`: debe ser una fecha posterior a hoy.
5. Muestra los errores de validación en la plantilla debajo de cada campo usando `@if` y las propiedades `touched` e `invalid` del control.
6. En `ngOnSubmit()`: si el formulario es válido y no se recibe `id` por parámetro, crea una nueva tarea y redirige a `/tasks`. Si se recibe `id`, actualiza la tarea existente y redirige a `/tasks`.
7. En `ngOnInit()`, si se recibe un `id` por parámetro de ruta, busca la tarea en el servicio y precarga el formulario con `patchValue()`.

### Resultado esperado
El formulario permite crear nuevas tareas y editar las existentes. Los errores de validación se muestran en tiempo real. Tras guardar, la aplicación redirige automáticamente al listado de tareas.

### Ampliación (opcional)
Deshabilita el botón "Guardar" con `[disabled]="taskForm.invalid"` mientras el formulario tenga errores, para evitar envíos inválidos.

# 17. Firebase

> [!NOTE]
> **Prerequisitos:** Para esta sección necesitas una cuenta de Google. Antes de continuar, crea un proyecto en [Firebase Console](https://console.firebase.google.com), activa **Realtime Database** y **Authentication** (con el proveedor Email/Contraseña).

> [!IMPORTANT]
> **Sobre RxJS y Observables:** A partir de esta sección el código usa `Observable` y operadores de RxJS (`pipe`, `switchMap`, `from`, `map`, `take`…). RxJS es la librería de programación reactiva sobre la que se apoya Angular para gestionar flujos de datos asíncronos.
>
> Para seguir el curso solo necesitas entender lo básico:
> - Un **`Observable`** es similar a una `Promise`, pero puede emitir múltiples valores a lo largo del tiempo (por ejemplo, el estado del usuario autenticado cada vez que cambia).
> - Los **operadores** (`pipe`, `switchMap`, `map`…) transforman o combinan esos valores, de forma parecida a los métodos de array (`map`, `filter`…).
> - En esta sección usarás `toSignal()` (Sección 17.4) para convertir Observables en Signals y poder trabajar con ellos en plantillas de forma familiar.
>
> No es necesario dominar RxJS en profundidad para completar este curso. Los fragmentos de código están comentados para que puedas seguir el patrón sin necesidad de conocer todos los detalles.

## 17.1 Integración de Firebase en un Proyecto Angular
> [!TIP]
> Sigue la integración paso a paso con este vídeo tutorial:
> [Ver vídeo: Integración de Firebase en Angular](https://www.youtube.com/watch?v=Ujfzdws-d_8)

---

## RETO 17.1: Integración de Firebase en Planify

**Dificultad:** Media

### Objetivo
Integrar Firebase en el proyecto Planify para poder usar Realtime Database y Authentication en los próximos retos.

### Conocimientos previos necesarios
- Concepto de backend como servicio (BaaS)
- Configuración de `app.config.ts` en Angular (sección 2–3)

### Pasos sugeridos
1. Accede a [Firebase Console](https://console.firebase.google.com) y crea un nuevo proyecto (puedes desactivar Google Analytics).
2. En el proyecto, activa **Realtime Database** (modo de prueba) y **Authentication** (proveedor Email/Contraseña).
3. En la configuración del proyecto, registra una app web (`</>`) y copia el objeto `firebaseConfig`.
4. En tu proyecto Angular, instala las dependencias necesarias:

```bash
npm install firebase @angular/fire --legacy-peer-deps
```

> [!WARNING]
> En Angular 19 es necesario añadir `--legacy-peer-deps` para resolver el conflicto de versiones entre `@angular/fire` y `@angular/core`. Sin este flag el comando fallará con un error de dependencias.

5. En `app.config.ts`, configura `provideFirebaseApp`, `provideDatabase` y `provideAuth` con los valores de tu `firebaseConfig`.
6. Verifica la integración: abre la consola del navegador y comprueba que no hay errores al arrancar la app con `ng serve`.

### Resultado esperado
La aplicación arranca sin errores. En Firebase Console, el proyecto aparece con Realtime Database y Authentication activos.

### Ampliación (opcional)
Explora la consola de Firebase y añade manualmente un objeto de prueba en Realtime Database. Verifícalo desde la consola del navegador usando `listVal`.

## 17.1.1. Configuración de los archivos de entorno

Es una mala práctica escribir las credenciales de Firebase directamente en `app.config.ts`, ya que ese archivo se sube al repositorio y expone las claves. La solución es usar **archivos de entorno**, que permiten tener una configuración diferente para desarrollo y producción.

### Crear los archivos de entorno

Crea la carpeta `src/environments/` y los dos archivos siguientes:

**`src/environments/environment.ts`** (desarrollo):
```ts
export const environment = {
  production: false,
  firebaseConfig: {
    apiKey: 'TU_API_KEY',
    authDomain: 'TU_PROYECTO.firebaseapp.com',
    databaseURL: 'https://TU_PROYECTO-default-rtdb.europe-west1.firebasedatabase.app',
    projectId: 'TU_PROYECTO',
    storageBucket: 'TU_PROYECTO.appspot.com',
    messagingSenderId: 'TU_MESSAGING_SENDER_ID',
    appId: 'TU_APP_ID'
  }
};
```

**`src/environments/environment.prod.ts`** (producción):
```ts
export const environment = {
  production: true,
  firebaseConfig: {
    // mismos valores u otros específicos de producción
  }
};
```

### Usar el entorno en `app.config.ts`

```ts
import { environment } from '../environments/environment';

export const appConfig: ApplicationConfig = {
  providers: [
    provideFirebaseApp(() => initializeApp(environment.firebaseConfig)),
    provideDatabase(() => getDatabase()),
    provideAuth(() => getAuth())
  ]
};
```

> [!TIP]
> Añade `src/environments/environment.ts` a tu `.gitignore` si el proyecto es público para proteger tus credenciales. Puedes crear un `environment.example.ts` con valores vacíos como referencia para otros desarrolladores.

## 17.1.2. Servicio de autenticación (AuthService)

Para centralizar todas las operaciones de Firebase Authentication es una buena práctica crear un servicio dedicado `AuthService`. Genera el servicio con:

```bash
ng generate service services/auth
```

El servicio encapsula los métodos de Firebase que necesita Planify:

```ts
// auth.service.ts
import { Injectable, inject } from '@angular/core';
import {
  Auth,
  createUserWithEmailAndPassword,
  signInWithEmailAndPassword,
  signOut,
  authState,
  User
} from '@angular/fire/auth';
import { Observable } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class AuthService {

  private auth = inject(Auth);

  // Registro de un nuevo usuario con email y contraseña
  register(email: string, password: string): Promise<any> {
    return createUserWithEmailAndPassword(this.auth, email, password);
  }

  // Inicio de sesión
  login(email: string, password: string): Promise<any> {
    return signInWithEmailAndPassword(this.auth, email, password);
  }

  // Cierre de sesión
  logout(): Promise<void> {
    return signOut(this.auth);
  }

  // Observable que emite el usuario autenticado (o null) reactivamente
  getUserAuthenticated(): Observable<User | null> {
    return authState(this.auth);
  }

  // Usuario actualmente autenticado de forma síncrona
  getCurrentUser(): User | null {
    return this.auth.currentUser;
  }
}
```

### Cómo usar AuthService desde los componentes

**Componente Login:**

```ts
// login.component.ts
export class LoginComponent {
  private authService = inject(AuthService);
  private router = inject(Router);
  errorMessage = '';

  async onLogin(email: string, password: string) {
    try {
      await this.authService.login(email, password);
      this.router.navigate(['/tasks']);
    } catch (error: any) {
      this.errorMessage = 'Credenciales incorrectas. Inténtalo de nuevo.';
    }
  }
}
```

**Componente Signin (registro):**

```ts
// signin.component.ts
export class SigninComponent {
  private authService = inject(AuthService);
  private personService = inject(PersonService);
  private router = inject(Router);

  async onSubmit(formData: any) {
    try {
      // 1. Crear usuario en Firebase Authentication
      const credential = await this.authService.register(formData.email, formData.password);

      // 2. Guardar datos adicionales en Realtime Database
      const person: Person = {
        username: formData.username,
        firstname: formData.firstname,
        lastname: formData.lastname,
        email: formData.email,
        role: 'USER'
      };
      await this.personService.savePerson(credential.user.uid, person);

      this.router.navigate(['/tasks']);
    } catch (error: any) {
      console.error('Error en el registro:', error.message);
    }
  }
}
```

**Botón de logout en Navbar:**

```ts
// navbar.component.ts
logout(): void {
  this.authService.logout().then(() => {
    this.router.navigate(['/home']);
  });
}
```

> [!NOTE]
> Los métodos `login()`, `register()` y `logout()` devuelven `Promise`. Usa `async/await` con `try/catch` para capturar los errores de Firebase. El objeto de error incluye un `error.code` (p. ej. `'auth/email-already-in-use'`, `'auth/wrong-password'`) que puedes usar para mostrar mensajes específicos al usuario.

> [!WARNING]
> **No confundas `getCurrentUser()` con `getUserAuthenticated()`**. `getCurrentUser()` es síncrono y puede devolver `null` si Firebase todavía no ha terminado de inicializar la sesión al recargar la página. `getUserAuthenticated()` devuelve un `Observable` que espera a que Firebase resuelva el estado de autenticación antes de emitir. Úsalo siempre en guards y servicios reactivos.

## 17.1.3. Servicio de usuarios (PersonService)

Firebase Authentication solo almacena el email y la contraseña. Para guardar información adicional del usuario (nombre, apellidos, rol, etc.) necesitamos un servicio `PersonService` que lea y escriba en Realtime Database bajo el nodo `/users/{uid}`.

Genera el servicio con:

```bash
ng generate service services/person
```

```ts
// person.service.ts
import { Injectable, inject } from '@angular/core';
import { Database, ref, set, get } from '@angular/fire/database';
import { Observable, from, of, switchMap } from 'rxjs';
import { User } from '@angular/fire/auth';
import { Person } from '../models/person';
import { AuthService } from './auth.service';

@Injectable({ providedIn: 'root' })
export class PersonService {

  private db = inject(Database);
  private authService = inject(AuthService);

  // Guarda los datos del usuario en /users/{uid}
  // Se excluye el campo uid para no duplicarlo como valor en Firebase
  savePerson(uid: string, person: Person): Promise<void> {
    const personRef = ref(this.db, `/users/${uid}`);
    const { uid: _, ...dataToSave } = person;
    return set(personRef, dataToSave);
  }

  // Obtiene los datos de un usuario a partir de su uid
  async getPersonById(uid: string): Promise<Person | null> {
    const personRef = ref(this.db, `/users/${uid}`);
    const snapshot = await get(personRef);
    if (snapshot.exists()) {
      return { uid, ...snapshot.val() } as Person;
    }
    return null;
  }

  // Devuelve un Observable<Person|null> con los datos del usuario autenticado.
  // Combina Firebase Auth con los datos adicionales almacenados en Realtime Database.
  getPersonAuth(): Observable<Person | null> {
    return this.authService.getUserAuthenticated().pipe(
      switchMap((user: User | null) => {
        if (user && user.uid) {
          return from(this.getPersonById(user.uid));
        }
        return of(null);
      })
    );
  }
}
```

### Modelo de datos: interfaz `Person`

Antes de implementar el servicio es necesario definir la interfaz `Person` en `src/app/models/person.ts`. Esta interfaz representa los datos del usuario que se almacenan en Firebase Realtime Database, complementando la información básica que guarda Firebase Authentication.

```ts
// src/app/models/person.ts
export type UserRole = 'ADMIN' | 'USER';

export interface Person {
  uid?: string;
  username: string;
  firstname: string;
  lastname: string;
  email: string;
  role: UserRole;
}
```

> [!NOTE]
> El campo `uid` es opcional (`?`) porque cuando se crea el objeto `Person` para guardarlo en Firebase no se incluye el `uid` como valor — este ya actúa como clave del nodo en la base de datos.

### Estructura de datos en Firebase

Al registrarse un usuario, la información queda guardada con esta estructura:

```
/users
  /{uid_de_firebase}
    username: "jdoe"
    firstname: "John"
    lastname: "Doe"
    email: "john@example.com"
    role: "USER"
    /tasks
      /{task_id}
        title: "Mi tarea"
        description: "..."
        priority: "medium"
        status: "pending"
        expirationDate: "2026-05-01"
```

> [!IMPORTANT]
> El `uid` de Firebase Authentication y el nodo raíz de la base de datos del usuario comparten la misma clave. Esto permite que, con las reglas de seguridad correctas en Firebase Console, cada usuario solo pueda leer y escribir en su propio nodo `/users/{uid}`.

## 17.2. Uso de Firebase Realtime Database

Para poder hacer uso de Realtime Database en nuestro proyecto Angular, lo primero que debemos hacer es inyectar el servicio `Database` en nuestro servicio.

```ts
  //OPCION 1
  constructor(private db:Database) { }

  // OPCION 2
  private db = inject(Database);
```

A continuación se muestran los diferentes métodos necesarios para poder realizar un CRUD de nuestros objetos Task en Planify. Los métodos que se os presenta a continuación son métodos genéricos, es decir, se está utilizando un objeto genérico para explicar su funcionalidad. Este objeto genérico en nuestro proyecto Planify representaría al objeto ``Task``.

### 17.2.1. Obtener todos los objetos de un nodo.

> [!IMPORTANT]
> El campo `{ keyField: 'id' }` es esencial para que Firebase inyecte automáticamente la clave del nodo dentro del objeto devuelto. Sin él, el campo `id` de tus tareas quedaría vacío y no podrías editar ni borrar elementos correctamente.

Para poder obtener todos los objetos almacenados en un nodo usaremos el método `listVal`. Como podrás observar, en el fragmento de código que se muestra a continuación, el identificador de cada uno de los nodos hijos `keyField` se le está estableciendo como valor al campo `id` de nuestro objeto ``Task``.

```ts
  getAllObjects():Observable<Object[]> {
    const objectRef = ref(this.db,"/node");
    
    // IMPORTANTE: { keyField: 'id' } mete la clave de Firebase 
    // dentro de la propiedad ID del objeto
    return listVal(objectRef,{keyField:'id'}) as Observable<Object[]>
  }
```
### 17.2.2. Obtener un objeto a partir de su id.

En el siguiente fragmento de código se os ejemplifica cómo obtener un objeto de un nodo. Como podéis observar, lo primero que se realiza es la construcción de la referencia que deseamos obtener de la base de datos, para lo cual, usaremos el identificador de dicho objeto. Una vez construida la referencia, accederemos al objeto usando el método ``get``, el cual devuelve una ``Promise`` de `DataSnapshot`.

Para simplificar el uso de este método nuestros componentes, se ha implementado también la obtención de la información del `DataSnapshot`. Es por ello, por lo que es necesario indicar que el método ``getObjectById`` es ``async``, para poder esperar ``await`` a que se resuelva la promose del método ``get``. Una vez que se ha resuelto la promesa se ha construido el objeto con la información del nodo más el identificado obtenido.

```ts
  async getObjectById(objectId:string):Promise<Object|null>{
    
    const objectRef = ref(this.db,`/node/${objectId}`);

    const data = await get(objectRef);

    if (data.exists()){
      
      // Devolvemos el objeto con el ID inyectado
      return {id:data.key, ...data.val()} as Object;
    }

    return null;
  }
```

### 17.2.3. Crear un nuevo objeto.
Par poder insertar un nuevo objeto de la base de datos usaremos el método ``push``. Este método insertará la información de nuestro objeto en un nuevo nodo hijo al que se le establecerá un identificador aleatorio. Como se puede observar en el fragmento de código siguiente, se está guardando toda la información del objeto excepto el ``id`` para evitar la redundancia de información.

```ts
  createObject(object:Object) {
    
    const objectRef = ref(this.db,`/node`);
    
    // Limpiamos el objeto: le quitamos el ID 
    // para no guardarlo en Firebase
    const {id,...dataToSave} = object;
    
    return push(objectRef,dataToSave);

  }
```

> [!WARNING]
> **`push()` devuelve `ThenableReference`, no una `Promise` estándar.** En TypeScript esto provoca un error de compilación si el método está tipado como `Promise<void>`, ya que `ThenableReference` no implementa el método `.finally()`.
>
> **Solución**: encadena `.then(() => {})` para convertirlo en una `Promise` real:
> ```ts
> return push(objectRef, dataToSave).then(() => {});
> ```

### 17.2.4. Actualizar un objeto.

A diferencia del método ``push``, el método ``update`` actualiza la información de un objeto ya existente. Es por ello, por lo que para construir la referencia de dicho objeto es necesario su identificado. 


```ts
  updateObject(object:Object){
    const objectRef = ref(this.db,`/node/${object.id}`);

    // Limpiamos el objeto: le quitamos el ID y la fecha de creación
    // para no guardarlo en Firebase
    const {id,createdAt,...dataToSave} = object;

    return update(objectRef,dataToSave)
  }

```

### 17.2.5. Borrar un objeto.

Para borrar un objeto de un nodo, es tan sencillo como construir la referencia de dicho objeto y pasárselo como parámetro al método ``remove``.

```ts
  removeObject(objectId:string): Promise<void>{
    const objectRef = ref(this.db,`/node/${objectId}`);

    return remove(objectRef)
  }
```

## 17.3. Estado de carga (Loading).

Cuando la aplicación espera datos de Firebase, conviene mostrar un indicador visual para que el usuario sepa que algo está cargando. El patrón más sencillo en Angular es usar un Signal booleano `loading` en el servicio.

```ts
// task.service.ts
@Injectable({ providedIn: 'root' })
export class TaskService {
  private _loading = signal(false);
  loading = this._loading.asReadonly();

  getTasks(): Observable<Task[]> {
    this._loading.set(true);
    const tasksRef = ref(this.db, `/users/${this.getUserAuth()?.uid}/tasks`);
    return listVal<Task>(tasksRef, { keyField: 'id' }).pipe(
      tap(() => this._loading.set(false))
    );
  }
}
```

En la plantilla del componente que consume las tareas:

```html
<!-- tasklist.component.html -->
@if (taskService.loading()) {
  <div class="d-flex justify-content-center my-4">
    <div class="spinner-border text-primary" role="status">
      <span class="visually-hidden">Cargando...</span>
    </div>
  </div>
} @else {
  <!-- tabla de tareas -->
}
```

> [!TIP]
> El operador `tap()` de RxJS ejecuta una función como efecto secundario sin modificar el Observable. Es el lugar correcto para desactivar el loading cuando llegan los primeros datos.

> [!NOTE]
> Con el pipe `async` en la plantilla, también puedes combinar el estado de carga con `@if (tareas$ | async; as tareas)` usando la variable local `tareas`. Mientras el Observable no haya emitido, `tareas` será `null` y puedes mostrar el spinner.

## 17.4. Integración de Signals con Observables de Firebase: `toSignal()`

En las secciones anteriores has aprendido Signals (sección 13) y Firebase (sección 16). Al integrarlos surge un problema: Firebase devuelve **Observables** (`listVal()` retorna `Observable<Task[]>`), pero toda la arquitectura reactiva de Planify —filtros, estadísticas, computed— está construida sobre **Signals**.

### El problema

Si el `TaskService` tiene un computed signal que depende del array de tareas:

```ts
filteredTasks = computed(() => this.tasks().filter(...));
```

...necesita que `tasks` sea un Signal, no un Observable.

### La solución: `toSignal()`

Angular proporciona la función `toSignal()` en `@angular/core/rxjs-interop` que convierte cualquier Observable en un Signal, manteniendo la reactividad:

```ts
import { toSignal } from '@angular/core/rxjs-interop';
import { listVal, ref } from '@angular/fire/database';
import { authState } from '@angular/fire/auth';
import { switchMap, tap } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class TaskService {
  private db = inject(Database);
  private auth = inject(Auth);
  private _loading = signal(true);
  loading = this._loading.asReadonly();

  // 1. Construimos el Observable reactivo al usuario autenticado
  private tasks$ = authState(this.auth).pipe(
    tap(() => this._loading.set(true)),
    switchMap((user) => {
      if (user) {
        const tasksRef = ref(this.db, `/users/${user.uid}/tasks`);
        return listVal<Task>(tasksRef, { keyField: 'id' }).pipe(
          tap(() => this._loading.set(false))
        );
      }
      this._loading.set(false);
      return of([]);
    })
  );

  // 2. Convertimos el Observable a Signal con toSignal()
  //    initialValue evita que sea undefined antes del primer emit
  tasks = toSignal(this.tasks$, { initialValue: [] as Task[] });

  // 3. Los computed siguen funcionando igual
  totalTasks = computed(() => this.tasks().length);
  filteredTasks = computed(() => { /* filtro y ordenación */ });
}
```

### Ventajas de `toSignal()` frente a suscripción manual

| | `toSignal()` | Suscripción manual |
|---|---|---|
| Desuscripción automática | ✅ Al destruirse el contexto | ❌ Hay que hacerlo en `ngOnDestroy` |
| Compatible con `computed()` | ✅ Directamente | ✅ Si se guarda en un signal |
| Código necesario | Mínimo | Más verboso |
| Reactividad a cambios de auth | ✅ Con `switchMap` | ✅ Con `switchMap` |

> [!NOTE]
> `toSignal()` solo puede llamarse dentro de un **contexto de inyección** (constructor, `inject()`, o `ngOnInit`). No puede usarse dentro de métodos ordinarios.

## 17.5. Limpiar suscripciones con `takeUntilDestroyed()`.

Cuando no puedes usar `toSignal()` —por ejemplo, cuando necesitas suscribirte a un Observable en un método y reaccionar con lógica compleja— debes asegurarte de **cancelar la suscripción** al destruir el componente para evitar fugas de memoria.

El patrón clásico usa `ngOnDestroy`:

```ts
// Patrón clásico — verbose
private sub = new Subscription();

ngOnInit() {
  this.sub = this.taskService.tasks$.subscribe(tasks => { ... });
}

ngOnDestroy() {
  this.sub.unsubscribe();
}
```

Angular 16+ ofrece `takeUntilDestroyed()` de `@angular/core/rxjs-interop`, que cancela automáticamente la suscripción cuando el componente se destruye:

```ts
import { Component, inject, OnInit } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { TaskService } from '../services/task.service';

@Component({ ... })
export class TaskListComponent implements OnInit {
  private taskService = inject(TaskService);

  // DestroyRef se resuelve automáticamente dentro del constructor
  private destroyRef = inject(DestroyRef);

  ngOnInit() {
    this.taskService.tasks$
      .pipe(takeUntilDestroyed(this.destroyRef))
      .subscribe(tasks => {
        console.log('Tareas actualizadas:', tasks);
      });
  }
}
```

> [!TIP]
> En la mayoría de los casos con Firebase y Signals, `toSignal()` es suficiente y más simple. Usa `takeUntilDestroyed()` cuando necesites suscribirte a un Observable para ejecutar lógica adicional (efectos secundarios, llamadas encadenadas) que no encajen bien con `toSignal()`.

---

## RETO 17.2: CRUD de tareas con Firebase Realtime Database

**Dificultad:** Alta

### Objetivo
Reemplazar el array local de tareas por operaciones reales contra Firebase Realtime Database, de modo que las tareas persistan entre sesiones y se actualicen en tiempo real.

### Conocimientos previos necesarios
- Firebase Realtime Database: métodos CRUD (sección 17.2)
- Estado de carga con Signals (sección 17.3)
- Integración `toSignal()` (sección 17.4)
- `AuthService` y `PersonService` (secciones 16.1.2–16.1.3)

### Pasos sugeridos

**1. Actualizar `TaskService` para usar Firebase**

Genera el servicio si no existe:
```bash
ng generate service services/task
```

Reemplaza el array local de tareas por un Observable de Firebase convertido a Signal con `toSignal()`. El Observable debe ser reactivo al usuario autenticado usando `authState` + `switchMap`, de modo que al hacer login/logout las tareas se actualicen automáticamente:

```ts
// task.service.ts (estructura clave)
private tasks$ = authState(this.auth).pipe(
  tap(() => this._loading.set(true)),
  switchMap((user: User | null) => {
    if (user) {
      const tasksRef = ref(this.db, `/users/${user.uid}/tasks`);
      return listVal<Task>(tasksRef, { keyField: 'id' }).pipe(
        tap(() => this._loading.set(false))
      );
    }
    this._loading.set(false);
    return of([]);
  })
);

tasks = toSignal(this.tasks$, { initialValue: [] as Task[] });
```

Implementa los métodos CRUD operando sobre el nodo `/users/{uid}/tasks`:

```ts
addTask(task: Omit<Task, 'id'>): Promise<any> {
  const user = this.auth.currentUser;
  if (!user) return Promise.reject(new Error('Usuario no autenticado'));
  const tasksRef = ref(this.db, `/users/${user.uid}/tasks`);
  return push(tasksRef, task).then(() => {});
}

updateTask(id: string, updated: Partial<Task>): Promise<void> {
  const user = this.auth.currentUser;
  if (!user) return Promise.reject(new Error('Usuario no autenticado'));
  const taskRef = ref(this.db, `/users/${user.uid}/tasks/${id}`);
  const { id: _, ...dataToSave } = updated as Task;
  return update(taskRef, dataToSave);
}

deleteTask(id: string): Promise<void> {
  const user = this.auth.currentUser;
  if (!user) return Promise.reject(new Error('Usuario no autenticado'));
  const taskRef = ref(this.db, `/users/${user.uid}/tasks/${id}`);
  return remove(taskRef);
}
```

**2. Actualizar `TaskListComponent`**

- Inyecta `TaskService` y reemplaza cualquier array local por `taskService.tasks()` en el `@for` de la plantilla.
- Añade el spinner de carga usando `taskService.loading()` (ver sección 17.3).
- Conecta los botones de borrar, cambiar estado y cambiar prioridad a los métodos del servicio. Usa `.then()` / `.catch()` para mostrar el Toast correspondiente.

**3. Actualizar `TaskResumeComponent`**

- Asegúrate de que las acciones sobre la tarea (borrar, cambiar prioridad, cambiar estado) llaman a los métodos de `TaskService`.
- Emite los eventos `@Output` necesarios hacia `TaskListComponent` o llama directamente al servicio si ya lo tienes inyectado.

**4. Actualizar `TaskFormComponent`**

- Al guardar una tarea nueva llama a `taskService.addTask(task)`.
- Al editar, recupera la tarea con `taskService.getTaskById(id)` (busca en el Signal local), rellena el formulario con `patchValue()` y al guardar llama a `taskService.updateTask(id, task)`.
- Tras la operación exitosa, redirige a `/tasks`.

```ts
// Ejemplo en taskform.component.ts
async onSubmit() {
  if (this.taskForm.valid) {
    try {
      if (this.editingId) {
        await this.taskService.updateTask(this.editingId, this.taskForm.value);
        this.toastService.show('Tarea actualizada correctamente', 'success');
      } else {
        await this.taskService.addTask(this.taskForm.value);
        this.toastService.show('Tarea creada correctamente', 'success');
      }
      this.router.navigate(['/tasks']);
    } catch (error) {
      this.toastService.show('Error al guardar la tarea', 'danger');
    }
  }
}
```

### Resultado esperado
Las tareas se guardan en Firebase bajo `/users/{uid}/tasks`. Al recargar la página las tareas persisten. Si dos pestañas del navegador están abiertas con la misma cuenta, los cambios en una se reflejan automáticamente en la otra en tiempo real (gracias al Observable de `listVal`).

### Ampliación (opcional)
Añade un indicador visual en el botón de guardar (spinner) mientras la `Promise` está en curso, deshabilitando el botón para evitar envíos dobles.

---

---

## RETO 17.3: Integración Firebase Authentication + Realtime Database

**Dificultad:** Alta

### Objetivo
Conectar el sistema de autenticación de Firebase con la base de datos de Planify, de modo que al registrarse un usuario se almacene su información personal y pueda gestionar únicamente sus propias tareas.

### Conocimientos previos necesarios
- Firebase Authentication y Realtime Database (sección 17.1–17.2)
- Servicios e inyección de dependencias (sección 12)
- Formularios reactivos y validaciones (sección 15)

### Diagrama de clases de referencia
![uml-task-person](https://raw.githubusercontent.com/joseprofeinformatica/angular-tutorial/refs/heads/main/readme-images/uml-task-person.png)

> [!NOTE]
> Se usa el nombre `Person` para la clase de usuario para evitar conflictos con la clase `User` de Firebase.

> [!IMPORTANT]
> **El formulario de registro (`SigninComponent`) debe actualizarse.** El reto anterior solo pedía `name`, `email` y `password`. Ahora, para almacenar correctamente un objeto `Person` en la base de datos, el formulario necesita capturar todos los campos del modelo: `firstname`, `lastname`, `username`, `email` y `password`.
> Aprovecha este reto para rehacer el formulario de registro con los campos completos.

### Pasos sugeridos

Implementa las clases y relaciones del diagrama anterior. A continuación, implementa los siguientes requisitos funcionales:

- El sistema debe permitir registrarse a nuevos usuarios así como almacenar su información personal.
- El sistema debe permitir a un usuario autenticado listar sus tareas.
- El sistema debe permitir a un usuario autenticado crear una nueva tarea.
- El sistema debe permitir a un usuario autenticado modificar una de sus tareas creadas previamente.
- El sistema debe permitir a un usuario autenticado borrar una de sus tareas.

Implementa los siguientes requisitos no funcionales:

- Un usuario solo podrá acceder a las tareas que han sido creadas por él.
- Un usuario no podrá modificar las tareas de otro.

> [!TIP]
> Para obtener el usuario autenticado en cualquier método del servicio, implementa un método privado `getUserAuth()` que devuelva `this.auth.currentUser`. Este valor será `null` si no hay ningún usuario autenticado, por lo que deberás comprobarlo antes de operar con sus datos.

Para poder obtener el listado de tareas de un usuario concreto, así como crear o modificar alguna tarea de un usuario es aconsejable usar el siguiente método dentro del ``TaskService``:

```ts
  private getUserAuth():User|null{
    return this.auth.currentUser;
  }
```
Este método os permitirá obtener el ``uid`` del usuario autenticado o ``null`` si no hay ningún usuario autenticado en la aplicación.

### Estructura de la base de datos esperada
![database-structure-task](https://raw.githubusercontent.com/joseprofeinformatica/angular-tutorial/refs/heads/main/readme-images/database-structure-task.png)

### Resultado esperado
- Un usuario puede registrarse y su información queda almacenada en Realtime Database bajo `/users/{uid}`.
- Al autenticarse, el usuario solo ve sus propias tareas en `/users/{uid}/tasks`.
- No es posible acceder ni modificar las tareas de otro usuario.

### Fragmentos de código de ayuda

```ts

// Crear error en la promesa (catch)

Promise.reject(new Error("Error al modificar la tarea"));

// Permite crear un observable de un array vacío 

return of([])
```

# 18. Gestión de roles de un usuario

> [!NOTE]
> Esta sección utiliza operadores de RxJS como `pipe`, `switchMap` y `map`. No es necesario entender todos los detalles de la programación reactiva — concéntrate en el patrón y en cómo se usa el resultado. Los conceptos de RxJS se profundizan en cursos más avanzados.

En este capítulo aprenderemos a implementar los mecanismos necesarios en nuestro proyecto de Planify para poder implementar un sistema de roles. El objetivo principal es permitirle el acceso a unas funcionalidades a aquellos usuarios que tengan ciertos roles, así como mostrarle las opciones del menú que correspondan.

Para poder llevar a cabo esto lo primero que debemos hacer es implementar un Guard personalizado y posteriormente veremos cómo mostrar una opción en el Navbar si el usuario autenticado tiene un rol en concreto.

Es importante recordar que para la autenticación estamos usando Firebase Autentication y estamos complementando esta con Firebase Realtime Database para almacenar información específica que nos interesa de los usuarios que se registran en nuestra aplicación.

![firebase-auth-database](https://raw.githubusercontent.com/joseprofeinformatica/angular-tutorial/refs/heads/main/readme-images/firebase-auth-database.png)

Vamos a ponernos manos a la obra:

## 18.1. Modificación de la clase `Person`

> [!NOTE]
> La interfaz `Person` y el tipo `UserRole` ya fueron definidos en la sección 17.1.3 al implementar el `PersonService`. Si aún no lo has hecho, créalos ahora en `src/app/models/person.ts` siguiendo ese apartado antes de continuar.

Para implementar el sistema de roles, la interfaz `Person` debe incluir la propiedad `role` de tipo `UserRole`. El modelo completo es el siguiente:

```ts
// src/app/models/person.ts
export type UserRole = 'ADMIN' | 'USER';

export interface Person {
  uid?: string;
  username: string;
  firstname: string;
  lastname: string;
  email: string;
  role: UserRole;
}
```

Los usuarios pueden ser administrador (`'ADMIN'`) o usuario estándar (`'USER'`). Este valor se guarda en Firebase Realtime Database al registrarse y se recupera en el guard para controlar el acceso a las rutas.

## 18.2 Obtención del usuario autenticado

Una pregunta que vamos a tener que realizarnos con mucha frecuencia es la siguiente: ¿Quién es la persona que está autenticada en este momento? ¿Qué roles tiene?. Para poder responder a esta pregunta vamos a implementar en el servicio `person.service.ts` el siguiente método:

```ts
//person.service.ts
    getPersonAuth():Observable<Person|null>{
      return this.authService.getUserAuthenticated().pipe(
        switchMap((user:User|null)=>{
          if(user && user.uid){
            return from(this.getPersonById(user.uid))
          }
          return of(null)
        })
      )
    }
```
el método `getPersonAuth` hace una llamada al método getUserAuthenticated implementado en el servicio `auth.service.ts`:

```ts
//auth.service.ts
  getUserAuthenticated(): Observable<User|null> {
    return authState(this.auth);
  }
```

El funcionamiento del método `getPersonAuth` es el siguiente:
1. Realiza una llamada a getUserAuthenticated para obtener el usuario de Firebase Auth autenticado en la aplicación. Este método devuelve un observable.
2. Para poder operar con los valores de un observable se está haciendo uso de la librería RxJS. Mediante `pipe` se está operando con los valores devueltos y con `switchMap` se está obteniendo la información de la persona autenticada de la base de datos, a partir de la información (UID) del usuario autenticado. En el supuesto que no exista un usuario autenticado se está devolviendo un Observable<null> con `of(null)`.

En resumen, se está cambiado el flujo del Observable<User|null> a un Observable<Person|null>.

## 18.3 Implementación de un guard personalizado.

Lo siguiente que realizaremos será la implementación de un guard personalizado para poder garantizar que un usuario solo pueda acceder a las rutas permitidas según sus roles. Para ello, lo primero que realizaremos será la creación del guard `ng generate guard guards/role` y seleccionamos el tipo `canActivate`. Una vez generado su contenido debe ser el siguiente:

```ts
//role.guard.ts

export const roleGuard: CanActivateFn = (route, state) => {
  
  // 1. Inyectamos los servicios necesarios
  const db = inject(Database);
  const router = inject(Router);
  const personService = inject(PersonService);

  // 2. Obtenemos el valor del parametro roles indicado en el app.guard.ts
  const roles:UserRole[] = route.data['roles'];

  // 3. Obtenemos la persona autenticada y operamos para modificar el flujo de datos
  return personService.getPersonAuth().pipe(

    // Tomamos solo el primer valor del observable
    take(1),

    // Convertimos de Person a true/false según los roles de la persona autenticada
    map((person) => {

      if(person){
        if (person.role && roles.includes(person.role)) {
          return true; //Acceso permitido
        }

        //No tiene los roles necesarios
        router.navigate(['/home']); //Redirigimos a /home
        return false; //Acceso denegado
      }else{
        //No hay niguna persona autenticada
        router.navigate(['/login']); //Redirigimos a /login
        return false; //Acceso denegado
      }
    })
  );
};
```

## 18.4. Uso del guard `roleGuard` en el `app.routes.ts`

Para poder garantizar que solo los usuarios con los roles establecidos puedan acceder a una ruta de nuestra aplicación, será necesario hacer uso del guard implementado en el archivo `app.routes.ts`. Mediante `canActivate: [roleGuard]` se indica que la ruta solo se active si el guard devuelve `true`, y mediante `data: { roles: [...] }` se le pasa el listado de roles que tienen permitido el acceso.

### Doble comportamiento del `roleGuard`

El `roleGuard` actúa como **guardia de autenticación y de autorización** al mismo tiempo:

| Situación | Comportamiento |
|-----------|----------------|
| Usuario **no autenticado** | Redirige a `/login` |
| Usuario autenticado **sin el rol requerido** | Redirige a `/home` |
| Usuario autenticado **con el rol correcto** | Permite el acceso |

Esto significa que no es necesario crear un guard separado solo para comprobar si el usuario está autenticado — el `roleGuard` ya lo cubre.

### Configuración completa de rutas en Planify

A continuación se muestra el archivo `app.routes.ts` completo de Planify con todas las rutas simples, con parámetros, anidadas y protegidas configuradas:

```ts
// app.routes.ts
import { Routes } from '@angular/router';
import { HomeComponent } from './components/home/home.component';
import { TasklistComponent } from './components/task/tasklist/tasklist.component';
import { TaskformComponent } from './components/task/taskform/taskform.component';
import { DashboardComponent } from './components/dashboard/dashboard.component';
import { ProfileComponent } from './components/dashboard/profile/profile.component';
import { StatsComponent } from './components/dashboard/stats/stats.component';
import { LoginComponent } from './components/auth/login/login.component';
import { SigninComponent } from './components/auth/signin/signin.component';
import { roleGuard } from './guards/role.guard';

export const routes: Routes = [
  // Ruta raíz: redirige a /home
  { path: '', redirectTo: 'home', pathMatch: 'full' },

  // Rutas públicas (sin autenticación)
  { path: 'home', component: HomeComponent },
  { path: 'login', component: LoginComponent },
  { path: 'signin', component: SigninComponent },

  // Rutas protegidas: solo usuarios con rol USER o ADMIN
  {
    path: 'tasks',
    component: TasklistComponent,
    canActivate: [roleGuard],
    data: { roles: ['USER', 'ADMIN'] }
  },
  {
    path: 'new',
    component: TaskformComponent,
    canActivate: [roleGuard],
    data: { roles: ['USER', 'ADMIN'] }
  },
  {
    path: 'edit/:id',
    component: TaskformComponent,
    canActivate: [roleGuard],
    data: { roles: ['USER', 'ADMIN'] }
  },

  // Ruta con rutas anidadas: dashboard con sub-rutas profile y stats
  {
    path: 'dashboard',
    component: DashboardComponent,
    canActivate: [roleGuard],
    data: { roles: ['USER', 'ADMIN'] },
    children: [
      { path: 'profile', component: ProfileComponent },
      { path: 'stats', component: StatsComponent },
      { path: '', redirectTo: 'profile', pathMatch: 'full' }
    ]
  },

  // Ruta comodín: cualquier URL no reconocida redirige a /home
  { path: '**', redirectTo: 'home' }
];
```

> [!NOTE]
> Las rutas `/login` y `/signin` son públicas a propósito. Si el usuario ya está autenticado y navega a `/login`, el `roleGuard` de las rutas protegidas no interviene — es responsabilidad del componente `LoginComponent` detectar si ya hay sesión activa y redirigir a `/tasks`.

> [!TIP]
> Para proteger una ruta solo para administradores (por ejemplo, un panel de gestión de usuarios), basta con cambiar el `data: { roles: ['ADMIN'] }`. El `roleGuard` rechazará automáticamente el acceso a cualquier usuario con rol `USER`.


## 18.5. Mostrar opciones del menú según el rol del usuario autenticado.

Para poder controlar las opciones del componente `Navbar` que se desean mostrar según el rol del usuario autenticado, será necesario llamar al método `getPersonAuth()` en el servicio `person.service.ts` y pasarle a la vista `navbar.component.html` la información de la persona autenticada para poder mostrar unas opciones u otras según los roles de esta:

```ts
// navbar.component.ts
@Component({
  selector: 'app-navbar',
  imports: [CommonModule, RouterLink, RouterLinkActive],
  templateUrl: './navbar.component.html',
  styleUrl: './navbar.component.css'
})
export class NavbarComponent implements OnInit {

  public authService = inject(AuthService);
  public personService = inject(PersonService);
  private toastService = inject(ToastService);
  private router = inject(Router);
  personAuth: Person | null = null;

  ngOnInit(): void {
    this.personService.getPersonAuth().subscribe((person: Person | null) => {
      this.personAuth = person;
    });
  }

  logout(): void {
    this.authService.logout().then(() => {
      this.personAuth = null;
      this.router.navigate(['/home']);
    });
  }
}
```

> [!WARNING]
> **`*ngIf` requiere importar `CommonModule`**. A diferencia de la nueva sintaxis `@if` (que no necesita ninguna importación), la directiva `*ngIf` es parte de `CommonModule` y debe incluirse en el array `imports` del componente. Sin esa importación el compilador dará un error. Observa cómo en el ejemplo anterior se incluye `CommonModule` en el decorador `@Component`.

**Opción 1 — Con directiva `*ngIf` (requiere `CommonModule` en `imports`):**
```html
<!--navbar.component.html-->
<li *ngIf="personAuth != null && personAuth.role === 'USER'" class="nav-item">
  <a class="nav-link" routerLink="/tasks">Tasks</a>
</li>
```

**Opción 2 — Con nueva sintaxis `@if` (recomendada en Angular 17+, no requiere imports adicionales):**
```html
<!--navbar.component.html-->
@if (personAuth != null && personAuth.role === 'USER') {
  <li class="nav-item">
    <a class="nav-link" routerLink="/tasks">Tasks</a>
  </li>
}
```

# 19. Depuración y herramientas de desarrollo.

Saber depurar es tan importante como saber escribir código. Esta sección recoge las herramientas y técnicas más útiles para encontrar y corregir errores en una aplicación Angular.

## 19.1. Herramientas del navegador (DevTools).

Todos los navegadores modernos incluyen herramientas de desarrollo accesibles con **F12** o clic derecho → *Inspeccionar*. Las pestañas más útiles para Angular son:

### Consola (`Console`)

Es la herramienta más usada. Permite:
- Ver mensajes de `console.log()`, advertencias (`console.warn`) y errores (`console.error`).
- Ejecutar código JavaScript directamente en la página.
- Ver los errores de Angular con su descripción y código de error (`NG0XXX`).

```ts
// Estrategia de depuración básica
ngOnInit() {
  console.log('Componente iniciado. Tareas:', this.tareas);
  console.log('Servicio inyectado:', this.taskService);
}
```

> [!TIP]
> Usa `console.table(array)` para visualizar arrays de objetos como una tabla. Es mucho más legible que `console.log` para depurar listas de tareas.

### Inspector de elementos (`Elements`)

Permite ver el HTML generado por Angular en tiempo real. Útil para comprobar:
- Si las directivas `*ngIf` / `@if` están añadiendo o quitando elementos correctamente.
- Si los estilos de Bootstrap se están aplicando.
- El valor actual de los atributos `class`, `disabled`, `src`, etc.

### Red (`Network`)

Muestra todas las peticiones HTTP y a Firebase. Útil para:
- Comprobar si las llamadas a Firebase Realtime Database se están realizando.
- Ver el JSON de respuesta de las peticiones.
- Detectar errores 401 (no autorizado) o 403 (prohibido) de Firebase.

## 19.2. Angular DevTools.

**Angular DevTools** es una extensión oficial de Angular para Chrome y Edge que añade dos funcionalidades clave:

- **Component Tree**: muestra el árbol de componentes de la aplicación, sus propiedades y su estado en tiempo real.
- **Profiler**: registra los ciclos de detección de cambios para detectar problemas de rendimiento.

> [!NOTE]
> Instala Angular DevTools desde la Chrome Web Store buscando "Angular DevTools". Una vez instalada, aparece como una nueva pestaña "Angular" en las DevTools del navegador.

Es especialmente útil para:
- Ver el valor actual de las propiedades de un componente sin añadir `console.log`.
- Comprobar que `@Input` y `@Output` funcionan correctamente.
- Verificar que los Signals tienen el valor esperado.

## 19.3. Puntos de interrupción (`Breakpoints`).

Los breakpoints permiten pausar la ejecución del código TypeScript en una línea concreta para inspeccionarlo paso a paso.

**Cómo usarlos:**
1. Abre DevTools → pestaña **Sources** (Chrome) o **Debugger** (Firefox).
2. Navega hasta el archivo `.ts` de tu componente (usa `Ctrl+P` para buscarlo).
3. Haz clic en el número de línea donde quieres pausar.
4. Recarga la página o realiza la acción que ejecuta ese código.

También puedes añadir la sentencia `debugger` directamente en el código:

```ts
addTask(task: Task) {
  debugger; // El navegador pausará aquí automáticamente
  this.tareas.update(lista => [...lista, task]);
}
```

> [!WARNING]
> Recuerda eliminar los `debugger` del código antes de hacer commit. Dejar un `debugger` en producción pausará el navegador de todos los usuarios que tengan DevTools abierto.

## 19.4. Errores frecuentes en Angular y cómo resolverlos.

Esta tabla recoge los errores más comunes que encontrarás durante el curso:

| Error | Causa más habitual | Solución |
|-------|--------------------|----------|
| `NG0302: 'app-xxx' is not a known element` | El componente no está importado | Añade el componente al array `imports` del componente padre |
| `NG0100: ExpressionChangedAfterItHasBeenCheckedError` | Se modifica un valor después de que Angular lo ha leído | Mueve la modificación a `ngAfterViewInit` o usa `setTimeout` |
| `NullInjectorError: No provider for XxxService` | El servicio no tiene `providedIn: 'root'` o no está importado | Añade `providedIn: 'root'` al `@Injectable` |
| `Cannot read properties of null` | Se accede a un objeto antes de que se haya cargado | Usa el operador `?.` (optional chaining): `objeto?.propiedad` |
| `ERROR FirebaseError: Permission denied` | Las reglas de Realtime Database no permiten el acceso | Revisa las reglas en Firebase Console y asegúrate de estar autenticado |
| `NG0201: No provider for ActivatedRoute` | Se usa `ActivatedRoute` fuera de un contexto de routing | Asegúrate de que el componente está configurado en `app.routes.ts` |
| La plantilla HTML no se actualiza | Se modifica el array directamente (`push`, `splice`) en lugar de reasignarlo | Con Signals usa `update()`; sin Signals, reasigna el array: `this.tareas = [...this.tareas, nueva]` |

## 19.5. Estrategia de depuración paso a paso.

Cuando algo no funciona, sigue este proceso antes de pedir ayuda:

1. **Lee el error completo** en la consola. Los errores de Angular incluyen el nombre del componente y la línea exacta.
2. **Busca el código `NG0XXX`** en la [documentación oficial de errores de Angular](https://angular.dev/errors).
3. **Añade `console.log`** justo antes del punto donde falla para ver el estado de los datos.
4. **Verifica los imports** del componente afectado — la mayoría de errores `is not a known element` y `No provider for` se resuelven añadiendo el import correcto.
5. **Usa Angular DevTools** para inspeccionar el valor de las propiedades del componente en tiempo real.
6. Si el problema es con Firebase, **revisa la pestaña Network** para ver si la petición se realiza y qué respuesta devuelve.

---

# Bibliografía

https://www.tutorialesprogramacionya.com/

https://blog.enriqueoriol.com/
