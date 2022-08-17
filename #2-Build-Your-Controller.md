#### CRUD-RF 
A new term in programming interface applications is called **CRUD-RF**
It will radically change your understanding by clarifying the criteria that you must follow while working to build your outputs in a flexible and fast manner

what does it mean (**CRUD-RF**)
It is well known that the term **CRUD** It is one of the famous Laravel framework terms 
which means 
1.  C - create
1.  R - Read
1.  U - Update 
1.  D - Delete 
1. As for  RF
1.  Restore 
1.  ForceDelete 
To adopt the idea that you have two more additions 
This idea will be to extend the scope of your API

Well let's understand the idea 
These two features can be used if you want to recover or delete data using soft delete 
Great, it's easy
Say we want to start building our controller 

Through which we write the methods that output the data as needed, which is considered special API

It is as follows by default

```
namespace App\Http\Controllers;

use Illuminate\Http\Request;

class TestApiController extends Controller
{
    public function index(){}
    public function show(){}
    public function update(){}
    public function delete(){}
}

```
Well what if you just pass one thing that keeps you from filling all these methods

Here is the idea that the lynx came up with 

through `Lynx\Base\Api` and set only the Model::class in `protected $entity`
```
use Lynx\Base\Api;
class TestApiController extends Api
{
     // Set your Model Here
     protected $entity = \App\Models\Test::class;
}
```
Watch with me that we replaced the controller and re-inherited with  [Lynx\Base\Api](https://github.com/arabnewscms/lynx/blob/main/src/Base/Api.php)

We also have a Guest viewing mode for core values. But we will explain it later with policies 

In less than a minute, you have complete control over your output without writing your methods

`Route::apiResource('test',[TestApiController::class]);` Full CRUD But what about **RF** Restore , ForceDelete

Well you can actually set this 
# RF

Looking at this method, you will find that it is specific and ready for use in Route::class
[Lynx\Base\Api@restore](https://github.com/arabnewscms/lynx/blob/main/src/Base/Api.php#L275)

Example :- 
```
Route::post('test/restore/{id}',[TestApiController::class , 'restore']);
```
same situation with forceDelete  [Lynx\Base\Api@forceDelete](https://github.com/arabnewscms/lynx/blob/main/src/Base/Api.php#L241)
```
Route::delete('test/force/delete/{id}',[TestApiController::class , 'forceDelete']);
```
You can custom this routes as appropriate for you 
 
# Rules and Nice Name
Well, all this in one situation without the need to add many methods and many instructions, but there are two things left for us if you want to put the rules of addition and modification and nice names


It is known within the framework of Laravel that it is possible to specify or add FormRequest in store , update methods 

But I have a slightly different view, is to shorten the code as much as possible

Suppose we have the following fields in our database table

title,desc,status,file

We wanted to define rules for these fields, what should we do?

see this example:- 

```
class TestApiController extends Api {
     // Set your Model Here
     protected $entity = \App\Models\Test::class;
/**
 * @param $id integer if you want to use in update rules
 * @param string $type (store,update)
 * @return array by (store,update) type using $type variable
 */
public function rules($type, int $id = null):array{

	return $type == 'store'?
             // store Rules
             [
		'title'  => 'required|string',
		'desc'   => 'required|string',
		'status' => 'required|string',
		'file'   => 'required|file',
	]:
            // Update Rules
            [
		'title'  => 'required',
		'desc'   => 'required',
		'status' => 'required',
		'file'   => 'sometimes|nullable|file',
	];
}

/**
 * this method can set your attribute names with validation rules
 * @return array
 */
public function niceName():array{
	return [
		'title'  => __('main.title'),
		'status' => __('main.status'),
		'desc'   => __('main.desc'),
		'file'   => __('main.file'),
	];
}

}
```
I think you understand what you have to do now is to define the rules for the fields and put the names in the way that suits you


