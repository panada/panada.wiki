I assume you already know how to create basic pagination in Panada. But if you don't you can red this documentation [http://panadaframework.com/documentation/id/classes/pagination.html](http://panadaframework.com/documentation/id/classes/pagination.html)

To create custom style of pagination, the first thing you have to do is set **noHref** option in **Pagination** lib to **true** as following controller:

```
<?php
namespace Controllers;

use Resources;

class Music extends Resources\Controller
{    
    public function __construct()
    {
        parent::__construct();
	
	$this->collections = new Models\Collections;
    }
    
    public function lists($page = 1)
    {
        // make sure this value is integer
        $page = ($page && $page > 0) ? $page: 1;
        
        // how many list per page
	$limit = 10;
	
        // get the list from db's
        $data['musics'] = $this->collections->getMyMusics($page, $limit);
	
        // load then use the pagination resource
	$data['pageLinks'] = (new Resources\Pagination)
	    ->setOption([
                'limit' => $limit,
                'base' => 'http://www.mysite.com/music/lists/%#%/',
                'total' => $this->collections->myTotalMusics(),
                'current' => $page,
                
                // this is the flag to get the paging list formated in array not html
                'noHref' => true
            ])
	    ->getUrl();
        
        $this->output('members', $data);
    }
}
```
When we set noHref option to true, Pagination libs will give you an array instead of html data:
```
Array
(
    [0] => Array
        (
            [link] => 
            [value] => 1
            [active] => 1
        )

    [1] => Array
        (
            [link] => http://www.mysite.com/music/lists/2
            [value] => 2
            [active] => 
        )

    [2] => Array
        (
            [link] => http://www.mysite.com/music/lists/3
            [value] => 3
            [active] => 
        )

    [3] => Array
        (
            [link] => http://www.mysite.com/music/lists/4
            [value] => 4
            [active] => 
        )

    [4] => Array
        (
            [link] => http://www.mysite.com/music/lists/2
            [value] => Next &raquo;
            [active] => 
        )

)
```
Lest use [Boostrap pagination](http://getbootstrap.com/components/#pagination) style as our HTML example:

```
<div class="row">
  <div class="col-sm-12">
      <?php if($pageLinks): ?>
      <div class="dataTables_paginate paging_full_numbers">
          <nav>
              <ul class="pagination">
                  <?php foreach($pageLinks as $page): $cssClass = [null, 'active']; ?>
                  <li class="<?=$cssClass[(int) $page['active']]?>"><a href="<?=$page['link']?>"><?=$page['value']?></a></li>
                  <?php endforeach?>
              </ul>
          </nav>
      </div>
      <?php endif?>
  </div>
</div>
```

good luck!!!