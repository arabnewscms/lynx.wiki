You must assign a new Api Resource to your controller
example : 
```
namespace APP\HTTP\Resources;

use Illuminate\Http\Resources\Json\JsonResource;

class TestResources extends JsonResource {
	/**
	 * Transform the resource collection into an array.
	 *
	 * @param  \Illuminate\Http\Request
	 * @return array
	 */
	public function toArray($request) {
		return [
			'id'         => $this->id,
			'title'      => $this->title,
			'desc'       => $this->desc,
			'status'     => $this->status,
			'file'       => $this->file,
			'created_at' => $this->created_at,
			'updated_at' => $this->updated_at,
		];
	}
}

```

Then you tell the lynx its path in the property

```
protected $resourcesJson = \APP\HTTP\Resources\TestResources::class ;
```