***

# DashboardController





* Full name: `\App\Http\Controllers\DashboardController`
* Parent class: [`\App\Http\Controllers\Controller`](./Controller.md)


## Properties



### transactionService

The transaction service instance.

```php
protected $transactionService```







***



## Methods



### __construct

Create a new controller instance.

```php
public __construct(\App\Services\TransactionService $transactionService): mixed
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$transactionService` | **\App\Services\TransactionService** | `N/A` | None. |


**Return Value:**
* **Type:** mixed* **Description:** None.






***


### index

Show the application dashboard.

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



***
> Automatically generated on 2025-05-11
