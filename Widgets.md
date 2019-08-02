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