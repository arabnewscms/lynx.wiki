These Routes are fully prepared with the inclusion of protection and the request for entry through the user, whether using api_token or JWT, sanctum

```
Route::get('test', [TestApiController::class , 'indexAny']);

Route::middleware('auth:api')->post('tests/restore/{id}', [TestApiController::class , 'restore']);

Route::middleware('auth:api')->delete('tests/force/delete/{id}', [TestApiController::class , 'forceDelete']);

Route::middleware('auth:api')->apiResource('tests', Api\TestApiController::class);
```