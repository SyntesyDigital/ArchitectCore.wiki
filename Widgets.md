### Crear un widget

php artisan architect:widget-create [Nombre del widget]

### Configurar los campos de un widget

Los archivos de los widgets se encuentran dentro de la carpeta **widgets/** a la raiz del proyecto.
Solo se trata de editar la variable $fields :

`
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
`