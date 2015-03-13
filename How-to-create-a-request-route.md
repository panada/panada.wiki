This the way how you can route request in Panada

Make soure you have enable alias option in config file located in app/config/main.php
```
'alias' => [
    'controller' => [
	'class' => 'Alias',
	'method' => 'index'
    ],
],
```

This is your controller Alias looks like:
```
<?php
namespace Controllers;

/*
 * Expected url:
 * 
 * http://website.com/katalog ==> http://website.com/opac/pencarian
 * http://website.com/koleksi ==> http://website.com/detail/buku
 *
 * assuming controllers opac and pencarian exists! with it each method.
 *
 * @author kandar <k4ndar@yahoo.com>
 */

/*
* Ini alias class
*/
class Alias
{
    /*
    * This is method to receive alias requests
    */
    public function index()
    {
	$args = func_get_args();

	$route = [
	    'katalog' => [
		'class' => '\\Controllers\Opac',
		'method' => 'pencarian'
	    ],
	    'koleksi' => [
		'class' => '\\Controllers\Detail',
		'method' => 'buku'
	    ]
	];

	if( in_array($args[0], ['katalog', 'koleksi']) ) {
	    
	    try {
		throw new \Resources\HttpException('Page not found!');
	    }
	    catch(\Exception $e) {
		
		$route[$args[0]]['class'] = new $route[$args[0]]['class'];
		
		call_user_func_array(
		    array_values($route[$args[0]]),
		    array_slice($args, 1)
		);
	    }
	}
	
	throw new \esources\HttpException('Page not found!');
    }
}
```