A model is only called from a Module. So to extend a model you will first have to extend the module. And from there just call your new model which extends the default one.

```php
<?php

namespace App\Models;

use Thorazine\Hack\Models\Carousel as BaseCarousel;

class Carousel extends BaseCarousel
{
    /**
     * Constructor
     */
    public function __construct()
    {
        parent::__construct();
    }
}

```