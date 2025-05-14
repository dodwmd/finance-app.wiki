***

# UserController





* Full name: `\App\Http\Controllers\Api\V1\UserController`
* Parent class: [`\App\Http\Controllers\Controller`](../../Controller.md)




## Methods



### index

Display a listing of the resource.

```php
public index(): \Illuminate\Http\Resources\Json\AnonymousResourceCollection
```









**Return Value:**
* **Type:** \Illuminate\Http\Resources\Json\AnonymousResourceCollection* **Description:** None.






***


### store

Store a newly created resource in storage.

```php
public store(\Illuminate\Http\Request $request): \App\Http\Resources\Api\V1\UserResource
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |


**Return Value:**
* **Type:** \App\Http\Resources\Api\V1\UserResource* **Description:** None.






***


### show

Display the specified resource.

```php
public show(\App\Models\User $user): \App\Http\Resources\Api\V1\UserResource
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$user` | **\App\Models\User** | `N/A` | None. |


**Return Value:**
* **Type:** \App\Http\Resources\Api\V1\UserResource* **Description:** None.






***


### update

Update the specified resource in storage.

```php
public update(\Illuminate\Http\Request $request, \App\Models\User $user): \App\Http\Resources\Api\V1\UserResource
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |
| `$user` | **\App\Models\User** | `N/A` | None. |


**Return Value:**
* **Type:** \App\Http\Resources\Api\V1\UserResource* **Description:** None.






***


### destroy

Remove the specified resource from storage.

```php
public destroy(\App\Models\User $user): \Illuminate\Http\JsonResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$user` | **\App\Models\User** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\JsonResponse* **Description:** None.






***



***
> Automatically generated on 2025-05-14
