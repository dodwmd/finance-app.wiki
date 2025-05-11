***

# ChartOfAccountController





* Full name: `\App\Http\Controllers\Api\V1\ChartOfAccountController`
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
public store(\App\Http\Requests\StoreChartOfAccountRequest $request): \Illuminate\Http\JsonResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\App\Http\Requests\StoreChartOfAccountRequest** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\JsonResponse* **Description:** None.






***


### show

Display the specified resource.

```php
public show(\App\Models\ChartOfAccount $chartOfAccount): \App\Http\Resources\ChartOfAccountResource|\Illuminate\Http\JsonResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$chartOfAccount` | **\App\Models\ChartOfAccount** | `N/A` | None. |


**Return Value:**
* **Type:** \App\Http\Resources\ChartOfAccountResource&#124;\Illuminate\Http\JsonResponse* **Description:** None.






***


### update

Update the specified resource in storage.

```php
public update(\App\Http\Requests\UpdateChartOfAccountRequest $request, \App\Models\ChartOfAccount $chartOfAccount): \App\Http\Resources\ChartOfAccountResource|\Illuminate\Http\JsonResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\App\Http\Requests\UpdateChartOfAccountRequest** | `N/A` | None. |
| `$chartOfAccount` | **\App\Models\ChartOfAccount** | `N/A` | None. |


**Return Value:**
* **Type:** \App\Http\Resources\ChartOfAccountResource&#124;\Illuminate\Http\JsonResponse* **Description:** None.






***


### destroy

Remove the specified resource from storage.

```php
public destroy(\App\Models\ChartOfAccount $chartOfAccount): \Illuminate\Http\JsonResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$chartOfAccount` | **\App\Models\ChartOfAccount** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\JsonResponse* **Description:** None.






***



***
> Automatically generated on 2025-05-11
