
# Componente Modal (`app-modal`)

Este componente es un modal reutilizable, sencillo y estilizado con TailwindCSS, diseñado para Angular 19. Permite mostrar contenido dinámico dentro de una ventana modal y opcionalmente mostrar botones para aceptar o cancelar una acción.

---

## Características principales

- **Contenido dinámico:** Puedes insertar cualquier contenido dentro del modal usando Angular `<ng-content>`.
- **Botones opcionales:** Muestra botones `Cancelar` y `Aceptar` según la necesidad, controlados mediante un `@Input`.
- **Eventos personalizados:** Emite eventos para que el componente padre pueda reaccionar al cierre o aceptación del modal.
- **Estilos con TailwindCSS:** Utiliza clases Tailwind para la apariencia y animaciones.

---

## Propiedades y eventos del componente

| Propiedad / Evento     | Tipo                     | Descripción                                                                                  |
|-----------------------|--------------------------|----------------------------------------------------------------------------------------------|
| `@Input() showBtns`    | `Boolean`                | Controla si se muestran los botones `Cancelar` y `Aceptar` en la parte inferior del modal.  |
| `@Output() closeEvent` | `EventEmitter<void>`     | Evento que se emite cuando el modal se cierra (por botón cerrar o cancelar).                |
| `@Output() acceptEvent`| `EventEmitter<Boolean>`  | Evento que se emite cuando el usuario acepta (hace clic en el botón Aceptar).               |

---

## Uso básico

### 1. Insertar el modal en el template

```html
@if(modalVisible){
<app-modal
  [showBtns]="true"
  (closeEvent)="onModalClose()"
  (acceptEvent)="onModalAccept()"
>
  <h2 class="text-lg font-semibold mb-4">Confirmación</h2>
  <p>¿Quieres eliminar este usuario?</p>
</app-modal>
}
```

### 2. Controlar la visibilidad y eventos en el componente padre

```ts
modalVisible = false;

onModalClose() {
  this.modalVisible = false;
  console.log('Modal cerrado sin aceptar.');
}

onModalAccept() {
  this.modalVisible = false;
  console.log('Usuario aceptó la acción.');
}

openModal() {
  this.modalVisible = true;
}
```

---

## Uso avanzado: insertar un componente hijo dentro del modal

Cuando el modal debe mostrar un formulario u otro componente con su propia lógica, puedes insertar ese componente dentro del `<app-modal>` usando contenido proyectado (`ng-content`). En este caso, normalmente **no mostrarías los botones de aceptar y cancelar del modal**, ya que el componente hijo manejará su propio control.

### Ejemplo:

```html
<app-modal [showBtns]="false" (closeEvent)="closeModal()" *ngIf="modalVisible">
  <app-user-form (submit)="handleSubmit($event)" (cancel)="closeModal()"></app-user-form>
</app-modal>
```

Donde `app-user-form` es un componente con botones propios y lógica independiente.

### ¿Por qué usar esta opción?

- Permite que el componente hijo controle la lógica de envío o cancelación.
- Evita duplicar botones o lógicas en el modal.
- Da mayor flexibilidad para formularios o contenido complejo dentro del modal.
- El modal actúa como un contenedor visual y de accesibilidad, mientras que la lógica queda en el componente hijo.

---

## Resumen de flujo

| Acción usuario         | Qué pasa internamente                                   | Evento emitido           |
|-----------------------|---------------------------------------------------------|-------------------------|
| Clic en botón cerrar   | Se llama método `close()` que emite `closeEvent`       | `closeEvent`             |
| Clic en botón cancelar | Igual que botón cerrar                                   | `closeEvent`             |
| Clic en botón aceptar  | Se llama método `accept()` que emite `acceptEvent`     | `acceptEvent`            |

---

## Código fuente del componente para referencia rápida

```ts
import { Component, Input, EventEmitter, Output } from '@angular/core';

@Component({
  selector: 'app-modal',
  standalone: true,
  templateUrl: './modal.component.html',
  styleUrls: ['./modal.component.css'],
})
export class ModalComponent {
  @Input() showBtns: Boolean = false;
  @Output() closeEvent = new EventEmitter<void>();
  @Output() acceptEvent = new EventEmitter<Boolean>();

  close() {
    this.closeEvent.emit();
  }

  accept() {
    this.acceptEvent.emit(true);
  }
}
```



*Fin de la documentación*
