# Diagramas en Mermaid JS

## Diagrama de Clases

```mermaid
classDiagram
    class InicioDeSesion {
        -usuario : String
        -contraseña : String
    }

    class Servicio {
        +iniciarSesion()
    }

    Servicio --> InicioDeSesion : usa
```

## Diagrama de Flujo

```mermaid
flowchart TD
    A[Inicio] --> B[Ingresar usuario y contraseña]
    B --> C{¿Datos correctos?}
    C -- Sí --> D[Acceso concedido]
    C -- No --> E[Mostrar error]
    E --> B
    D --> F[Fin]
```
