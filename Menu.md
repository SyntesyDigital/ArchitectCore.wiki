## Como añadir un elemento menu ##

Dentro del archivo Modules/[name]/Config/menu.php (crearlo si no existe), añadir : 

<?php

return [
**  [**
      **'route' => 'orders.index',**
      **'label' => 'backend::orders.orders',**
      **'patterns' => [**
          **'architect/petite-grenouille*',**
      **],**
      **'roles' => ['admin'],**
  **],**

  [
      'disabled' => 'medias.index',
  ],
];



## Como quitar un elemento menu ##

Dentro del archivo Modules/[name]/Config/menu.php 

<?php

return [
  [
      'route' => 'orders.index',
      'label' => 'backend::orders.orders',
      'patterns' => [
          'architect/petite-grenouille*',
      ],
      'roles' => ['admin'],
  ],

  **[**
      **'disabled' => 'medias.index',**
  **],**
];
