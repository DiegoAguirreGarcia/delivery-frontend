# Frontend de Reserva de Ventanas de Despacho

Frontend web para la selección y reserva de ventanas de despacho, construido como complemento de la API de reservas.

La aplicación permite seleccionar una zona geográfica, visualizar fechas y horarios disponibles y realizar reservas respetando la capacidad definida por el backend.

---

## Stack Tecnológico

- Vue 3
- Vite
- JavaScript (Fetch API)
- HTML / CSS

No se utilizan librerías adicionales para consumo HTTP con el objetivo de mantener el ejemplo simple y reducir dependencias.

---

## Requisitos

- Node.js 18 o superior
- Backend API en ejecución

---

## Ejecución Local

### Instalación de dependencias

```
npm install
```

### Levantar aplicación

```
npm run dev
```

Por defecto la aplicación se levanta en:

```
http://localhost:5173
```

---

## Configuración

El frontend consume la API REST del backend desde la siguiente URL:

```
const BASE_URL = 'http://localhost:8080'
```

Si el backend se ejecuta en otro host o puerto, este valor puede ajustarse en el componente principal.

---

## Funcionalidades

- Obtención dinámica de zonas geográficas desde la API
- Listado de ventanas de despacho disponibles por zona
- Visualización de:
  - Fecha
  - Rango horario
  - Costo
  - Cupos disponibles
- Reserva de ventanas respetando capacidad
- Manejo de errores:
  - Ventanas agotadas
  - Errores de negocio

---

## Integración con la API

El frontend consume los siguientes endpoints:

- `GET /api/zones`
- `GET /api/slots?zoneId={id}`
- `POST /api/slots/reserve`

Todas las respuestas siguen el formato estándar definido por la API:

```
{
  "success": true,
  "response": {},
  "message": "Descripción del resultado"
}
```

---

## Decisiones de Diseño

- La aplicación se implementa como un único componente para priorizar claridad y simplicidad.
- No se utiliza router ni state management global debido al alcance acotado.
- Se utiliza Fetch API nativa para evitar dependencias externas.
- El frontend delega toda la lógica de negocio y concurrencia al backend.

---

## Alcance

Este frontend tiene como objetivo demostrar la integración completa con la API y el flujo de selección y reserva de ventanas, no proveer una solución visual o UX de producción.
