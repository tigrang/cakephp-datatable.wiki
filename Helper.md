Helper can be found in `helper` branch which is branched from `master`, you can merge it and `component` branch in another branch if you want to use the helper with the `component` branch.

You can set the label in the controller or view like so:
```php
// View
$this->DataTable->setLabel(0, 'Hello'); // Sets first column to Hello
$this->DataTable->setLabel(0, '__CHECKBOX__'); // Sets first column to checkbox with class 'check-all' 
// which can be used if your id column is checkboxes, see jquery code below
$this->DataTable->setLabel(0, array('Hello', array('class' => 'class_for_first_th'))) ; // Sets first column to Hello and tr class

// Controller
public $components = array(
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

The `check-all` can be used along with this code (not included):

```javascript
$('.check-all').click(function() {
	var self = $(this);
	var checked = this.checked;
	self.parents('table').find('td:first-child input[type=checkbox]').each(function() {
		$(this).attr('checked', checked);
	});
});
```

The rest should be explained in docblocks. I'll update readme when I get time. Ask any questions you may have (open an issue).

TODO: 
 * Use HtmlHelper (or at least $_tags) to build checkbox
 * Parse column data in constructor, parse labels on render()
 * Fix missing docblocks
 * Update README