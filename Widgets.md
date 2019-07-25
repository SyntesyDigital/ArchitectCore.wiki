### Crear un widget

php artisan architect:widget-create [Nombre del widget]

### Configurar los campos de un widget

Los archivos de los widgets se encuentran dentro de la carpeta **widgets/** a la raiz del proyecto.

Solo se trata de editar la variable $fields :
```
<?php

namespace Widgets\MyWidget;

use Modules\Architect\Widgets\Widget;
use Modules\Architect\Widgets\WidgetInterface;

class MyWidget extends Widget implements WidgetInterface
{
    /*
     *  Type of the widget
     */
    public $type = 'widget';

    /*
     *  Widget icon
     */
    public $icon = 'fa-th-list';

    /*
     *  Widget name
     */
    public $name = 'MyWidget';

    /*
     *  Widget react
     */
    public $widget = 'MyWidget';

    /*
     *  Widget activated settings
     */
    public $settings = [
        'htmlId',
        'htmlClass'
    ];

    public $fields = [
        'image' => 'Modules\Architect\Fields\Types\Image',
        'title' => 'Modules\Architect\Fields\Types\Text',
        'subtitle' => 'Modules\Architect\Fields\Types\Text'
    ];
}

?>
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