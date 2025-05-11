***

# ChartOfAccountController





* Full name: `\App\Http\Controllers\ChartOfAccountController`
* Parent class: [`\App\Http\Controllers\Controller`](./Controller.md)




## Methods



### index

Display a listing of the resource.

```php
public index(): \Illuminate\Contracts\View\View
```









**Return Value:**
* **Type:** \Illuminate\Contracts\View\View* **Description:** None.






***


### create

Show the form for creating a new resource.

```php
public create(): \Illuminate\Contracts\View\View
```









**Return Value:**
* **Type:** \Illuminate\Contracts\View\View* **Description:** None.






***


### store

Store a newly created resource in storage.

```php
public store(\App\Http\Requests\StoreChartOfAccountRequest $request): \Illuminate\Http\RedirectResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\App\Http\Requests\StoreChartOfAccountRequest** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\RedirectResponse* **Description:** None.






***


### show

Display the specified resource.

```php
public show(\App\Models\ChartOfAccount $chartOfAccount): \Illuminate\Contracts\View\View
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$chartOfAccount` | **\App\Models\ChartOfAccount** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Contracts\View\View* **Description:** None.






***


### edit

Show the form for editing the specified resource.

```php
public edit(\App\Models\ChartOfAccount $chartOfAccount): \Illuminate\Contracts\View\View
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$chartOfAccount` | **\App\Models\ChartOfAccount** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Contracts\View\View* **Description:** None.






***


### update

Update the specified resource in storage.

```php
public update(\App\Http\Requests\UpdateChartOfAccountRequest $request, \App\Models\ChartOfAccount $chartOfAccount): \Illuminate\Http\RedirectResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\App\Http\Requests\UpdateChartOfAccountRequest** | `N/A` | None. |
| `$chartOfAccount` | **\App\Models\ChartOfAccount** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\RedirectResponse* **Description:** None.






***


### destroy

Remove the specified resource from storage.

```php
public destroy(\App\Models\ChartOfAccount $chartOfAccount): \Illuminate\Http\RedirectResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$chartOfAccount` | **\App\Models\ChartOfAccount** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\RedirectResponse* **Description:** None.






***



***
> Automatically generated on 2025-05-11
