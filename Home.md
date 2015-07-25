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

Unos poquitos snippets de código:
```html
<!DOCTYPE html>
<html lang="en" ng-app="awesomeWebApp">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    ...
    <-- Meta etiquetas varias -->

    <title>World Domination Management WebApp</title>

    <!-- Bootstrap core CSS -->
    <link href="assets/css/bootstrap.css" rel="stylesheet">
    <!--external css-->
    <link href="assets/font-awesome/css/font-awesome.css" rel="stylesheet" />

    <!-- Estilos personalizados -->
    <link href="assets/css/style.css" rel="stylesheet">
    <link href="assets/css/style-responsive.css" rel="stylesheet">

    <!-- Compatibilidad con navegadores antiguos, esto por defecto te lo pone Initalizr, una herramienta que me encanta usar para tener una base de código bien estructurada en html --> 
    <!-- HTML5 shim and Respond.js IE8 support of HTML5 elements and media queries -->
    <!--[if lt IE 9]>
      <script src="https://oss.maxcdn.com/libs/html5shiv/3.7.0/html5shiv.js"></script>
      <script src="https://oss.maxcdn.com/libs/respond.js/1.4.2/respond.min.js"></script>
    <![endif]-->

    <!-- Angular y jQuery -->
    <script src="assets/js/jquery.js"></script>
    <script src="assets/bower_components/angular/angular.min.js"></script>
  </head>

  <!-- En este caso, uso una directiva de tipo atributo llamada theme para cargar dinámicamente temas, luego adjunto un poco de código para ver cómo estructuro las directivas -->
  <body theme>
    <!-- Se añade una precarga de la web -->
    <div id="loader-wrapper">
        <div id="loader"></div>
        <div class="loader-section section-left"></div>
        <div class="loader-section section-right"></div>
    </div>
    <!-- Fin de la precarga -->

  <!-- Las directivas que componen el núcleo de la app -->
  <section id="container">
      <topbar></topbar>
      <sidebar></sidebar>
      <section id="main-content">
          <section class="wrapper">
            <stats></stats>
            <todo-list></todo-list>
        </section>
      </section>
      <bottombar></bottombar>
  </section>

    <!-- Aquí viene el js, al final para optimizar la carga. Tengo pendiente aprender a usar RequireJS -->
    <script src="assets/js/bootstrap.min.js"></script>
    <script class="include" type="text/javascript" src="assets/js/jquery.xxx.1.5.js"></script>
    <script src="assets/js/jquery.scrollTo.min.js"></script>

    <!-- Los controladores de la app -->
    <script src="app.js"></script>
    <script src="assets/bower_components/ngBlabla/src/blabla.js"></script>
    <script src="assets/bower_components/ngUtil/util.js"></script>
    <script src="components/list/todoController.js"></script>
    <script src="shared/storageService/storageService.js"></script>
    <script src="shared/themes/themesLoaderController.js"></script>

    <!-- Los charts y el contorlador -->
    <script src="assets/js/stats/stats.min.js"></script>
    <script src="components/stats/statsController.js"></script>
    <script src="shared/sidebar/sidebarController.js"></script>
    <script src="shared/topbar/topbarController.js"></script>
    <script src="shared/bottombar/bottombarController.js"></script>

    <!-- Algunos scripts comunes para la página, por ejemplo, meter parámetros en chartist, inicializar nicecrolljs... -->
    <script src="assets/js/common-scripts.js"></script>

    <!-- En este caso, aquí controlo la precarga, es un caso muy concreto que lo requiere -->
    <script>
    $(document).ready(function() {
    	setTimeout(function(){
    		$('body').addClass('loaded');
    	}, 3000);
    });
    </script>

  </body>
</html>
```
Ahora un ejemplo de código puro Angular: 

