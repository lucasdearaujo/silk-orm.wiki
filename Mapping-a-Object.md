```php
<?php

/**
 * Classe de administrador
 * @configure {"table", "cad_administrator"}
 * @configure {"primary_key", "idadministrator"}
 */
class Administrator extends Silk\Model\Mappable
{
   /**
    * @configure {"alias":"idadministrator"}
    */
   private $id;
}
```