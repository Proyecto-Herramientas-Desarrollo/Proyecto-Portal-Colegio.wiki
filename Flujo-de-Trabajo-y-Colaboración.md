En el desarrollo de software moderno, escribir código es solo una parte del proceso. Para mantener la cohesión del equipo y la integridad del repositorio, el "Proyecto Portal Colegio" se rige bajo una rigurosa cultura de control de versiones y aseguramiento de calidad (QA).

## 🌿 Estrategia de Ramificación (Git Flow Adaptado)
Para evitar conflictos de integración y garantizar que el producto final esté libre de regresiones críticas, empleamos una estrategia de ramas estructurada:
* `main`: Es la línea base de producción. Representa el estado más estable y auditado del proyecto. Todo código en esta rama está listo para ser desplegado a los usuarios finales.
* `develop`: Entorno de prueba o *Staging*. Aquí se consolidan todas las nuevas implementaciones para verificar su compatibilidad y funcionamiento conjunto antes del lanzamiento oficial.
* `feature/nombre-funcionalidad`: Ramas efímeras creadas a partir de `develop` para aislar el desarrollo de nuevas vistas o lógicas (Ej. `feature/vista-cursos`).
* `bugfix/descripcion-error`: Ramas destinadas exclusivamente a la aplicación de parches y resolución de fallos identificados en fases de prueba.

## 🔍 Revisiones de Código (Code Review) y Pull Requests
La regla de oro del repositorio es la protección de la rama principal: **Ningún cambio se fusiona directamente a `main` o `develop`.**
El ciclo de vida de una contribución es el siguiente:
1. El desarrollador finaliza su tarea en su rama local y la empuja (`push`) al repositorio remoto.
2. Se apertura un **Pull Request (PR)** documentando exhaustivamente qué problema resuelve y qué archivos fueron modificados.
3. Se requiere la revisión por pares (*Peer Review*). Al menos un miembro distinto del equipo debe auditar el código para validar buenas prácticas, rendimiento y seguridad antes de aprobar el *Merge*.

## 💬 Semántica y Convención de Commits
Para mantener una trazabilidad impecable en el historial del proyecto, utilizamos *Conventional Commits*. Esto facilita la lectura y la generación automática de notas de la versión (*Changelogs*):
* **Feature:** Para adiciones de nueva funcionalidad *(Ej. Feature: Implementada tabla de horario dinámico)*.
* **Fix:** Para soluciones a bugs o comportamientos anómalos *(Ej. Fix: Solucionado desbordamiento visual en contenedor de Login)*.
* **Docs:** Para mantenimiento de la presente Wiki o archivos README.
* **Refactor:** Para mejoras en la estructura del código que no alteran el comportamiento final.

## ⚙️ Integración y Despliegue Continuo (CI/CD)
En línea con la filosofía DevOps, hemos automatizado la entrega de valor al cliente. Gracias a la configuración de nuestro archivo de flujo de trabajo `.github/workflows/deploy.yml`, cada vez que un Pull Request es aprobado y fusionado en la rama `main`, los servidores de **GitHub Actions** toman el control. El sistema ejecuta el comando de compilación estricta de Angular (`ng build`) y publica de manera autónoma los artefactos estáticos resultantes en **GitHub Pages**, garantizando que la versión en vivo de la aplicación esté siempre actualizada en cuestión de segundos, sin intervención manual.