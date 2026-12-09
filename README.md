# Tempo Track – Frontend

Tempo Track es un sistema web para la gestión y control de asistencia de empleados. Permite administrar información del personal, usuarios, horarios, dispositivos y ausencias, así como consultar estadísticas de asistencia mediante una interfaz web.

El frontend está desarrollado con **Next.js y React** y se comunica con el backend mediante una API REST. También incorpora una implementación de procesamiento facial en el navegador utilizando MediaPipe, ArcFace y ONNX Runtime Web, cuyo proceso de comparación e identificación de empleados continúa en desarrollo.

## Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| **Next.js 15** | Framework de React utilizado para estructurar la aplicación y gestionar el enrutamiento mediante Pages Router. |
| **React 19** | Biblioteca para construir interfaces mediante componentes reutilizables. |
| **JavaScript** | Lenguaje utilizado para implementar la lógica de la aplicación. |
| **Tailwind CSS 4** | Framework de utilidades CSS para diseñar y estructurar las interfaces. |
| **Recharts** | Biblioteca para generar gráficas y visualizar estadísticas de asistencia. |
| **Lucide React** | Biblioteca de iconos utilizada en los componentes de interfaz. |
| **MediaPipe** | Herramienta para la detección de rostros y extracción de puntos faciales. |
| **ONNX Runtime Web** | Motor para ejecutar modelos de aprendizaje automático directamente en el navegador. |
| **ArcFace** | Modelo utilizado para generar representaciones numéricas (embeddings) faciales. |
| **Next PWA** | Integración para incorporar funcionalidades relacionadas con Progressive Web Apps. |
| **Fetch API** | API nativa del navegador utilizada para realizar solicitudes HTTP al backend. |

## Arquitectura y organización del proyecto

El frontend utiliza el sistema de enrutamiento **Pages Router de Next.js**, organizando las páginas de acuerdo con la estructura de directorios y separando las responsabilidades entre componentes visuales, servicios de comunicación, contextos y utilidades.

Esta organización permite mantener separada la presentación de las interfaces, la gestión del estado global y la comunicación con los servicios externos.

### Organización por responsabilidades

| Directorio | Responsabilidad |
|---|---|
| `api` | Servicios encargados de realizar solicitudes HTTP a los endpoints del backend. |
| `components` | Componentes reutilizables para construir las interfaces y formularios. |
| `context` | Contextos de React para compartir información y estado entre componentes. |
| `hooks` | Hooks personalizados para encapsular lógica reutilizable. |
| `lib` | Integraciones y funcionalidades de procesamiento facial, incluyendo ONNX Runtime. |
| `pages` | Páginas y rutas de la aplicación mediante Pages Router. |
| `styles` | Hojas de estilos y configuración visual. |
| `utils` | Funciones auxiliares y lógica reutilizable. |

### Estructura de directorios

```text
src/
├── api/                  # Servicios para consumir la API REST
├── components/           # Componentes reutilizables
├── context/              # Contextos globales de React
├── hooks/                # Hooks personalizados
├── lib/                  # Integración y procesamiento facial
├── pages/                # Páginas y rutas de Next.js
├── styles/               # Estilos de la aplicación
└── utils/                # Funciones auxiliares
```

### Comunicación entre componentes y servicios

Los componentes de las páginas utilizan los servicios definidos en `src/api` para comunicarse con el backend. Los contextos de React permiten compartir información de autenticación y estado entre diferentes partes de la aplicación, mientras que los hooks y utilidades encapsulan lógica reutilizable.

## Funcionalidades

### Autenticación y acceso

- Inicio y cierre de sesión.
- Autenticación mediante cookies HttpOnly.
- Protección de rutas según el acceso del usuario.
- Consulta de información del perfil.
- Gestión del estado de autenticación mediante React Context.

### Gestión de empleados

- Consulta y búsqueda de empleados.
- Registro y actualización de información.
- Gestión de fotografías y datos faciales.
- Asignación de horarios a empleados.
- Integración con los servicios de registro y consulta del backend.

### Gestión de usuarios

- Consulta de usuarios registrados.
- Registro de nuevos usuarios.
- Actualización y desactivación de cuentas.

### Gestión de horarios y dispositivos

- Consulta de conjuntos de horarios.
- Registro y consulta de dispositivos.
- Búsqueda y desactivación de dispositivos.

### Gestión de ausencias

