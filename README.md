# 🌌 Viaje Cósmico - Simulador de Agujeros de Gusano

<div align="center">

![Version](https://img.shields.io/badge/versión-2.1-blue.svg)
![License](https://img.shields.io/badge/licencia-MIT-green.svg)
![Three.js](https://img.shields.io/badge/Three.js-r128-orange.svg)

**Una experiencia interactiva de viaje espacial a través de un puente teórico de Einstein-Rosen**

[🚀 Demo](#-características)

</div>

---

## 📋 Descripción

**Viaje Cósmico** es un simulador web interactivo que permite experimentar un viaje a través de un agujero de gusano (wormhole), un concepto teórico de la física que describe un puente que conecta dos puntos distantes en el espacio-tiempo. Esta simulación visualiza los efectos predichos por la teoría de la relatividad general, incluyendo lente gravitacional, dilatación temporal y distorsiones del espacio-tiempo.

La aplicación combina gráficos 3D en tiempo real, física simulada y una interfaz de usuario futurista para crear una experiencia inmersiva de viaje interestelar.

## ✨ Características

### 🎮 Funcionalidades Principales

- **Simulación 3D en Tiempo Real**: Renderizado usando Three.js con WebGL
- **Sistema de Partículas Avanzado**: 
  - Estrellas de fondo (2000+ partículas)
  - Escombros espaciales animados
  - Efectos de explosión y chispas
  - Visualización de partículas cósmicas
- **Sistema de Destinos Cósmicos**:
  - Galaxia de Andrómeda (2.5 millones de años luz)
  - Centaurus A (13 millones de años luz)
  - Nebulosa de Orión (1,344 años luz)
  - Cuásar 3C 273 (2.4 mil millones de años luz)
- **HUD (Heads-Up Display) Completo**:
  - Velocidad de curvatura en tiempo real
  - Distancia recorrida
  - Dilatación temporal relativa
  - Nivel de energía del sistema
  - Estado de estabilidad del agujero
  - Monitoreo de campo gravitacional
  - Niveles de radiación
- **Modo Piloto Automático**: Navegación asistida con seguimiento automático de cámara
- **Sistema de Configuración**:
  - Ajuste de densidad de partículas
  - Activación/desactivación de efectos de curvatura
  - Control de efectos de sonido
  - Desenfoque de movimiento
  - Cámara automática

### 🎨 Diseño y UX

- **Interfaz Glassmorphism**: Paneles con efecto de vidrio esmerilado
- **Tema Oscuro Espacial**: Paleta de colores inspirada en el cosmos
- **Animaciones Fluidas**: Transiciones suaves y efectos visuales
- **Diseño Responsive**: Adaptable a diferentes tamaños de pantalla
- **Efectos Visuales**:
  - Efecto de curvatura espacial durante el viaje
  - Iluminación dinámica con luces de colores
  - Brillo y efectos de neón
  - Sistema de notificaciones

## 🛠️ Tecnologías Utilizadas

- **Three.js r128**: Motor de renderizado 3D
- **WebGL**: Aceleración por hardware para gráficos
- **Tailwind CSS**: Framework CSS utility-first
- **Font Awesome 6.4.0**: Iconografía
- **OrbitControls**: Control de cámara interactivo
- **HTML5 Canvas**: Renderizado de gráficos
- **JavaScript ES6+**: Lógica de la aplicación

## 🎯 Controles

| Control | Función |
|---------|---------|
| **▶️ Iniciar** | Comienza el viaje a través del agujero de gusano |
| **🔄 Reiniciar** | Restablece la simulación al estado inicial |
| **🤖 Piloto Automático** | Activa/desactiva la navegación automática |
| **✨ Efectos** | Abre el panel de configuración de efectos |
| **ℹ️ Información** | Muestra información sobre la aplicación |
| **🗺️ Destinos** | Selecciona un destino cósmico |
| **Ratón** | Arrastra para rotar la cámara (OrbitControls) |
| **Rueda del Ratón** | Zoom in/out |

## 📊 Parámetros de Simulación

La simulación calcula y muestra en tiempo real:

- **Velocidad de Curvatura**: Factor de velocidad warp (0.7x - 3.0x)
- **Distancia**: Distancia recorrida en años luz (1.4 - 10.0 AL)
- **Dilatación Temporal**: Factor de dilatación relativista (3.2x - 10.0x)
- **Estabilidad del Agujero**: Estado del agujero de gusano (Óptima/Estable/Fluctuante)
- **Campo Gravitacional**: Estado del campo (Equilibrado/Variable/Inestable)
- **Niveles de Radiación**: Intensidad de radiación cósmica (Bajo/Moderado/Alto)

## 🎓 Conceptos Científicos

Este simulador está inspirado en conceptos de la física teórica:

- **Agujero de Gusano (Wormhole)**: Puente teórico en el espacio-tiempo que conecta dos regiones distantes
- **Dilatación Temporal**: Efecto predicho por la relatividad especial donde el tiempo se ralentiza a altas velocidades
- **Lente Gravitacional**: Desviación de la luz por campos gravitacionales intensos
- **Curvatura Espaciotemporal**: Concepto de la relatividad general donde la masa y energía curvan el espacio-tiempo

> **Nota**: Esta es una simulación visual y educativa. Los valores y efectos mostrados son aproximaciones artísticas de conceptos teóricos.

## 📁 Estructura del Proyecto

```
spacetravel/
│
├── index.html          # Archivo principal de la aplicación
├── style.css           # Estilos adicionales (si los hay)
├── README.md           # Este archivo
└── .gitattributes      # Configuración de Git LFS
```

## 🔧 Configuración Avanzada

### Ajustar Densidad de Partículas

En el modal de configuración, puedes ajustar la densidad de partículas de 1 a 100. Valores más altos aumentan el número de partículas visuales pero pueden afectar el rendimiento.

### Personalizar Destinos

Los destinos están definidos en el código JavaScript. Puedes agregar nuevos destinos modificando el objeto `destinations` en el código.

## 🌐 Compatibilidad

- ✅ Chrome/Edge (recomendado)
- ✅ Firefox
- ✅ Safari
- ✅ Opera
- ⚠️ Requiere WebGL 2.0 para mejor rendimiento

## 📝 Versión

**Versión Actual**: 2.1  
**Motor de Física Cuántica**: v3.4

## 👨‍💻 Desarrollo

### Créditos

Desarrollado por **Waveframe Studio**  
[🌐 Sitio Web](https://waveframe.com.ar/)

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. 


## 🔮 Futuras Mejoras

- [ ] Implementación de efectos de sonido con Web Audio API
- [ ] Más destinos cósmicos
- [ ] Modo VR/AR
- [ ] Exportación de capturas de pantalla
- [ ] Sistema de logros
- [ ] Modo multijugador
- [ ] Física más realista basada en ecuaciones de Einstein

---

<div align="center">

**Hecho con ❤️ y 🌌 por Waveframe Studio**

⭐ Si te gusta este proyecto, ¡dale una estrella!

</div>

