***

# RecurringTransactionController





* Full name: `\App\Http\Controllers\Api\V1\RecurringTransactionController`
* Parent class: [`\App\Http\Controllers\Controller`](../../Controller.md)


## Properties



### recurringTransactionRepository

The recurring transaction repository instance.

```php
protected $recurringTransactionRepository```







***



## Methods



### __construct

Create a new controller instance.

```php
public __construct(\App\Repositories\RecurringTransactionRepository $recurringTransactionRepository): mixed
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$recurringTransactionRepository` | **\App\Repositories\RecurringTransactionRepository** | `N/A` | None. |


**Return Value:**
* **Type:** mixed* **Description:** None.






***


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
public store(\Illuminate\Http\Request $request): \Illuminate\Http\JsonResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\JsonResponse* **Description:** None.






***


### show

Display the specified resource.

```php
public show(\App\Models\RecurringTransaction $recurringTransaction): \Illuminate\Http\JsonResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$recurringTransaction` | **\App\Models\RecurringTransaction** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\JsonResponse* **Description:** None.






***


### update

Update the specified resource in storage.

```php
public update(\Illuminate\Http\Request $request, \App\Models\RecurringTransaction $recurringTransaction): \Illuminate\Http\JsonResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |
| `$recurringTransaction` | **\App\Models\RecurringTransaction** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\JsonResponse* **Description:** None.






***


### destroy

Remove the specified resource from storage.

```php
public destroy(\App\Models\RecurringTransaction $recurringTransaction): \Illuminate\Http\JsonResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$recurringTransaction` | **\App\Models\RecurringTransaction** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\JsonResponse* **Description:** None.






***


### due

Get due recurring transactions.

```php
public due(\Illuminate\Http\Request $request): \Illuminate\Http\JsonResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\JsonResponse* **Description:** None.






***



***
> Automatically generated on 2025-05-15
