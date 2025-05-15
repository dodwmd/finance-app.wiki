***

# TransactionController





* Full name: `\App\Http\Controllers\TransactionController`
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

Display a listing of the transactions.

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

Show the form for creating a new transaction.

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

Store a newly created transaction in storage.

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

Display the specified transaction.

```php
public show(\App\Models\Transaction $transaction): \Illuminate\View\View
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$transaction` | **\App\Models\Transaction** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\View\View* **Description:** None.






***


### edit

Show the form for editing the specified transaction.

```php
public edit(\Illuminate\Http\Request $request, \App\Models\Transaction $transaction): \Illuminate\View\View
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |
| `$transaction` | **\App\Models\Transaction** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\View\View* **Description:** None.






***


### update

Update the specified transaction in storage.

```php
public update(\Illuminate\Http\Request $request, \App\Models\Transaction $transaction): \Illuminate\Http\RedirectResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |
| `$transaction` | **\App\Models\Transaction** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\RedirectResponse* **Description:** None.






***


### destroy

Remove the specified transaction from storage.

```php
public destroy(\App\Models\Transaction $transaction): \Illuminate\Http\RedirectResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$transaction` | **\App\Models\Transaction** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\RedirectResponse* **Description:** None.






***


### search

Search for transactions within a specific bank account.

```php
public search(\Illuminate\Http\Request $request, \App\Models\BankAccount $bankAccount): \Illuminate\Http\JsonResponse
```

Used for manual matching of staged transactions.






**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |
| `$bankAccount` | **\App\Models\BankAccount** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\JsonResponse* **Description:** None.






***



***
> Automatically generated on 2025-05-15
