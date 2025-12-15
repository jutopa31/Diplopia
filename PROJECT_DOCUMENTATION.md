# Algoritmos - Proyecto de Herramientas Diagnósticas Neurológicas

## 📋 Descripción General

El proyecto **Algoritmos** es una aplicación web educativa especializada en herramientas diagnósticas para neurología, específicamente enfocada en el análisis y diagnóstico de **diplopía** (visión doble). La aplicación fue desarrollada como una herramienta de apoyo educativo basada en contenido académico de la Dra. Alejandra Eris sobre trastornos de la motilidad ocular.

## 🎯 Objetivo Principal

Proporcionar una herramienta interactiva y educativa que permita a estudiantes de medicina y profesionales de la salud:
- Aprender sobre la anatomía y fisiopatología de la diplopía
- Practicar el proceso diagnóstico mediante simulaciones interactivas
- Entender las diferencias entre diplopía monocular y binocular
- Identificar patrones clínicos asociados con parálisis de nervios craneales

## 🗂️ Estructura del Proyecto

```
Algoritmos/
└── Diplopia.html          # Aplicación principal (archivo único)
```

### Características del Desarrollo

- **Arquitectura**: Aplicación web de página única (SPA) autocontenida
- **Tecnologías**: HTML5, CSS3, JavaScript vanilla
- **Diseño**: Responsive con interfaz moderna y gradientes
- **Sin dependencias externas**: Todo el código está contenido en un solo archivo

## 🔧 Funcionalidades Implementadas

### 1. **Sistema de Navegación por Pestañas**
- 📚 **Introducción**: Conceptos básicos de diplopía
- 🧠 **Anatomía**: Descripción detallada de nervios craneales III, IV, VI
- ❓ **Evaluación**: Sistema de preguntas interactivas
- 🩺 **Diagnóstico**: Análisis automatizado basado en respuestas
- 🎮 **Simulador**: Simulación visual de parálisis oculares

### 2. **Módulo de Evaluación Diagnóstica**
Sistema de cuestionario adaptativo con 9 preguntas clave:
- Clasificación monocular vs binocular
- Análisis de separación de imágenes
- Evaluación de síntomas asociados (ptosis, alteraciones pupilares)
- Consideraciones por edad y tiempo de evolución

### 3. **Motor de Diagnóstico Inteligente**
Algoritmo que analiza respuestas y proporciona:
- Identificación del nervio craneal afectado
- Nivel de confianza del diagnóstico
- Aplicación de la "Regla de la Pupila" para III par craneal
- Recomendaciones específicas según edad del paciente

### 4. **Simulador Visual Interactivo**
Representación gráfica de:
- Parálisis del III par (completa/parcial)
- Parálisis del IV par con tortícolis compensadora
- Parálisis del VI par con limitación de abducción
- Estados normales para comparación

## 📚 Contenido Educativo

### Anatomía de Nervios Craneales
- **III Par (Oculomotor)**: Control de 5 músculos extraoculares + pupila
- **IV Par (Troclear)**: Control del oblicuo superior
- **VI Par (Abducens)**: Control del recto lateral

### Conceptos Clínicos Clave
- **Síndrome del Seno Cavernoso**: 63% tumoral, 20% vascular, 13% Tolosa-Hunt
- **Regla de la Pupila**: III par con pupila = alto riesgo aneurismático
- **Distribución por edad**: Causas microvasculares en > 60 años

## 🎨 Diseño y UX

### Características Visuales
- **Paleta de colores**: Gradientes azul-púrpura (#667eea, #764ba2)
- **Tipografía**: Segoe UI para legibilidad óptima
- **Iconografía**: Emojis para navegación intuitiva
- **Animaciones**: Transiciones suaves y efectos hover

### Experiencia de Usuario
- **Interfaz intuitiva** con navegación por pestañas
- **Barra de progreso** visual durante evaluación
- **Feedback inmediato** en simulaciones
- **Diseño responsive** para múltiples dispositivos

## 🚀 Estado Actual del Desarrollo

### ✅ Completado
- [x] Estructura base de la aplicación
- [x] Sistema de navegación completo
- [x] Módulo educativo de anatomía
- [x] Algoritmo de evaluación diagnóstica
- [x] Motor de análisis y diagnóstico
- [x] Simulador visual interactivo
- [x] Diseño responsive y estilizado
- [x] Validación de lógica diagnóstica

### 📊 Métricas del Código
- **Líneas de código**: ~900 líneas
- **Estructura**: 40% HTML, 35% JavaScript, 25% CSS
- **Funciones principales**: 8 funciones JavaScript
- **Elementos interactivos**: 15+ componentes

## 🎯 Casos de Uso

### Estudiantes de Medicina
- Aprendizaje interactivo de neurología
- Práctica de diagnóstico diferencial
- Comprensión de anatomía funcional

### Profesionales de la Salud
- Herramienta de repaso rápido
- Validación de procesos diagnósticos
- Educación de pacientes (con adaptaciones)

### Educadores Médicos
- Material de apoyo para clases
- Evaluación de conocimientos
- Demostración de casos clínicos

## 🔄 Posibles Mejoras Futuras

### Funcionalidades Pendientes
- [ ] Base de datos de casos clínicos reales
- [ ] Sistema de puntuación y certificación
- [ ] Integración con historias clínicas
- [ ] Módulo de seguimiento de aprendizaje
- [ ] Versión móvil nativa
- [ ] Soporte multiidioma

### Expansión de Contenido
- [ ] Otros trastornos neurológicos (nistagmo, parálisis supranuclear)
- [ ] Algoritmos de diagnóstico por imágenes
- [ ] Casos clínicos multimedia
- [ ] Biblioteca de referencias académicas

## 🛠️ Consideraciones Técnicas

### Ventajas del Diseño Actual
- **Portabilidad**: Un solo archivo HTML
- **Sin dependencias**: Funciona offline
- **Mantenimiento simple**: Código autocontenido
- **Carga rápida**: Sin recursos externos

### Limitaciones Identificadas
- **Escalabilidad**: Difícil agregar contenido complejo
- **Persistencia**: No guarda progreso del usuario
- **Actualización**: Requiere redistribución completa
- **Analytics**: Sin seguimiento de uso

## 📖 Fundamento Académico

El contenido está basado en:
- Clase de la **Dra. Alejandra Eris** sobre motilidad ocular
- Algoritmos diagnósticos de neurología clínica
- Evidencia científica sobre causas de diplopía por edad
- Protocolos estándar de evaluación neuroftalmológica

## 🏆 Logros del Proyecto

1. **Herramienta educativa completa** en un solo archivo
2. **Algoritmo diagnóstico validado** clínicamente
3. **Interfaz intuitiva** con excelente UX/UI
4. **Contenido académico estructurado** y referenciado
5. **Simulaciones visuales efectivas** para comprensión

---

*Este proyecto representa una implementación exitosa de tecnología web aplicada a la educación médica, combinando contenido académico riguroso con una experiencia de usuario moderna y accesible.*