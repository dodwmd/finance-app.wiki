***

# RecurringTransactionService





* Full name: `\App\Services\RecurringTransactionService`


## Properties



### recurringTransactionRepository

The recurring transaction repository instance.

```php
protected $recurringTransactionRepository```







***



## Methods



### __construct

Create a new service instance.

```php
public __construct(\App\Contracts\Repositories\RecurringTransactionRepositoryInterface $recurringTransactionRepository): mixed
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$recurringTransactionRepository` | **\App\Contracts\Repositories\RecurringTransactionRepositoryInterface** | `N/A` | None. |


**Return Value:**
* **Type:** mixed* **Description:** None.






***


### createRecurringTransaction

Create a new recurring transaction.

```php
public createRecurringTransaction(array $data): \App\Models\RecurringTransaction
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$data` | **array** | `N/A` | None. |


**Return Value:**
* **Type:** \App\Models\RecurringTransaction* **Description:** None.






***


### updateRecurringTransaction

Update a recurring transaction.

```php
public updateRecurringTransaction(\App\Models\RecurringTransaction $recurringTransaction, array $data): bool
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$recurringTransaction` | **\App\Models\RecurringTransaction** | `N/A` | None. |
| `$data` | **array** | `N/A` | None. |


**Return Value:**
* **Type:** bool* **Description:** None.






***


### getUserRecurringTransactions

Get all recurring transactions for a user.

```php
public getUserRecurringTransactions(int $userId): \Illuminate\Database\Eloquent\Collection
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Collection* **Description:** None.






***


### getDueRecurringTransactions

Get recurring transactions that are due.

```php
public getDueRecurringTransactions(?string $date = null): \Illuminate\Database\Eloquent\Collection
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$date` | **?string** | `null` | None. |


**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Collection* **Description:** None.






***


### processRecurringTransaction

Process a recurring transaction.

```php
public processRecurringTransaction(\App\Models\RecurringTransaction $recurringTransaction): bool
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$recurringTransaction` | **\App\Models\RecurringTransaction** | `N/A` | None. |


**Return Value:**
* **Type:** bool* **Description:** None.






***


### calculateNextDueDate

Calculate the next due date for a recurring transaction.

```php
protected calculateNextDueDate(\App\Models\RecurringTransaction $recurringTransaction): string
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$recurringTransaction` | **\App\Models\RecurringTransaction** | `N/A` | None. |


**Return Value:**
* **Type:** string* **Description:** None.






***


### toggleStatus

Toggle the status of a recurring transaction.

```php
public toggleStatus(\App\Models\RecurringTransaction $recurringTransaction): bool
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$recurringTransaction` | **\App\Models\RecurringTransaction** | `N/A` | None. |


**Return Value:**
* **Type:** bool* **Description:** None.






***


### hasEnded

Check if the recurring transaction has ended.

```php
public hasEnded(\App\Models\RecurringTransaction $recurringTransaction): bool
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$recurringTransaction` | **\App\Models\RecurringTransaction** | `N/A` | None. |


**Return Value:**
* **Type:** bool* **Description:** None.






***



***
> Automatically generated on 2025-05-14
