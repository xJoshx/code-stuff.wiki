Bueno, aquí voy a explicar un poco mis metodologías de trabajo y mi forma de codificar
# Javascript/Angular

En Angular intento seguir siempre una estructura de ficheros bastante simple
* Assets
  * Aquí guardo los elementos externos y el código de la parte de cliente. Por ejemplo, bower_components, css, plugins de jquery... 
* Components
  * Aquí guardo los módulos que son específicos para una tarea y que no se van a reutilizar. Ejemplo: si estamos haciendo una aplicación que muestra una lista de tareas pendientes, aquí vendría el módulo que carga esa lista y la trabaja.
* Shared
  * En cambio, aquí vienen los elementos que se van a reutilizar en otras vistas. Por ejemplo, la sidebar, la topbar, ventanas modales, etc.
* App: el módulo de la app, donde se inyectan el resto de dependencias. 
* Index: la página inicial sobre la que se trabaja

Esto me permite una mayor escalabilidad ya que únicamente tengo que añadir el módulo que quiera a la carpeta correspondiente, con sus elementos e inyectarlo. También es una forma lógica y entendible de tener los elementos para mejorar el mantenimiento. Cada carpeta varía su contenido, pero una estructura común es tener el controlador y la vista o el modelo. También se puede guardar el scss en caso de que por ejemplo sea una ventana modal o algún componente con un estilo muy específico y que queramos reutilizar.

# PHP/Laravel

# Android

# iOS/Swift

# SASS/SCSS

# Alguna chorrada más