# Restaurante Sabores de Chile - Prototipo Web v7.0

Este proyecto corresponde a la tarea de la **Semana 7** de la asignatura **Programación Web I**. En esta etapa, el foco principal es la transición hacia un **Diseño Web Adaptable (Responsive Web Design)** mediante el uso de la arquitectura de **Cuadrícula (CSS Grid)** y el enfoque **Mobile First**.

## 📝 Descripción del Proyecto

En esta versión, el sitio ha dejado de ser una estructura estática para convertirse en una interfaz flexible que responde al dispositivo del usuario:

### 1. Fundamentos de Diseño Adaptable
Se establecieron las bases para una visualización correcta en múltiples dispositivos:
- **Metaetiqueta Viewport:** Configuración de la visibilidad y escala inicial en el `<head>` para asegurar que el ancho de la página coincida con el del dispositivo (`width=device-width`).
- **Estrategia Mobile First:** Los estilos base se diseñaron para pantallas pequeñas, optimizando el rendimiento y la carga de datos en dispositivos móviles.

### 2. Maquetación mediante CSS Grid
Se implementó un sistema bidimensional avanzado para organizar el contenido de forma lógica:
- **Contenedor de Cuadrícula (`.grid-container`):** Creación de una malla de **6 columnas** utilizando unidades de fracción (`fr`) para una distribución proporcional.
- **Mapa de Áreas (`grid-template-areas`):** Definición de una estructura visual clara donde secciones como "Quiénes somos" y "Nuestro Menú" ocupan el ancho total, mientras que "Especialidades" y "Promociones" se distribuyen en proporciones asimétricas.
- **Sub-grillas:** El menú utiliza su propia cuadrícula interna para alinear Platos, Bebidas y Postres de manera independiente.

### 3. Media Queries y Optimización de Medios
Uso de reglas CSS condicionales para transformar la interfaz según el contexto:
- **Breakpoint de Escritorio:** Implementación de `@media screen and (min-width: 801px)` para activar la distribución compleja de columnas solo en pantallas grandes.
- **Optimización de Impresión:** Configuración de `@media print` para cambiar la presentación a blanco y negro mediante `filter: grayscale(100%)`, ocultar elementos innecesarios (audio/video) y asegurar que las tablas no se corten al imprimir.

## 🛠️ Tecnologías Utilizadas
- **HTML5:** Estructura semántica, formularios y multimedia.
- **CSS3:** Modelo de cajas, posicionamiento (relative/absolute), dimensionamiento y efectos visuales (sombras, transiciones).
- **Navegador Recomendado:** Google Chrome (por su alto cumplimiento de estándares CSS3).

## 👩‍💻 Desarrollado por:

* Tamara Muñoz Zamora