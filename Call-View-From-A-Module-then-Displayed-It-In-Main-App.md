Sometime we need to use a portion view from a module, then displayed it in main app view. So heres what you can do:

First, create a helper controller in within your Module:

```php
<?php

namespace Modules\MyModle\Controllers;
use Resources;

class ViewTemplate extends Resources\Controller
{
    public function header()
    {
        return $this->output('header', array(), true);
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