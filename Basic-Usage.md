# Basic Usage (single table)

## AppController
```php
<?php
App::uses('Controller', 'Controller');
App::uses('DataTableRequestorTrait', 'DataTable.Lib');
/**
 * Application level Controller
 */
class AppController extends Controller {

	use DataTableRequestorTrait;
}
```

## Controller

```php
<?php
App::uses('AppController', 'Controller');
class UsersController extends AppController {

	public $components = [
		'DataTable.DataTable' => [
			'User' => [
				'columns' => [
					'id',
					'username',
					'email',
					'Actions' => null,
				],
			],
		],
	];

	public $helpers = [
		'DataTable.DataTable',
	];

	public function index() {
		$this->DataTable->setViewVar('User');
	}
}
```

View file (app/View/Users/index.ctp)
---
```php
<?php echo $this->DataTable->render('User') ?>
```

View file (app/View/Users/datatable/user.ctp)
----
```php
<?php
foreach ($dtResults as $result) {
	$this->dtResponse['aaData'][] = array(
		$result['User']['id'],
		$result['User']['username'],
		$result['User']['email'],
		'View | Delete'
	);
}
```