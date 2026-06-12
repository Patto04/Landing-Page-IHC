# NavVision
AccesiRuta es el producto principal de **NavVision**, una solución digital desarrollada por estudiantes de Ingeniería de Software e Ingeniería de Sistemas de Información de la Universidad Peruana de Ciencias Aplicadas (UPC).

La plataforma está diseñada para transformar la movilidad urbana de personas con discapacidad motriz y visual en entornos urbanos complejos como Lima, pasando de una navegación convencional e incierta a un modelo de desplazamiento inteligente, seguro y basado en datos reales de accesibilidad.

---

## 🚀 Características Principales (Features)

* **Enrutamiento Preventivo y Accesible:** Motor de navegación especializado que calcula trayectorias óptimas filtrando según las necesidades específicas del usuario (rampas, veredas amplias, cruces seguros y semáforos sonoros).
* **Reportes Colaborativos:** Sistema optimizado para que la comunidad registre barreras físicas o incidencias en la infraestructura pública en menos de 30 segundos.
* **Alertas en Tiempo Real:** Notificaciones instantáneas sobre obstáculos provisionales, zonas de construcción o veredas/rampas obstruidas detectadas en la ruta.
* **Asistente de Voz Inclusivo:** Guiado descriptivo detallado diseñado específicamente para que personas con discapacidad visual naveguen de forma autónoma sin depender constantemente de mirar la pantalla.
* **Interfaz Adaptativa y Accesible:** Diseño que cumple con las pautas WCAG, ofreciendo alto contraste, navegación simplificada y compatibilidad total con lectores de pantalla (como TalkBack o VoiceOver).
* **Validación Comunitaria (Nivel de Confianza):** Muestra el nivel de verificación de los reportes por parte de otros usuarios para garantizar la veracidad de los datos cartográficos.

---

## 🛠️ Arquitectura y Tecnologías Propuestas

El ecosistema de la solución se compone de una **Plataforma Web Progresiva (PWA)** y aplicaciones móviles nativas/híbridas que interactúan con un backend escalable:

* **Frontend (Web & PWA):** Interfaz responsive estructurada con guías de estilo para pantallas Desktop y Mobile.
* **Aplicaciones Móviles:** Diseñadas bajo los lineamientos de Material Design (Android) y Human Interface Guidelines (iOS) para optimizar el uso de batería y asegurar accesos rápidos durante el tránsito.
* **Servicios Core:**
    * Motor de enrutamiento geoespacial.
    * Base de datos georreferenciada (PostgreSQL / PostGIS / MongoDB).
    * Seguridad y Despliegue en la nube (AWS / Azure) con encriptación SSL y protección estricta de datos de ubicación.

---

## 📁 Estructura del Proyecto (Módulos de Navegación)

El sistema utiliza un modelo de arquitectura de información jerárquico y simplificado con un *Bottom Navigation* enfocado en reducir la carga cognitiva:

1.  **Inicio / Dashboard:** Resumen de zonas y accesos directos.
2.  **Buscar Ruta:** Panel de mapas para ingresar orígenes y destinos con filtros de accesibilidad seleccionables.
3.  **Reportes:** Formulario geolocalizado rápido para registrar incidencias urbanas.
4.  **Alertas:** Historial y visualización cercana de riesgos comunitarios ordenados por fecha y cercanía.
5.  **Perfil / Preferencias:** Configuración específica del tipo de discapacidad (motriz o visual) y ajustes de asistencia por voz.

---

## 👥 Equipo de Desarrollo (NavVision)

* **Aranda Camayo, Gonzalo Alberto** (U202410774) - Ingeniería de Sistemas de Información
* **Morocho Pinedo, Mariana Hortencia** (U202411521) - Ingeniería de Software
* **Paredes Ortega, Cristhian** (U202122399) - Ingeniería de Sistemas de Información
* **Quispe Palomino, Tony Jhunior** (U20241F714) - Ingeniería de Software
* **Ramos Alvarez, Mauricio Sebastian** (U20231D514) - Ingeniería de Software
* **Rengifo Lozano, David** (U202221022) - Ingeniería de Software

**Docente a cargo:** Requejo Chaname Walter Juan
**Ciclo Académico:** 2026-01 (IHC y Tecnologías Móviles)