Para asegurar que el "Proyecto Portal Colegio" sea un sistema altamente mantenible, escalable y tolerante a fallos, se ha adoptado una **Arquitectura Basada en Componentes** fuertemente modularizada. Esta decisión de diseño permite la reutilización de código (DRY - *Don't Repeat Yourself*) y facilita la incorporación de nuevas características en futuros ciclos de desarrollo.

A continuación, se desglosa la topología del directorio principal `src/app/`:

## 📂 Organización de Módulos Lógicos

* 🔐 **`/auth`**: Capa de seguridad perimetral de la aplicación. Contiene la lógica de autenticación, el manejo de *tokens* de sesión y el componente `login`. Este módulo es el guardián que determina si un usuario tiene los privilegios necesarios para ingresar al sistema central.
* 📊 **`/dashboard`**: Componente contenedor (*Layout*) que actúa como el panel de control principal (*Dashboard*). Su función es orquestar la navegación interna y proveer el marco visual (barras de navegación, menús laterales) una vez que la sesión ha sido validada.
* 🎒 **`/pages/alumno`**: Módulo encapsulado que agrupa el ecosistema de vistas para el estudiante. Al estar separado, permite una carga perezosa (*Lazy Loading*) si se requiere optimizar el rendimiento.
  * `/cursos`: Interfaz para el catálogo de materias y visualización de recursos didácticos.
  * `/finanzas`: Panel transaccional para la revisión de deudas y pagos.
  * `/historial-escolar`: Matriz de datos que consolida el progreso y rendimiento histórico del estudiante.
  * `/horario`: Representación gráfica bidimensional de la agenda académica semanal.
* 📝 **`/pages/docente`**: Segmento de la aplicación aislado para las operaciones del cuerpo docente. Inicia con el controlador de `/aulas`, diseñado para el registro ágil de asistencias interconectado con la base de datos central.

## 🧩 Capa de Servicios y Recursos Compartidos (`/shared`)

El directorio `/shared` es el núcleo de las dependencias transversales de la aplicación. Aquí residen los elementos que deben ser accesibles desde cualquier punto del sistema para evitar la duplicidad de lógica.
* **Componentes UI Compartidos:** Elementos visuales genéricos como modales de confirmación, alertas de notificación y tarjetas de perfil de usuario.
* **`/data/db.ts`**: Repositorio de datos estáticos en formato JSON (*Mock DB*). Fue crucial durante las primeras fases del desarrollo (*Prototipado*) para simular las respuestas del servidor y agilizar el diseño de las interfaces.
* **`/services/supabase.service.ts`**: La capa de infraestructura de datos. Este servicio actúa como un intermediario (*Middleware*) entre nuestro frontend en Angular y la base de datos PostgreSQL alojada en Supabase. Se encarga de instanciar el cliente, inyectar las credenciales de entorno y gestionar el ciclo de vida de las peticiones asíncronas (Promesas y Observables).