You can reformat the messages that appear to you mainly inside the Lynx

After publishing the package you will find two files inside a folder

``` 
resources/lang/en/lynx.php
resources/lang/ar/lynx.php
```
```
<?php
return [
	'restored'         => 'data restored successfully',
	'not_found'        => 'error 404 not found',
	'deleted'          => 'deleted successfully',
	'recored_added'    => 'added successfully',
	'recored_updated'  => 'updated successfully',
	'need_permission'  => 'You must be a super administrator.',
	'must_add_rules'   => 'must be add rules method on your parent class or following fillable columns :columns',
	'successfully'     => 'The data has been queried successfully',
	'no_data_in_guest' => 'you cannot view data for guest mode',
];
```
The ready languages are Arabic and English, and the file can be copied and re-translated to a new language