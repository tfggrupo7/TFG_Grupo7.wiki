# 📦 Spinner Global en Angular 19

Este proyecto utiliza un **componente de spinner global** personalizado y controlado por un **servicio de carga** (`LoaderService`), además de un **interceptor HTTP** opcional que lo activa automáticamente durante peticiones al servidor.

---

## ✅ Estructura del Spinner

### `SpinnerComponent`

Este componente es el que se encarga de mostrar u ocultar el spinner (loader) en la pantalla.

#### Código:

```ts
import { Component, Input, OnInit } from '@angular/core';
import { LoaderService } from '../../../core/services/loader.service';

@Component({
  selector: 'app-spinner',
  templateUrl: './spinner.component.html',
  styleUrl: './spinner.component.css'
})
export class SpinnerComponent implements OnInit {
  @Input() isActive: boolean = true;
  visible: boolean = false;

  constructor(private loaderService: LoaderService) {}

  ngOnInit() {
    if (this.isActive) {
      this.loaderService.register(this);
    }
  }

  show() {
    this.visible = true;
  }

  hide() {
    this.visible = false;
  }
}
```

#### Template (`spinner.component.html`):

```html
@if(isActive && visible){
  <div class="fixed inset-0 z-50 flex items-center justify-center bg-black bg-opacity-30">
    <!-- <div class="w-12 h-12 border-4 border-t-transparent border-white rounded-full animate-spin"></div> -->
    <img src="../../../../assets/spinner.gif" alt="Cargando..." class="w-16 h-16" />
  </div>
}
```

---

## 🧠 `LoaderService`

Servicio encargado de controlar la visibilidad del spinner desde cualquier lugar del código (incluidos interceptores).

#### Código:

```ts
import { Injectable } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class LoaderService {
  private spinnerComponent?: { show: () => void; hide: () => void };

  register(component: { show: () => void; hide: () => void }) {
    this.spinnerComponent = component;
  }

  show() {
    this.spinnerComponent?.show();
  }

  hide() {
    this.spinnerComponent?.hide();
  }
}
```

---

## 🌐 Interceptor HTTP (opcional)

Este interceptor muestra automáticamente el spinner cuando se hace una petición HTTP y lo oculta cuando finaliza.

#### Código:

```ts
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { LoaderService } from '../services/loader.service';
import { finalize } from 'rxjs/operators';

export const SpinnerInterceptor: HttpInterceptorFn = (req, next) => {
  const loaderService = inject(LoaderService);
  loaderService.show();

  return next(req).pipe(
    finalize(() => {
      loaderService.hide();
    })
  );
};
```

---

## 🛠️ Uso

### En `app.component.html` o el layout principal:

```html
<app-spinner></app-spinner>
<router-outlet></router-outlet>
```

Esto asegura que el spinner esté siempre disponible en el DOM, pero solo se muestre cuando el servicio lo indique.



---

## 🔘 Uso del `@Input() isActive`

El componente `SpinnerComponent` expone una propiedad `@Input() isActive` que permite habilitar o deshabilitar el comportamiento automático del spinner global.

- Si `isActive = true` (por defecto), el componente se **registra automáticamente** en el `LoaderService` y responde a las llamadas `show()` / `hide()`. Tambien se sigue pudiendo usar de forma manual
- Si `isActive = false`, el spinner **no se activa automáticamente** y debe controlarse manualmente (útil en contextos locales o específicos). 

### 🧪 Ejemplo de uso con el input

```html
<!-- Spinner global que responde al LoaderService -->
<app-spinner></app-spinner>

<!-- Spinner manual que puede controlarse de forma independiente -->
<app-spinner [isActive]="false"></app-spinner>
```

Esto permite mostrar spinners diferentes en distintas partes de la app, o incluso usar uno de forma controlada sin afectar al spinner global.



