***

# CategoryController





* Full name: `\App\Http\Controllers\CategoryController`
* Parent class: [`\App\Http\Controllers\Controller`](./Controller.md)


## Properties



### categoryService

The category service instance.

```php
protected $categoryService```







***



## Methods



### __construct

Create a new controller instance.

```php
public __construct(\App\Services\CategoryService $categoryService): mixed
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$categoryService` | **\App\Services\CategoryService** | `N/A` | None. |


**Return Value:**
* **Type:** mixed* **Description:** None.






***


### index

Display a listing of categories.

```php
public index(\Illuminate\Http\Request $request): \Illuminate\View\View
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\View\View* **Description:** None.






***


### create

Show the form for creating a new category.

```php
public create(): \Illuminate\View\View
```









**Return Value:**
* **Type:** \Illuminate\View\View* **Description:** None.






***


### store

Store a newly created category in storage.

```php
public store(\Illuminate\Http\Request $request): \Illuminate\Http\RedirectResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\RedirectResponse* **Description:** None.






***


### storeApi

API endpoint to store a category and return JSON.

```php
public storeApi(\Illuminate\Http\Request $request): \Illuminate\Http\JsonResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\JsonResponse* **Description:** None.






***


### show

Display the specified category.

```php
public show(int $id): \Illuminate\View\View
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$id` | **int** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\View\View* **Description:** None.






***


### edit

Show the form for editing the specified category.

```php
public edit(int $id): \Illuminate\View\View
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$id` | **int** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\View\View* **Description:** None.






***


### update

Update the specified category in storage.

```php
public update(\Illuminate\Http\Request $request, int $id): \Illuminate\Http\RedirectResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |
| `$id` | **int** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\RedirectResponse* **Description:** None.






***


### destroy

Remove the specified category from storage.

```php
public destroy(int $id): \Illuminate\Http\RedirectResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$id` | **int** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\RedirectResponse* **Description:** None.






***


### getByType

Get categories by type for a specific user.

```php
public getByType(\Illuminate\Http\Request $request, ?string $type = null): \Illuminate\Http\JsonResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |
| `$type` | **?string** | `null` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\JsonResponse* **Description:** None.






***



***
> Automatically generated on 2025-05-14
