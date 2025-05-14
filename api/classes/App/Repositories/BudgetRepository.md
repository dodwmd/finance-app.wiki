***

# BudgetRepository

Repository implementation for Budget operations.



* Full name: `\App\Repositories\BudgetRepository`
* This class implements:
  * [`\App\Contracts\Repositories\BudgetRepositoryInterface`](../Contracts/Repositories/BudgetRepositoryInterface.md)

## Properties



### model

Budget model instance.

```php
protected \App\Models\Budget $model```







***



## Methods



### __construct

Create a new repository instance.

```php
public __construct(\App\Models\Budget $model): mixed
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$model` | **\App\Models\Budget** | `N/A` | None. |


**Return Value:**
* **Type:** mixed* **Description:** None.






***


### getAllForUser

Get all budgets for a user with optional pagination.

```php
public getAllForUser(int $userId, int $perPage = 10): \Illuminate\Pagination\LengthAwarePaginator
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | The user ID |
| `$perPage` | **int** | `10` | Number of items per page |


**Return Value:**
* **Type:** \Illuminate\Pagination\LengthAwarePaginator* **Description:** None.






***


### getById

Get a specific budget by ID.

```php
public getById(int $id): ?\App\Models\Budget
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$id` | **int** | `N/A` | The budget ID |


**Return Value:**
* **Type:** ?\App\Models\Budget* **Description:** None.






***


### create

Create a new budget.

```php
public create(array $data): \App\Models\Budget
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$data` | **array** | `N/A` | The budget data |


**Return Value:**
* **Type:** \App\Models\Budget* **Description:** None.






***


### update

Update an existing budget.

```php
public update(int $id, array $data): ?\App\Models\Budget
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$id` | **int** | `N/A` | The budget ID |
| `$data` | **array** | `N/A` | The updated budget data |


**Return Value:**
* **Type:** ?\App\Models\Budget* **Description:** None.






***


### delete

Delete a budget.

```php
public delete(int $id): void
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$id` | **int** | `N/A` | The budget ID |


**Return Value:**
* **Type:** void* **Description:** None.






***


### getActiveBudgets

Get active budgets for a user.

```php
public getActiveBudgets(int $userId, ?string $period = null): \Illuminate\Support\Collection
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | The user ID |
| `$period` | **?string** | `null` | Filter by period (monthly, quarterly, yearly) |


**Return Value:**
* **Type:** \Illuminate\Support\Collection* **Description:** None.






***


### getBudgetProgress

Get budget progress with spending information.

```php
public getBudgetProgress(int $budgetId): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$budgetId` | **int** | `N/A` | The budget ID |


**Return Value:**
* **Type:** array* **Description:** Budget with progress data






***


### getCurrentBudgets

Get all budgets that are current (active and within date range).

```php
public getCurrentBudgets(int $userId): \Illuminate\Support\Collection
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | The user ID |


**Return Value:**
* **Type:** \Illuminate\Support\Collection* **Description:** None.






***



***
> Automatically generated on 2025-05-14
