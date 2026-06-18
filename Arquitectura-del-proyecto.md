Arquitectura y Estructura del Código

El proyecto ha sido estructurado de forma modular para garantizar la escalabilidad y un fácil mantenimiento. A continuación, se detalla la organización del directorio `src/app/`:

Estructura de Directorios Principales

/auth
  Contiene la lógica de autenticación del sistema. Aquí se aloja el componente `login` para el acceso de los usuarios.

/dashboard
  Componente que actúa como panel de control principal tras iniciar sesión.

/pages/alumno
  Agrupa todas las vistas exclusivas para el rol de estudiante:
  /cursos: Catálogo y detalle de las materias asignadas.
  /finanzas: Estado de cuenta y pagos del alumno.
  /historial-escolar: Registro de notas y progreso académico.
  /horario: Malla horaria de clases.

/pages/docente
  Agrupa las vistas exclusivas para los profesores, comenzando por la gestión de /aulas.

/shared
  Recursos compartidos en toda la aplicación (componentes UI, notificaciones, perfil).
 /data/db.ts: Archivo fundamental que simula nuestra base de datos local para alimentar las vistas sin requerir un backend externo[cite: 1].