- Registro de ausencias.
- Consulta y filtrado de registros.
- Actualización y eliminación de ausencias.
- Consulta de ausencias por empleado.

### Dashboard y estadísticas

- Panel principal de supervisión.
- Visualización de indicadores de asistencia.
- Gráficas estadísticas de la empresa.
- Consulta de estadísticas por empleado.
- Filtros por periodos de fechas.

### Perfil de usuario

- Consulta de información personal.
- Cambio de contraseña.

## Procesamiento facial

El frontend incorpora una primera implementación de procesamiento facial en el navegador, utilizando MediaPipe y ArcFace mediante ONNX Runtime Web.

El procesamiento contempla las siguientes etapas:

1. **Detección facial:** MediaPipe Face Mesh permite detectar el rostro y obtener puntos de referencia faciales.
2. **Preparación de la imagen:** se utiliza la información facial para preparar y recortar la región del rostro.
3. **Generación de embeddings:** la imagen procesada se utiliza como entrada del modelo ArcFace, ejecutado mediante ONNX Runtime Web.
4. **Representación facial:** el modelo genera un vector numérico (embedding) que puede utilizarse posteriormente en procesos de comparación.

**Estado de desarrollo:** la detección facial y la generación de embeddings cuentan con una implementación inicial. La comparación de embeddings y el proceso completo de reconocimiento e identificación de empleados se encuentran pendientes de completar y validar.

## Capturas de pantalla

Las siguientes imágenes muestran algunas de las interfaces principales de Tempo Track.

Para visualizarlas correctamente, guardar las capturas dentro del directorio `docs/screenshots/`, utilizando los nombres indicados:

### Inicio de sesión

![Inicio de sesión](docs/screenshots/login.PNG)

### Dashboard

![Dashboard](docs/screenshots/dashboard.PNG)

### Gestión de empleados

![Gestión de empleados](docs/screenshots/employees.png)

### Estadísticas

![Estadísticas](docs/screenshots/statistics.jpeg)

### Perfil de usuario

![Perfil de usuario](docs/screenshots/profile.PNG)

## Integración con el backend

El frontend se comunica con el backend de Tempo Track mediante una API REST, utilizando Fetch API para realizar solicitudes HTTP.

La dirección base configurada actualmente en los servicios de comunicación es:

```javascript
const API_URL = "http://localhost:3001";
```

Las peticiones que requieren autenticación utilizan `credentials: "include"` para enviar las cookies de sesión al servidor.

El backend administra la autenticación, la persistencia de datos, las operaciones de negocio y la integración con servicios externos, mientras que el frontend se encarga de presentar la información y permitir la interacción con las funcionalidades del sistema.

Para ejecutar correctamente la aplicación, el backend debe estar disponible en el puerto `3001` y permitir las solicitudes desde el origen del frontend.

## Instalación y ejecución

### Requisitos previos

- Node.js.
- npm.
- Backend de Tempo Track en funcionamiento.
- Navegador web moderno.

### 1. Clonar el repositorio

```bash
git clone https://github.com/AloCJ/tempo-track-frontend
cd tempo-track-frontend
```

### 2. Instalar dependencias

```bash
npm install
```

### 3. Iniciar el servidor de desarrollo

```bash
npm run dev
```

La aplicación estará disponible en:

```text
http://localhost:3000
```

### 4. Compilar para producción

Para generar la compilación de producción:

```bash
npm run build
```

Para iniciar la aplicación compilada:

```bash
npm run start
```

## Scripts disponibles

| Comando | Descripción |
|---|---|
| `npm run dev` | Inicia el servidor de desarrollo. |
| `npm run build` | Genera la compilación de producción. |
| `npm run start` | Inicia la aplicación compilada. |
| `npm run lint` | Ejecuta ESLint. |

## Estado del proyecto

**Proyecto aproximadamente al 80 % de desarrollo.**

Las principales funcionalidades de gestión y administración se encuentran implementadas y operativas. El procesamiento facial cuenta con una implementación inicial de detección y generación de embeddings, mientras que la comparación facial para completar el proceso de identificación de empleados continúa en desarrollo.

## Repositorio relacionado

Este frontend trabaja junto con el backend de Tempo Track:

**[Tempo Track – Backend](https://github.com/AloCJ/tempo-track-backend)**

---

Desarrollado como proyecto de gestión y control de asistencia de empleados.
