***

# FinancialGoalController





* Full name: `\App\Http\Controllers\Api\V1\FinancialGoalController`
* Parent class: [`\App\Http\Controllers\Controller`](../../Controller.md)


## Properties



### financialGoalRepository

The financial goal repository instance.

```php
protected $financialGoalRepository```







***



## Methods



### __construct

Create a new controller instance.

```php
public __construct(\App\Repositories\FinancialGoalRepository $financialGoalRepository): mixed
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$financialGoalRepository` | **\App\Repositories\FinancialGoalRepository** | `N/A` | None. |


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
public show(\App\Models\FinancialGoal $financialGoal): \Illuminate\Http\JsonResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$financialGoal` | **\App\Models\FinancialGoal** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\JsonResponse* **Description:** None.






***


### update

Update the specified resource in storage.

```php
public update(\Illuminate\Http\Request $request, \App\Models\FinancialGoal $financialGoal): \Illuminate\Http\JsonResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |
| `$financialGoal` | **\App\Models\FinancialGoal** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\JsonResponse* **Description:** None.






***


### destroy

Remove the specified resource from storage.

```php
public destroy(\App\Models\FinancialGoal $financialGoal): \Illuminate\Http\JsonResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$financialGoal` | **\App\Models\FinancialGoal** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\JsonResponse* **Description:** None.






***


### progress

Get goal progress statistics.

```php
public progress(\Illuminate\Http\Request $request): \Illuminate\Http\JsonResponse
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
