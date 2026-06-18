 Flujo de Trabajo y Colaboración

Para mantener la integridad del código fuente, el equipo de desarrollo sigue estrictas normas de control de versiones. 

 Estrategia de Ramas (Git Flow)
main: Rama de producción. Contiene código 100% estable.
develop: Rama de integración donde se unen las nuevas características antes de pasar a producción.
feature/: Ramas de desarrollo temporal (Ej. feature/vista-cursos).
bugfix/: Ramas destinadas a solucionar errores específicos.

 Pull Requests (PR) y Code Review
Ningún cambio se fusiona directamente a main o develop. Todo desarrollador debe:
1. Subir su rama al repositorio remoto.
2. Abrir un Pull Request detallando los cambios.
3. Esperar la validación y aprobación (Code Review) de al menos otro compañero del equipo antes de realizar el Merge.

 Convención de Commits
Los mensajes de commit deben ser descriptivos y usar los siguientes prefijos para organizar el historial:
Feature: Para nuevas funcionalidades (Ej. Feature: Implementada tabla de horario).
Fix: Para corrección de errores (Ej. Fix: Solucionado error visual en el Login).
Docs: Para actualizaciones en la documentación o el README.