***

# RecurringTransactionRepositoryInterface





* Full name: `\App\Contracts\Repositories\RecurringTransactionRepositoryInterface`






## Methods


### create

Create a new recurring transaction.

```php
public create(array $data): \App\Models\RecurringTransaction
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$data` | **array** | `N/A` | None. |


**Return Value:**
* **Type:** \App\Models\RecurringTransaction* **Description:** None.






***

### update

Update a recurring transaction by ID.

```php
public update(int|string $id, array $data): \App\Models\RecurringTransaction
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$id` | **int&#124;string** | `N/A` | None. |
| `$data` | **array** | `N/A` | None. |


**Return Value:**
* **Type:** \App\Models\RecurringTransaction* **Description:** None.






***

### updateInstance

Update a specific recurring transaction instance.

```php
public updateInstance(\App\Models\RecurringTransaction $recurringTransaction, array $data): bool
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$recurringTransaction` | **\App\Models\RecurringTransaction** | `N/A` | None. |
| `$data` | **array** | `N/A` | None. |


**Return Value:**
* **Type:** bool* **Description:** None.






***

### getByUserId

Get all recurring transactions for a user.

```php
public getByUserId(int $userId): \Illuminate\Database\Eloquent\Collection
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Collection* **Description:** None.






***

### getDueRecurringTransactions

Get active recurring transactions that are due.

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

### markAsProcessed

Mark a recurring transaction as processed.

```php
public markAsProcessed(\App\Models\RecurringTransaction $recurringTransaction, string $processedDate, string $nextDueDate): bool
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$recurringTransaction` | **\App\Models\RecurringTransaction** | `N/A` | None. |
| `$processedDate` | **string** | `N/A` | None. |
| `$nextDueDate` | **string** | `N/A` | None. |


**Return Value:**
* **Type:** bool* **Description:** None.






***

### find

Get a recurring transaction by ID.

```php
public find(int|string $id, array $columns = [&#039;*&#039;]): ?\App\Models\RecurringTransaction
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$id` | **int&#124;string** | `N/A` | None. |
| `$columns` | **array** | `[&#039;*&#039;]` | None. |


**Return Value:**
* **Type:** ?\App\Models\RecurringTransaction* **Description:** None.






***


***
> Automatically generated on 2025-05-14
