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

class OurApiController extends Controller
{
    //
}

```

Here is the idea that the lynx came up with 


 