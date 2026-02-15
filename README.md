# 🧠 Simulador de Percepción Visual · Semiótica de la Imagen

[![Licencia: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![Curso](https://img.shields.io/badge/Curso-Semiótica%20de%20la%20Imagen-blue)
![Semana](https://img.shields.io/badge/Semana-5-orange)
![Estado](https://img.shields.io/badge/Estado-Producción-brightgreen)
![Accesibilidad](https://img.shields.io/badge/Accesibilidad-Daltonismo%20simulado-purple)

## 📋 Descripción general

**Simulador de Percepción Visual** es una herramienta educativa interactiva diseñada para el curso de **Semiótica de la Imagen (Semana 5)**. Permite a estudiantes y docentes explorar de manera práctica los principios fundamentales de la percepción visual, las leyes de la Gestalt, la jerarquía visual y la accesibilidad en el diseño.

El simulador combina **6 capas superpuestas** de un cartel publicitario con controles individuales de desenfoque y **filtros de simulación de daltonismo**, ofreciendo una experiencia inmersiva para comprender cómo diferentes personas perciben un mismo diseño.

---

## 🎯 Objetivos de aprendizaje

- **Analizar** cómo la jerarquía visual afecta la comunicación en un diseño publicitario
- **Identificar** las leyes de la Gestalt (proximidad, similitud, cierre, continuidad, destino común) en acción
- **Comprender** la relación figura-fondo mediante el control de enfoque por capas
- **Evaluar** el diseño a través del **diferencial semántico de Osgood** en 6 dimensiones críticas
- **Reflexionar** sobre los riesgos de asumir percepciones universales en el diseño
- **Experimentar** con filtros de daltonismo para comprender la importancia del **diseño inclusivo y accesible**

---

## 🧩 Componentes del simulador

### 1. Simulador de capas (6 capas superpuestas)

| Capa | Elemento | Función comunicativa | Archivo |
|------|----------|----------------------|---------|
| **Capa 6** | Fondo blanco | Base neutra; refuerza profundidad | `Respuesta-4d_4a.jpg` |
| **Capa 5** | Degradado azul | Aporta atmósfera y ambiente | `Respuesta-4d_5a.jpg` |
| **Capa 4** | Personaje / usuario | Conexión emocional, punto focal | `Respuesta-4d_6a.jpg` |
| **Capa 3** | Tipografía / mensaje | Mensaje principal "MATRÍCULAS ABIERTAS" | `Respuesta-4d_3a.jpg` |
| **Capa 2** | Código QR / CTA | Llamado a la acción | `Respuesta-4d_2a.jpg` |
| **Capa 1** | Línea gráfica | Dirige la mirada, detalle visual | `Respuesta-4d_1a.jpg` |

### 2. Control de desenfoque individual
- Cada capa tiene un **control deslizante independiente** (0-12px)
- **Indicadores luminosos** muestran qué capa está más enfocada
- **Hints en amarillo** (tamaño pequeño, sin negritas) explican la función de cada capa

### 3. Simulación de daltonismo (5 filtros)

| Botón | Tipo | Descripción | Prevalencia |
|-------|------|-------------|-------------|
| 🌓 **Normal** | Sin filtro | Colores originales | - |
| 🔴 **Protanopia** | Deficiencia en rojo | ~1% de hombres | |
| 🟢 **Deuteranopia** | Deficiencia en verde | ~5% de hombres | |
| 🔵 **Tritanopia** | Deficiencia en azul | <1% de la población | |
| ⚫ **Acromatopsia** | Visión en grises | Ausencia total de color | |

### 4. Perfil de polaridades de Osgood (interactivo)

| Dimensión | Polaridad izquierda | Polaridad derecha |
|-----------|---------------------|-------------------|
| **Dimensión 1** | Riesgos | Seguridad / Certeza |
| **Dimensión 2** | Sesgos culturales | Neutralidad cultural / Objetividad cultural |
| **Dimensión 3** | Investigación cultural | Ignorancia cultural / Desconocimiento cultural |
| **Dimensión 4** | Adaptación regional | Estandarización global / Uniformidad universal |
| **Dimensión 5** | Accesibilidad visual | Inaccesibilidad visual / Exclusión visual |
| **Dimensión 6** | Tecnología asistiva | Tecnología convencional / Tecnología no adaptada |

### 5. Formulario de reflexión crítica
- **Datos del estudiante**: Nombre completo y correo electrónico
- **3 preguntas de reflexión** basadas en la cita del docente
- **Ejemplos prefabricados** (burbujas interactivas)
- **Contador de caracteres** (máx. 300 por respuesta)

### 6. Exportación de resultados
- 📧 **Envío por correo**: Abre cliente con destino a `c12139@utp.edu.pe`
- 📄 **Generación de PDF**: Documento profesional con:
  - Datos del estudiante
  - Respuestas a las 3 preguntas
  - Valores del perfil de Osgood
  - Captura del simulador con configuración actual
  - Filtro de daltonismo activo

---

## ✨ Características interactivas

### 🎯 Perfil de Osgood
- **Marcadores arrastrables** con sistema de arrastre suave
- **Clic en cualquier punto** de la barra para posicionar
- **Valores en tiempo real** (0.00 a 1.00)
- **Descripciones contextuales** en color amarillo

### 🖱️ Controles de capas
- **6 sliders independientes** con actualización en tiempo real
- **Círculos de color** para identificar cada capa rápidamente
- **Tags** con nombre de imagen (`Imagen 1a`, `Imagen 2a`, etc.)
- **Scroll interno** para manejar todas las capas sin desbordar

### 👁️ Filtros de daltonismo
- **Matrices de color SVG** precisas para cada tipo
- **Compatible con los sliders de blur** (filtros + desenfoque)
- **Botones con estado activo** y feedback visual
- **Información contextual** sobre prevalencia y utilidad

### 📊 Análisis visual
- **Indicador de capa activa** (puntos que se iluminan)
- **Efectos hover** que resaltan la capa correspondiente
- **Badge informativo** con la capa más enfocada

---

## 🛠️ Tecnologías utilizadas

### Frontend
- **HTML5**: Estructura semántica y accesible
- **CSS3**: 
  - Variables CSS para tematización
  - Grid y Flexbox para layouts responsivos
  - Efectos glassmorphism con `backdrop-filter`
  - Animaciones y transiciones suaves
  - Scroll personalizado con `::-webkit-scrollbar`

- **JavaScript (ES6+)**: 
  - Sistema de arrastre personalizado para Osgood
  - Manipulación dinámica del DOM
  - Validación de formularios
  - Filtros SVG con `feColorMatrix`
  - Eventos de mouse (drag & drop, clics)

### Librerías externas
- **[jsPDF](https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js)**: Generación de PDF
- **[html2canvas](https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js)**: Captura de pantalla del simulador
- **[Google Fonts (Inter)](https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&display=swap)**: Tipografía profesional

---

## 📁 Estructura del proyecto
