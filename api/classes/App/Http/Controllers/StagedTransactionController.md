***

# StagedTransactionController





* Full name: `\App\Http\Controllers\StagedTransactionController`
* Parent class: [`\App\Http\Controllers\Controller`](./Controller.md)




## Methods



### approve

Approve a staged transaction and convert it into a real transaction.

```php
public approve(\Illuminate\Http\Request $_request, \App\Models\StagedTransaction $stagedTransaction): \Illuminate\Http\RedirectResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$_request` | **\Illuminate\Http\Request** | `N/A` | None. |
| `$stagedTransaction` | **\App\Models\StagedTransaction** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\RedirectResponse* **Description:** None.






***


### updateCategory

Update the suggested category for a staged transaction.

```php
public updateCategory(\Illuminate\Http\Request $request, \App\Models\StagedTransaction $stagedTransaction): \Illuminate\Http\RedirectResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |
| `$stagedTransaction` | **\App\Models\StagedTransaction** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\RedirectResponse* **Description:** None.






***


### ignore

Mark a staged transaction as 'ignored'.

```php
public ignore(\Illuminate\Http\Request $request, \App\Models\StagedTransaction $stagedTransaction): \Illuminate\Http\RedirectResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |
| `$stagedTransaction` | **\App\Models\StagedTransaction** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\RedirectResponse* **Description:** None.






***


### unmatch

Mark a potential duplicate staged transaction as not a duplicate.

```php
public unmatch(\Illuminate\Http\Request $request, \App\Models\StagedTransaction $stagedTransaction): \Illuminate\Http\RedirectResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |
| `$stagedTransaction` | **\App\Models\StagedTransaction** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\RedirectResponse* **Description:** None.






***


### manualMatch

Manually match a staged transaction to an existing transaction.

```php
public manualMatch(\App\Models\StagedTransaction $stagedTransaction, \App\Models\Transaction $transaction): \Illuminate\Http\JsonResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$stagedTransaction` | **\App\Models\StagedTransaction** | `N/A` | None. |
| `$transaction` | **\App\Models\Transaction** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\JsonResponse* **Description:** None.






***



***
> Automatically generated on 2025-05-15
