# 🏗️ Arquitectura y Estructura del Código

El proyecto ha sido estructurado de forma modular para garantizar la escalabilidad y un fácil mantenimiento. A continuación, se detalla la organización principal dentro del directorio `src/app/`:

## 📂 Estructura de Directorios

* 🔐 **`/auth`**: Contiene la lógica de autenticación del sistema. Aquí se aloja el componente `login` para el acceso seguro de los usuarios[cite: 2].
* 📊 **`/dashboard`**: Componente que actúa como panel de control principal tras iniciar sesión[cite: 2].
* 🎒 **`/pages/alumno`**: Agrupa todas las vistas exclusivas para el rol de estudiante[cite: 2]:
  * `/cursos`: Catálogo y detalle de las materias asignadas[cite: 2].
  * `/finanzas`: Estado de cuenta y pagos del alumno[cite: 2].
  * `/historial-escolar`: Registro de notas y progreso académico[cite: 2].
  * `/horario`: Malla horaria de clases[cite: 2].
* 📝 **`/pages/docente`**: Agrupa las vistas exclusivas para los profesores, comenzando por la gestión de `/aulas` para el registro de asistencias[cite: 2].
* 🧩 **`/shared`**: Recursos compartidos en toda la aplicación (componentes UI, notificaciones, perfil)[cite: 2].
  * `/data/db.ts`: Archivo heredado utilizado inicialmente para simular datos[cite: 2].
  * `/services/supabase.service.ts`: Archivo fundamental que gestiona la conexión real con nuestra base de datos en la nube.

!**Imagen de la estructura de la BD**