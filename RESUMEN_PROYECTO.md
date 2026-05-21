
# Resumen de Cambios y Estado Actual del Proyecto (Mayo 2026)

## 1. Estructura y Estética General
- Pantalla principal minimalista, fondo oscuro, elementos centrados y gradiente decorativo responsivo.
- Botones principales (KPI, Drivers, Detalles operacionales) con estilo blanco minimalista, efecto invertido al pasar el mouse.
- Headers de cada sección (KPI, Drivers, Detalles operacionales) con botón de regreso minimalista (flecha lateral izquierda).

## 2. Navegación y Estados
- Pantalla inicial con tres botones: **KPI**, **Drivers** y **Detalles operacionales**.
- Al pulsar un botón:
  - Se oculta la pantalla inicial y se muestra solo la sección correspondiente.
  - Cada sección tiene su propio header y botón de regreso.
  - Solo una sección puede estar activa a la vez.

## 3. Navegación KPI
- Al seleccionar **KPI**:
  - Se muestra una tabla con apartados: Volumen, Ingresos, Engagement, Retención, Rendimiento, Satisfacción, Eficiencia.
  - El header solo muestra el botón KPI centrado y la flecha de regreso.

## 4. Navegación Drivers
- Al seleccionar **Drivers**:
  - Se muestra una tabla con apartados: Conversión, Rendimiento, Calidad, Actividad, Engagement.
  - El header solo muestra el botón Drivers centrado y la flecha de regreso.

## 5. Detalles Operacionales
- Al seleccionar **Detalles operacionales**:
  - Se muestra una sección exclusiva con los siguientes apartados:
    - **Tabla de productos**: muestra ID, nombre, categoría, precio y stock (con alertas visuales de stock bajo).
    - **Tabla de plataformas**: muestra ID, nombre, tipo y usuarios activos.
    - **Tabla de campañas**: muestra ID, nombre, estado (colores para activa/finalizada), fecha de inicio y fin.
    - **Alertas**: lista de alertas relevantes (stock bajo, campañas próximas a finalizar, nuevas campañas).
    - **Listados con filtros**: buscador y filtro por tipo, muestra resultados combinados de productos, plataformas y campañas.
  - Header con flecha de regreso y título centrado.

## 6. Funcionalidad de Regreso
- El botón de flecha en cada header regresa siempre a la pantalla inicial y limpia el estado de navegación.

## 7. Código y Funciones JS
- Funciones para mostrar/ocultar cada sección de forma exclusiva:
  - `mostrarHeaderKPI()`, `mostrarHeaderDrivers()`, `mostrarDetallesOperacionales()`, `regresarMenuPrincipal()`
- Todas las transiciones y visibilidad gestionadas por JS, sin recarga de página.

## 8. Estado Visual
- Diseño minimalista, moderno y responsivo.
- Botones principales blancos, con efecto invertido y sin bordes al pasar el mouse.
- Headers fijos y limpios, con navegación clara.

---

**Puedes continuar el desarrollo desde este punto, manteniendo la lógica de estados y la estética minimalista.**

Si necesitas el código exacto de alguna función o sección, puedes copiarlo del archivo `index.html` actual.
