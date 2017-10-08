1. Bajar Node.js y npm. npm es el que gestiona los paquetes de javascript a requerir (similitud de maven en java) 
2. Abrir una consola de comandos e instalar el cliente de angular con el comando: 
npm install -g @angular/cli
3. Estando en la misma consola de comandos, ubicarse en la carpeta donde se tiene el proyecto y ejecutar el comando:
ng new my-app, esto creará un  nuevo proyecto Angular
4. Entrar a la aplicación creada y ejecutar el servidor o contenedor de la aplicación angular  con el comando: 
ng serve --open, este comando abrirá la aplicación en el navegador por el puerto 4200 (http://localhost:4200/)
5. Comenzar el servidor con el comando ng server open

Explicación de Estructura:
El proyecto tiene un index que no se debe modificar, excepto el titulo y la imagen, este llama al componente raíz de la aplicación y es el conjunto de archivos bajo el nombre app.* que se encuentran en la raíz de la carpeta app.
A partir de este contenedor empezamos a crear los módulos de la aplicación con el comando ng g m <<nombre del modulo>>, estando ubicados en la raíz de app.


![Estructura Proyecto](http://academia-binaria.com/content/images/2016/05/ng2-Arbol-de-componentes.jpg)
Referencia:
http://academia-binaria.com/hola-mundo-en-angular-2/