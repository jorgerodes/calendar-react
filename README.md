# Plantilla React (resumida)

Repositorio que muestra una **estructura mínima y profesional** para aplicaciones **React 19+ con TypeScript**: componentes funcionales, hooks, enrutamiento y pruebas.

## Estructura

```text
/src
  /app            App.tsx, main.tsx, providers
  /pages          Páginas (rutas) de alto nivel
  /components     Componentes reutilizables (UI + contenedores)
  /hooks          Custom hooks (useFetch, useForm, etc.)
  /context        Estado global (Context/Redux Toolkit) y providers
  /routes         Configuración de React Router
  /services       API clients, mapeos y adaptadores (fetch/axios)
  /models         Tipos/DTOs compartidos
  /styles         Estilos globales/utilidades (CSS modules/Tailwind)
  /tests          Unit/Integration tests (RTL + Vitest/Jest)
```

## Principios clave

* **Hooks first**: estado y efectos con hooks, lógica reutilizable en `hooks/`.
* **Boundary limpio**: UI desacoplada de datos mediante `services/` y DTOs en `models/`.
* **Ruteo declarativo** con React Router y división de código por página.
* **Estado global mínimo**: Context/Redux Toolkit solo para lo que no pueda ser local.
* **Testabilidad**: pruebas de componentes, hooks y flujos críticos.
* **Accesibilidad**: semántica HTML, roles/labels y focus management.

## Librerías 

* **React Router** (navegación)
* **TanStack Query** (caché/estado del servidor)
* **Redux Toolkit** o **Context** (estado global)
* **React Hook Form** + **Zod/Yup** (formularios y validación)
* **Axios/Fetch** (HTTP)
* **Testing Library** + **Vitest/Jest** (tests)


