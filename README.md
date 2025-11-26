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

```

1. **HomeComponent** - Muestra un mensaje de bienvenida
2. **AcercaComponent** - Muestra informacion acerca de la aplicacion
