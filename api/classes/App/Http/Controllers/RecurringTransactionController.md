***

# RecurringTransactionController





* Full name: `\App\Http\Controllers\RecurringTransactionController`
* Parent class: [`\App\Http\Controllers\Controller`](./Controller.md)


## Properties



### recurringTransactionService

The recurring transaction service instance.

```php
protected $recurringTransactionService```







***



## Methods



### __construct

Create a new controller instance.

```php
public __construct(\App\Services\RecurringTransactionService $recurringTransactionService): mixed
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$recurringTransactionService` | **\App\Services\RecurringTransactionService** | `N/A` | None. |


**Return Value:**
* **Type:** mixed* **Description:** None.






***


### index

Display a listing of the recurring transactions.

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

Show the form for creating a new recurring transaction.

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

Store a newly created recurring transaction in storage.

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

Display the specified recurring transaction.

```php
public show(\App\Models\RecurringTransaction $recurringTransaction): \Illuminate\View\View
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$recurringTransaction` | **\App\Models\RecurringTransaction** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\View\View* **Description:** None.






***


### edit

Show the form for editing the specified recurring transaction.

```php
public edit(\Illuminate\Http\Request $request, \App\Models\RecurringTransaction $recurringTransaction): \Illuminate\View\View
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |
| `$recurringTransaction` | **\App\Models\RecurringTransaction** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\View\View* **Description:** None.






***


### update

Update the specified recurring transaction in storage.

```php
public update(\Illuminate\Http\Request $request, \App\Models\RecurringTransaction $recurringTransaction): \Illuminate\Http\RedirectResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |
| `$recurringTransaction` | **\App\Models\RecurringTransaction** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\RedirectResponse* **Description:** None.






***


### destroy

Remove the specified recurring transaction from storage.

```php
public destroy(\App\Models\RecurringTransaction $recurringTransaction): \Illuminate\Http\RedirectResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$recurringTransaction` | **\App\Models\RecurringTransaction** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\RedirectResponse* **Description:** None.






***


### toggleStatus

Toggle the status of a recurring transaction.

```php
public toggleStatus(\App\Models\RecurringTransaction $recurringTransaction): \Illuminate\Http\RedirectResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$recurringTransaction` | **\App\Models\RecurringTransaction** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\RedirectResponse* **Description:** None.






***



***
> Automatically generated on 2025-05-12
