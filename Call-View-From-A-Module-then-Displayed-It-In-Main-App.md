Sometime we need to use a portion view from a module, then displayed it in main app view. So heres what you can do:

First, create a helper controller in within your Module:

```php
<?php

namespace Modules\MyModle\Controllers;
use Resources;

class ViewTemplate extends Resources\Controller
{
    private static $instance = false;

    public function header()
    {
        return $this->output('header', array(), true);
    }

    public static function __callStatic($name, $arguments)
    {
        if( ! self::$instance )
            self::$instance = new ViewTemplate;

        return call_user_func_array(array(self::$instance, $name), $arguments);
    }
}
```

Then call this helper controller from your main app view file:

```html
<html>
<head></head>
<body>
<?=\Modules\MyModle\Controllers\ViewTemplate::header()?>
</body>
</html>
```