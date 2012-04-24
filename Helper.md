Helper can be found in `helper` branch which is branched from `master`, you can merge it and `component` branch in another branch if you want to use the helper with the `component` branch.

You can set the label in the controller or view like so:
```php
$this->DataTable->setLabel(0, 'Hello'); // Sets first column to Hello
$this->DataTable->setLabel(0, '__CHECKBOX__'); // Sets first column to checkbox with class 'check-all' 
// which can be used if your id column is checkboxes
$this->DataTable->setLabel(0, array('Hello', array('class' => 'class_for_first_th'))) ; // Sets first column to Hello and tr class

// Controller
public $components = array(
		'Search.Prg',
		'Paginator',
		'ClientsAdminPanel.FormActions',
		'DataTable.DataTable' => array(
			'trigger' => 'dtTrigger',
			'columns' => array(
				'id' => array(
					'label' => '__CHECKBOX__',
					'bSortable' => false,
					'bSearchable' => false,
				),
				'name' => array(
                                       'label' => array(
                                              'Username',
                                              array('class' => 'some_th_class'),
                                      ),
                                ),
				'Actions' => null,
			)
		),
	);
```

The rest should be explained in docblocks. I'll update readme when I get time. Ask any questions you may have.