Instalación y Configuración Local

Esta guía detalla los pasos necesarios para desplegar el Proyecto Portal Colegio en un entorno de desarrollo local.

 Prerrequisitos
Antes de comenzar, asegúrate de tener instalado en tu sistema:
* [Node.js](https://nodejs.org/) (Versión recomendada LTS)
* [Angular CLI](https://angular.dev/tools/cli) (`npm install -g @angular/cli`)
* Git

 Pasos para la instalación

1. Clonar el repositorio
Descarga el código fuente a tu máquina local:
`git clone <URL_DEL_REPOSITORIO>`

2. Instalar las dependencias
Navega a la carpeta del proyecto e instala los paquetes de Node requeridos:
`cd Proyecto-Portal-Colegio`
`npm install`

3. Ejecutar el servidor de desarrollo
Levanta la aplicación en tu navegador:
`ng serve`

El sistema estará disponible en `http://localhost:4200/`. La aplicación se recargará automáticamente si realizas cambios en los archivos fuente.