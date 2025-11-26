# MiApp


## Descripcion del Proyecto

Esta es una aplicacion Angular basica que demuestra:
- Componentes standalone
- Enrutamiento con rutas simples
- Menu de navegacion funcional
- RouterLink para navegacion entre paginas

## Estructura de Rutas

La aplicacion utiliza la rutas simples configuradas en `src/app/app.routes.ts`:

```typescript
export const routes: Routes = [
  { path: '', redirectTo: 'home', pathMatch: 'full' },
  { path: 'home', component: HomeComponent },
  { path: 'acerca', component: AcercaComponent }
];
```

### Rutas Disponibles:

1. **/ (raiz)** - Redirige automaticamente a `/home`
2. **/home** - Pagina de Inicio (Home Component)
3. **/acerca** - Pagina Acerca De (Acerca Component)

### Menu de Navegacion:

El menu de navegacion esta implementado en `app.component.html` con RouterLink:

```html
<nav>
  <ul>
    <li><a routerLink="/home" routerLinkActive="active">Home</a></li>
    <li><a routerLink="/acerca" routerLinkActive="active">Acerca</a></li>
  </ul>
</nav>

<router-outlet></router-outlet>
```

### Componentes:

1. **HomeComponent** - Muestra un mensaje de bienvenida
2. **AcercaComponent** - Muestra informacion acerca de la aplicacion

## Development server

Run `ng serve` for a dev server. Navigate to `http://localhost:4200/`. The application will automatically reload if you change any of the source files.

## Code scaffolding

Run `ng generate component component-name` to generate a new component. You can also use `ng generate directive|pipe|service|class|guard|interface|enum|module`.

## Build

Run `ng build` to build the project. The build artifacts will be stored in the `dist/` directory.

## Running unit tests

Run `ng test` to execute the unit tests via [Karma](https://karma-runner.github.io).

## Running end-to-end tests

Run `ng e2e` to execute the end-to-end tests via a platform of your choice. To use this command, you need to first add a package that implements end-to-end testing capabilities.

## Further help

To get more help on the Angular CLI use `ng help` or go check out the [Angular CLI Overview and Command Reference](https://angular.io/cli) page.
