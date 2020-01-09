## Como añadir un elemento menu ##

Dentro del archivo Modules/[name]/Config/menu.php (crearlo si no existe), añadir: \
<?php <br />
<br />
return [ <br />
  [ <br />
      'route' => 'orders.index', <br />
      'label' => 'backend::orders.orders', <br />
      'patterns' => [ <br />
          'architect/petite-grenouille*', <br />
      ], <br />
      'roles' => ['admin'], <br />
  ], <br />
<br />
  [ <br />
      'disabled' => 'medias.index', <br />
  ], <br />
]; <br />
<br />
***
## Como quitar un elemento menu ##

[ <br />
      'disabled' => 'medias.index', <br />
  ], <br />