```javascript
/*
  Con este controlador se actualizan los colores del tema de la página
  a los especificados por el cliente
*/
(function(){
    var app = angular.module("Themes", ["StorageService"]);

    app.controller("ThemesController", ["StorageManager", "$scope", function(StorageManager, $scope){
      /* Para optimizar la carga de contenido entre páginas, decidí usar un módulo que encontré que se llamaba ngStorage y me creé un servicio para mejorar su mantenibilidad. Su sintaxis era 100% angular (ej. $sessionStorage.foo = "" y bar = $sessionStorage.foo para recuperar, pero de esta forma para gente que tenga que tocar este código y no haya visto cómo funciona este módulo, es muy sencillo ya que simplemente son gets y sets de los atributos que yo haya decidido guardar y cargar. */

      this.titleColor = StorageManager.loadTitleColor();
      this.backgroundColor = StorageManager.loadBackgroundColor();
      this.sidebarColor = StorageManager.loadSidebarColor();

      /*
        Defino un json con los atributos del tema
      */
      $scope.json = {
            "theme": [
              {
                  "element": "body",
                  "attribute": "background-color",
                  "value": this.backgroundColor
              },
              {
                  "element": ".mainTitle",
                  "attribute": "color",
                  "value": this.titleColor
              },
              {
                  "element": "#sidebar",
                  "attribute": "background-color",
                  "value": this.sidebarColor
              }
              ...
          ]
      };

      /* En este caso de abajo lo acabé haciendo de una forma más artesanal, ya que el algoritmo de carga de directivas de Angular me impedía cargar correctamente los temas de forma dinámica, ya que algunas vistas no se habían cargado para cuando se ejecutaba este método, incluso ajustando su priority a MIN_SAFE_INTEGER */

      /*
      *  Asigna los valores del tema dado un json con n elementos
      *  @param json el json con los elementos y sus respectivos colores a editar
      */
      $scope.assignValues = function(){
        var style = "<style>"
          for(var i=0; i < $scope.json.theme.length; i++){
            var element = $scope.json.theme[i].element;
            var attribute = $scope.json.theme[i].attribute;
            var value = $scope.json.theme[i].value;
            style += element + "{" + attribute + ":#" + value + ";}";
        }
        style += "</style>";
        $("head").append(style);
      }
    }]);


    /* Este código es una aproximación inicial, no terminó de funcionar del todo bien. A nivel teórico debería funcionar, pero en la practica todavía no cargaba el tema en los elementos que se generaban al final */

    /*
    * Con esta directiva me aseguro de que se carga
    * siempre al final el tema, cuando el resto de elementos
    * del DOM se han generado
    */
    app.directive('theme', [function() {
      return {
        priority: Number.MIN_SAFE_INTEGER,
        restrict: 'A',
        controller: "ThemesController",
        link: function($scope) {
          $scope.assignValues();
        }
      };
    }]);
})();

```

Y bueno, un trozo de código de unos test que hice en Test Dome (esto es javascript puro). El ejercicio consistía en introducir una fecha con un formato y alterar su orden. Hice unos cuantos, pero tampoco quiero explayarme demasiado en js.

```javascript
function formatDate(userDate) {
   // format from M/D/YYYY to YYYYMMDD
  var date = [];
  date = userDate.split("/", 3);
  var strLength = userDate.length;
  var convertedDate = "";
  convertedDate += date[2];
  if(date[0].length == 1)
	convertedDate += "0" + date[0];
  else if(date[0].length == 2)
    convertedDate += date[0];
  
  if(date[1].length == 1)
	convertedDate += "0" + date[1];
  else if(date[1].length == 2)
    convertedDate += date[1];
  
  return convertedDate;
}
```
# PHP/Laravel

Un pedacito de php puro, también de Test Dome y luego un poco de laravel. Aquí la arquitectura es mvc al 100%, y no te deja mucho margen a la imaginación.

## PHP

```php
class Palindrome
{
    public static function isPalindrome($str)
    {
return self::check($str);
    }
    
    public static function check($str){
        $a = strtolower($str);
        
        $conservar = '0-9a-z';
        $regex = sprintf('~[^%s]++~i', $conservar);
        $a = preg_replace($regex, '', $a);
        $b = strrev($a);
        
        if($a == $b)
       return true;            
        else
        return false;
   }
}
```

## Laravel
### En este caso es crear un excel con algunos usuarios la bdd

```php
<?php

class ExcelController extends Controller {

  public function makeExcel() {

    //Dado un array con las columnas que se quiere exportar el excel,
    //Se hace la consulta
    $columns = array(
      'worldDominationTable.id',
      'worldDominationTable.name',
      'worldDominationTable.surname',
      'worldDominationTable.email'
    );

    //Si se pasa 1 o más columnas se crea la consulta
    if(sizeof($columns)> 0){
      $select = $columns[0];
      for ($i = 1; $i <sizeof($columns); $i++) {
        $select .= ", $columnsToShow[$i]";
      }
    }

    $users = DB::table('worldDominationTable')
      ->select(DB::raw("$select"))
      ->get();

    //Si la consulta obtiene alguna fila, se crea el excel
    if(sizeof($users) > 0){
      //Se inyectan dependencias
      $excel = App::make('excel');

      Excel::create('Users', function($excel) use($users, $columnsToShow) {
        $excel->sheet('Users', function($sheet) use($users, $columnsToShow) {

          $arrayManager = new ArrayManager();

          //Se obtienen las keys
          $headers = $arrayManager->getKeys($users);
          //Se crea un array con los usuarios
          $excel  = $arrayManager->createArray($headers, $users);
          //Se crea el excel
          $sheet->fromArray($excel, null, 'A1', true, false);
          //Se ponen los headers
          $sheet->prependRow(1, $headers);

          //Formato: Helvetica 14px
          $sheet->setStyle(array(
            'font' => array(
            'name'      =>  'Helvetica Neue',
            'size'      =>  14
            )
          ));

          //El encabezado en negrita
          $sheet->cells('A1:O1', function($cells) {
            $cells->setFontWeight('bold');
          });

        });
      })->download('xls');

      return Response::json(array('success' => true));
    }else{
      return Response::json(array('success' => false));
    }
  }
}
```
# Android
## Un método para filtrar una lista de usuarios

