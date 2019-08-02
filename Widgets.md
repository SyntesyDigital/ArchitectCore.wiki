### Crear un widget

php artisan architect:widget-create [Nombre del widget]

### Configurar los campos de un widget

Los archivos de los widgets se encuentran dentro de la carpeta **widgets/** a la raiz del proyecto.

Solo se trata de editar la variable $fields :
```
<?php

namespace Widgets\{name};

use Modules\Architect\Widgets\Widget;
use Modules\Architect\Widgets\WidgetInterface;

class {name} extends Widget implements WidgetInterface
{
    /*
     *  Type of the widget. 'widget' or 'widget-list'
     */
    public $type = 'widget';

    /*
     *  Widget icon
     */
    public $icon = 'fa-th-list';

    /*
     *  Widget name
     */
    public $name = '{name}';

    /*
     *  Widget react when $type == 'widget-list'
     */
    public $widget = '{name}';

    /*
    *   Widget component. Constant only when not list type
    */
    public $component = 'CommonWidget';


    /*
    * Fields of the widget.
    */
    public $fields = [
        //'title' => 'Modules\Architect\Fields\Types\Text',
        //'subtitle' => 'Modules\Architect\Fields\Types\Text',
        //'image' => 'Modules\Architect\Fields\Types\Image',
        //'link' => 'Modules\Architect\Fields\Types\Link',
        //'url' => 'Modules\Architect\Fields\Types\Url',
        //'contents' => 'Modules\Architect\Fields\Types\Contents'
    ];

    /*
    *   Widget rules for validation purpose
    */
    public $rules = [
        'required'
    ];

    /*
    *   Hidden at Architect Moal. Useful when only a subwidget of a list.
    *   Or when disabled for developement.
    */
    public $hidden = false;

    /*
     *  Widget activated settings
     */
    public $settings = [
        'htmlId',
        'htmlClass',
        //'cropsAllowed',
        //'typologyAllowed',
        //'height',
        //'itemsPerPage'
    ];

    /*
    * Default settings merged initially
    */
    public $defaultSettings = [
      //'typologyAllowed' => 1
    ];
}

?>

```
### Widgets basicos

Son los widgets que contienen fields basicos con configuración.
Se indica con 

```
public $type = 'widget';
```

Y indicar el widget no es neceario. 
```
public $widget = '{name}';
```

Para el blade.php se puede acceder a la información directamente con el $field.
Y se puede usar los partials para incluir directamente el field segun su tipo : 

```
@include('front::partials.fields.'.$field['fields'][0]['type'],
            [
              "field" => $field['fields'][0],
              "settings" => $settings,
              "div" => false
            ]
          )
```

### Widgets de tipo lista

Es un widget compuesto por una lista de Widgets. 
Primero es necesario indicar el widget que lo va a componer. 
Por ejemplo podemos crear un widget con nombre "Item" que contiene dos fields, title y image.

Ahora podemos crear un nuevo widget con nombre "ListItems" que se define :

Es de tipo lista : 
```
public $type = 'widget-list';
```
Se compone con el widget con nombre Item
```
public $widget = 'Item';
```

Para un widget de tipo lista no es necesario indicar los fields. 

A nivel del blade se puede acceder a la información de la siguiente forma : 

```
@foreach($field['value'] as $index => $widget)
  {{-- Loading images in background --}}
  <div id="preload">
    <img src="{{get_image_url($widget['fields'][0])}}" />
  </div>
@endforeach

```

La variable $widget se comporta como un widget basico, asi que es posible recorrer sus fields de la misma forma que un widget basico.

A veces interesa que el que widget basico no aparezca como opción en la modal del Page Builder, para ello se puede ocultar : 

```
public $hidden = true;
```

### Helpers 

A veces es interesante recuperar la información directamente de un field, sin necesidad del partial. 
Para ello hay creados unos helpers disponibles en ArchitectFront.

/Front/Helpers/fields.php

- get_image_url
- get_link_url
- get_link_title

### Acceder a la información del contenido

Desde el widget es posible tener acceso al contenido de la siguiente manera : 

````
$content->getFieldValue('title')
````
Ejemplo de una cabecera:

```
<section id="story-intro" class="about-intro {{$field['settings']['htmlClass'] or ''}}">
  <div class="container">
    <div class="row story-title">
      <div class="col-xs-12 col-md-12">
        <h1>{{$content->getFieldValue('title')}}</h1>
      </div>
    </div>
    <div class="row story-description">
      <div class="col-xs-12 col-md-12">
        {!! $content->getFieldValue('description') !!}
      </div>
    </div>
  </div>
</section>

```

### Custom widget con ReactJS

Por defecto la commanda (php artisan architect:widget-create) crea un componente React con el codigo parecido : 

```
import React, { Component } from 'react';
import ReactDOM from 'react-dom';

export default class MyWidget extends Component {
    render() {
        return (
            <div className="container">
                <div className="row justify-content-center">
                    <div className="col-md-8">
                        <div className="card">
                            <div className="card-header">Example Component</div>

                            <div className="card-body">
                                Im an example!
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        );
    }
}

if (document.getElementById('MyWidget')) {
    ReactDOM.render(<MyWidget />, document.getElementById('MyWidget'));
}
```

Luego este componente se compila usando **npm run watch**.

### Los assets de los widgets

"npm run watch" compila los archivos de los widgets dentro de la carpeta **public/widgets/**.

### Borrar un widget

php artisan architect:widget-delete [Nombre del widget]