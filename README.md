# 🎣 CamPhishingWeb

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/jose-grito/CamPhishingWeb)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.7+-yellow.svg)](https://python.org)

> **Herramienta educativa para generación de URLs temporales y captura de cámara**

## 📋 Tabla de Contenidos

- [Descripción](#descripción)
- [Características](#características)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Instalación](#instalación)
- [Uso](#uso)
- [Funcionalidades](#funcionalidades)
- [Tecnologías](#tecnologías)
- [⚠️ Aviso Legal](#️-aviso-legal)
- [Contribuciones](#contribuciones)
- [Autor](#autor)
- [Licencia](#licencia)

## 📖 Descripción

**CamPhishingWeb** es una herramienta educativa que permite generar URLs temporales para demostrar vulnerabilidades de seguridad en solicitudes de permisos de cámara. Incluye una interfaz web clon del **ONPE** (Oficina Nacional de Procesos Electorales) como entorno de prueba.

> **⚠️ IMPORTANTE:** Esta herramienta es SOLO para fines educativos y de concienciación sobre seguridad informática.

## ✨ Características

- 🔗 **Generador de URLs temporales** con ngrok
- 📸 **Captura de cámara** con guardado local
- 🎣 **ONPE Campish** - Clon educativo de resultados electorales
- ✂️ **Acortador de URLs** personalizable
- 🖼️ **Galería de imágenes** con visualizador
- 🧹 **Limpieza de caché** integrada
- 🔐 **Sistema de login** simulado

## 📁 Estructura del Proyecto
CamPhishingWeb/
├── 📄 README.md
├── 📁 PaginaWeb/
│ ├── 📄 Index.html # Página principal
│ ├── 🎨 style.css # Estilos
│ ├── ⚡ script.js # Funcionalidades
│ └── 📁 onpe-campish/ # Clon educativo ONPE
│ ├── index.html
│ ├── styles-KXCRIIDK.css
│ ├── main-SYE35Y34.js
│ └── 🖼️ assets/
├── 📁 CamPhishingConsoleKali/ # Versión para Kali Linux
├── 📁 CamPhishingWebMovile/ # Versión móvil
└── 📁 .github/ # Workflows (eliminados por seguridad)

text

## 🚀 Instalación

### Requisitos previos

- Python 3.7 o superior
- Git
- Navegador web moderno

### Clonar el repositorio

```bash
git clone https://github.com/jose-grito/CamPhishingWeb.git
cd CamPhishingWeb
Instalar dependencias
bash
pip install -r requirements.txt
Nota: Si no hay requirements.txt, solo necesitas Python estándar

💻 Uso
Iniciar el servidor
bash
cd PaginaWeb
python -m http.server 8080
Acceder a la aplicación
text
http://localhost:8080/Index.html
Generar URL temporal
Haz clic en "Generar URL"

Copia el enlace generado

Comparte el enlace (solo para pruebas educativas)

Acceder a ONPE Campish
Haz clic en el botón "🎣 ONPE CAMPISH" en el panel izquierdo

🎯 Funcionalidades
Panel Izquierdo
🏠 Inicio - Enlace al foro

🧹 Limpiar Cache - Borra datos locales

🎣 ONPE CAMPISH - Clon educativo

Panel Derecho
🔗 Generador de URLs - Crea enlaces temporales

🖼️ Galería de Fotos - Visualiza capturas

✂️ Acortador de URLs - Personaliza enlaces

ONPE Campish
📊 Resultados electorales simulados

📸 Activación de cámara con efectos

💾 Guardado local de capturas

🐟 Mensajes de broma aleatorios

🛠️ Tecnologías
Tecnología	Uso
https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white	Estructura web
https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white	Estilos y diseño
https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black	Funcionalidades
https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white	Servidor local
https://img.shields.io/badge/FontAwesome-339AF0?logo=fontawesome&logoColor=white	Iconografía
⚠️ Aviso Legal
Esta herramienta es SOLO para fines educativos y de concienciación sobre seguridad informática.

❌ No utilizar para actividades maliciosas

❌ No utilizar sin consentimiento explícito

✅ Úsala solo en entornos controlados

✅ Respeta la privacidad de las personas

El autor no se hace responsable del mal uso de esta herramienta.

🤝 Contribuciones
Las contribuciones son bienvenidas. Para contribuir:

Haz un Fork del proyecto

Crea tu rama (git checkout -b feature/nueva-funcionalidad)

Haz commit de tus cambios (git commit -m 'Agrego nueva funcionalidad')

Haz push a la rama (git push origin feature/nueva-funcionalidad)

Abre un Pull Request

👤 Autor
José (jose-grito)

GitHub: @jose-grito

Proyecto: CamPhishingWeb

📄 Licencia
Este proyecto está bajo la licencia MIT. Consulta el archivo LICENSE para más detalles.

⭐ ¡No olvides darle una estrella al repositorio!
Desarrollado con fines educativos - Seguridad informática responsable