```java
    public void filter(String charText) throws JSONException {
        charText = charText.toLowerCase(Locale.getDefault());
        String fullname;
        usersList.clear();
        if (charText.length() == 0) {
            usersList.addAll(arraylist);
        }
        else{
            for(int i=0; i<arraylist.size(); i++){
                fullname = arraylist.get(i).getString("name").toLowerCase(Locale.getDefault()) +" "+ arraylist.get(i).getString("surname").toLowerCase(Locale.getDefault());
                if (fullname.contains(charText)){
                    usersList.add(arraylist.get(i));
                }
                else if (arraylist.get(i).getString("email").toLowerCase(Locale.getDefault()).contains(charText)){
                    usersList.add(arraylist.get(i));
                }
                else if (arraylist.get(i).getString("code").toLowerCase(Locale.getDefault()).contains(charText)){
                    usersList.add(arraylist.get(i));
                }
            }
        }
        notifyDataSetChanged();
    }
```
# iOS
## Generar petición para el login y guardar los elementos recibidos

```objective-c
- (NSMutableURLRequest*)GenerateRequest: (NSString *) Url : (NSString *) Post {
    
    NSString *post = Post;
    NSURL *url = [NSURL URLWithString:Url];
    
    NSData *postData = [post dataUsingEncoding:NSASCIIStringEncoding allowLossyConversion:YES];
    
    NSString *postLength = [NSString stringWithFormat:@"%lu", (unsigned long)[postData length]];
    
    NSMutableURLRequest *request = [[NSMutableURLRequest alloc] init];
    
    [request setURL:url];
    [request setHTTPMethod:@"POST"];
    [request setValue:postLength forHTTPHeaderField:@"Content-Length"];
    [request setValue:@"application/json" forHTTPHeaderField:@"Accept"];
    [request setValue:@"application/x-www-form-urlencoded" forHTTPHeaderField:@"Content-Type"];
    [request setHTTPBody:postData];
    
    return request;
}

- (void)saveData: (NSData *) DataReceived {
    NSError *error = nil;
    NSDictionary *UserPreferences = [NSJSONSerialization
                              JSONObjectWithData:DataReceived
                              options:NSJSONReadingMutableContainers
                              error:&error];
    
    NSUserDefaults *defaults = [NSUserDefaults standardUserDefaults];
    
    [defaults setObject:UserPreferences forKey:@"UserPreferences"];
    
    [defaults synchronize];
}
```
# SASS/SCSS

Me gusta sobre todo crear un partial maestro donde voy cargando todo lo que necesite, y ese es el que le importo en el estilo principal, normalmente style.scss o algo así

```scss
//Import the colors and the typefaces
@import "colors";
@import "typefaces";

//Bourbon framework
@import "bourbon/bourbon";
@import "base/base";
@import "neat/neat";

//Import the rest of the elements
@import "stats";
```

También me gusta por ejemplo, definir todos los elementos que voy a usar en un partial, y ahí asignarlos como crea conveniente a otra variable que será la que se use en el código. Así puedo gestionar de forma muy rápida cambios en todo el tema, por ejemplo un color. Snippet: 

```scss
$orange: #E8940C;
$red: #E82C0C;
$yellow: #CFFF0D;
$green: #00B233;
$black: #292a2c;

//Acentos
$color_accent: $green;
$color_accent_secondary: $red;

//Títulos
$color_title: $black;
$color_title_secondary: $green;

//Barras
$color_bar_main: $yellow;
$color_bar_secondary: $orange;
```

Y también pongo los mixins que crea conveniente:

```scss
//Métodos para aplicar colores
@mixin font-border($font, $border){
    color: $font;
    border-color: $border;
}

@mixin font-background($font, $background){
    color: $font;
    background-color: $background;
}

@mixin font-background-border($font, $background, $border){
    color: $font;
    background-color: $background;
    border-color: $border;
}
```