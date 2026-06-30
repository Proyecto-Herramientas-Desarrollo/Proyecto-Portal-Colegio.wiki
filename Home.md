# 🏫 Bienvenidos al Proyecto Portal Colegio

<img width="942" height="455" alt="Dashboard" src="https://github.com/user-attachments/assets/432b0984-7d73-46c6-956d-44fc5c58f841" />

Bienvenidos a la documentación oficial del **Proyecto Portal Colegio**, una solución de software integral orientada a la modernización y transformación digital de las instituciones educativas. 

## 📖 Contexto y Justificación del Proyecto
En la actualidad, la gestión de la información escolar requiere herramientas que garanticen inmediatez, seguridad y alta disponibilidad. Este sistema nace con la premisa de sustituir los procesos manuales y descentralizados por un entorno web unificado. Al centralizar la información escolar, se reducen drásticamente los tiempos de respuesta administrativos y se fomenta una comunicación más transparente entre la institución, los docentes y el alumnado.

## 🎯 Objetivos del Sistema
* **Objetivo General:** Desarrollar e implementar una plataforma web escalable que optimice los flujos de información académica y administrativa, brindando una experiencia de usuario (UX) intuitiva y eficiente.
* **Objetivos Específicos:**
  * Proveer a los estudiantes de un portal de autogestión para el seguimiento en tiempo real de su rendimiento, asistencia y obligaciones financieras.
  * Dotar al cuerpo docente de herramientas digitales ágiles para la administración de sus aulas y el registro de incidencias académicas.
  * Garantizar la integridad y confidencialidad de los datos mediante protocolos de autenticación robustos.

## 🚀 Alcance y Módulos Principales
El portal ha sido sectorizado bajo un modelo de control de acceso basado en roles (RBAC - Role-Based Access Control), habilitando las siguientes interfaces funcionales:

* 🎓 **Módulo de Alumnos:** Entorno de seguimiento académico integral. Incluye la visualización dinámica de la malla horaria, inspección detallada de sílabos por curso, auditoría del historial de calificaciones y un submódulo de finanzas para el control del estado de cuenta.
* 👨‍🏫 **Módulo de Docentes:** Panel de administración operativa que permite a los catedráticos visualizar su carga lectiva, gestionar las aulas asignadas y ejecutar el control de asistencia de manera sincronizada con la base de datos.
* 🔒 **Seguridad y Autenticación:** Módulo transversal encargado de la validación de credenciales, encriptación de sesiones y protección de rutas privadas contra accesos no autorizados.

## 💻 Stack Tecnológico
La plataforma ha sido construida bajo el paradigma de *Single Page Application* (SPA), garantizando transiciones fluidas sin recargas de página que degraden la experiencia del usuario.
* **Frontend:** Angular 17+ (Framework progresivo estructurado en Standalone Components) y TypeScript para un tipado estricto que previene errores en tiempo de compilación.
* **Diseño UI/UX:** CSS3 puro combinado con el sistema de grillas y utilidades de Bootstrap 5, asegurando un diseño 100% *Responsive* adaptable a cualquier dispositivo móvil o de escritorio.
* **Backend y Persistencia de Datos:** Arquitectura *Serverless* impulsada por Supabase (PostgreSQL), proveyendo una base de datos relacional robusta en la nube con capacidades de respuesta en tiempo real.

> *Desarrollado y documentado para el curso de Herramientas de Desarrollo, aplicando metodologías ágiles y buenas prácticas de ingeniería de software.*