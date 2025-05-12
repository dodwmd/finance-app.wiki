***

# BudgetController





* Full name: `\App\Http\Controllers\BudgetController`
* Parent class: [`\App\Http\Controllers\Controller`](./Controller.md)


## Properties



### budgetService

The budget service instance.

```php
protected \App\Services\BudgetService $budgetService```







***


### transactionService

The transaction service instance.

```php
protected \App\Services\TransactionService $transactionService```







***



## Methods



### __construct

Create a new controller instance.

```php
public __construct(\App\Services\BudgetService $budgetService, \App\Services\TransactionService $transactionService): mixed
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$budgetService` | **\App\Services\BudgetService** | `N/A` | None. |
| `$transactionService` | **\App\Services\TransactionService** | `N/A` | None. |


**Return Value:**
* **Type:** mixed* **Description:** None.






***


### index

Display a listing of the budgets.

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

Show the form for creating a new budget.

```php
public create(\Illuminate\Http\Request $request): \Illuminate\View\View
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\View\View* **Description:** None.






***


### store

Store a newly created budget in storage.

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


### show

Display the specified budget.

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

Show the form for editing the specified budget.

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

Update the specified budget in storage.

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

Remove the specified budget from storage.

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


### showProgress

Display the budget progress and analytics.

```php
public showProgress(int $id): \Illuminate\View\View
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$id` | **int** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\View\View* **Description:** None.






***



***
> Automatically generated on 2025-05-12
