# Installation

_[Manual]_

1. Download this: [http://github.com/tigrang/cakephp-datatable/zipball/master](http://github.com/tigrang/cakephp-datatable/zipball/master).
2. Unzip
3. Copy the resulting folder to `app/Plugin`
4. Rename the folder to `DataTable`

_[GIT Submodule]_

In your app directory run:

	git submodule add https://github.com/tigrang/cakephp-datatable.git Plugin/DataTable
	git submodule init
	git submodule update

_[GIT Clone]_

In your plugin directory run:

	git clone https://github.com/tigrang/cakephp-datatable.git DataTable

**Enable Plugin**

In your `app/Config/bootstrap.php`:

```php
CakePlugin::loadAll();
// OR
CakePlugin::load('DataTable');
```