***

# CategoryController





* Full name: `\App\Http\Controllers\Api\V1\CategoryController`
* Parent class: [`\App\Http\Controllers\Controller`](../../Controller.md)




## Methods



### index

Display a listing of the resource.

```php
public index(\Illuminate\Http\Request $request): \Illuminate\Http\Resources\Json\AnonymousResourceCollection
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\Resources\Json\AnonymousResourceCollection* **Description:** None.






***


### store

Store a newly created resource in storage.

```php
public store(\Illuminate\Http\Request $request): \App\Http\Resources\Api\V1\CategoryResource
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |


**Return Value:**
* **Type:** \App\Http\Resources\Api\V1\CategoryResource* **Description:** None.






***


### show

Display the specified resource.

```php
public show(\App\Models\Category $category): \App\Http\Resources\Api\V1\CategoryResource
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$category` | **\App\Models\Category** | `N/A` | None. |


**Return Value:**
* **Type:** \App\Http\Resources\Api\V1\CategoryResource* **Description:** None.






***


### update

Update the specified resource in storage.

```php
public update(\Illuminate\Http\Request $request, \App\Models\Category $category): \App\Http\Resources\Api\V1\CategoryResource
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |
| `$category` | **\App\Models\Category** | `N/A` | None. |


**Return Value:**
* **Type:** \App\Http\Resources\Api\V1\CategoryResource* **Description:** None.






***


### destroy

Remove the specified resource from storage.

```php
public destroy(\App\Models\Category $category): \Illuminate\Http\JsonResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$category` | **\App\Models\Category** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\JsonResponse* **Description:** None.






***



***
> Automatically generated on 2025-05-14
