# Latte & Closet — Web & Podcast Platform (Case Study)

> **Estado:** Proyecto activo en producción entre 2019 y 2024.  
> **URL histórica:** `latteancloset.com`

## Resumen del Proyecto

**Latte & Closet** fue una plataforma digital y blog vinculada a un podcast sobre moda, estilo de vida y cultura, que fundé, desarrollé y mantuve en producción durante **5 años (2019–2024)**. 

Aunque el proyecto se construyó inicialmente sobre WordPress para agilizar el lanzamiento y la gestión editorial, el crecimiento de la audiencia y las necesidades específicas del podcast me llevaron a intervenir directamente a nivel de código, infraestructura y optimización web mucho antes de iniciar mi formación intensiva en desarrollo de software en **42**.

---

## Stack Técnico y Herramientas

* **CMS y Backend:** WordPress, PHP (personalización de *Child Theme* y `functions.php`).
* **Frontend:** HTML5, CSS3 (estilos personalizados y diseño *responsive*), JavaScript.
* **Podcast y Distribución:** Integración de feeds RSS, reproductores de audio embebidos y sincronización con plataformas (Spotify, Apple Podcasts, iVoox).
* **Infraestructura y Rendimiento:** Gestión de hosting, certificados SSL, configuración de caché, optimización de base de datos (MySQL) y mejora de *Core Web Vitals* / SEO técnico.

---

## Retos Técnicos y Soluciones Implementadas

Durante los 5 años de operación, asumí la responsabilidad técnica completa del ciclo de vida del producto:

* **Personalización más allá de las plantillas:** Creación y modificación de estilos CSS y fragmentos en PHP para adaptar la interfaz visual a la identidad de marca sin depender exclusivamente de constructores visuales pesados.
* **Integración del ecosistema Podcast:** Automatización y maquetación de las entradas de cada episodio para facilitar la escucha directa desde la web y mejorar la retención de usuarios.
* **Optimización de rendimiento (WPO) y SEO:** Reducción de tiempos de carga mediante compresión de recursos, gestión de caché y limpieza de scripts innecesarios, logrando mantener un tráfico orgánico estable durante años.
* **Mantenimiento, seguridad y migraciones:** Gestión de copias de seguridad, actualización de entornos, resolución de conflictos entre dependencias y mitigación de vulnerabilidades comunes en entornos en producción.

---

## Estructura de este Repositorio

Para mantener el repositorio limpio y relevante, **no se incluye el código fuente del núcleo de WordPress ni de plugins de terceros**. Aquí encontrarás únicamente los recursos propios y documentación técnica:

```text
├── custom-code/          # Snippets de PHP (functions.php) y hojas de estilo CSS propias
├── assets/               # Capturas de pantalla de la interfaz y arquitectura
└── README.md             # Documentación y estudio de caso del proyecto
