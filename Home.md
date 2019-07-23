![](http://syntesy.io/modules/front/images/logo.jpg)

Welcome to the ArchitectCore wiki!

```public function toArray($request)
    {
        return $this->collection->map(function ($recipe) use ($request) {
            return (new RecipeTransformer($recipe))->toArray($request);
        });
    }```
