***

# BudgetService

Service class for budget-related business logic.



* Full name: `\App\Services\BudgetService`


## Properties



### budgetRepository



```php
protected \App\Contracts\Repositories\BudgetRepositoryInterface $budgetRepository```







***



## Methods



### __construct

Create a new BudgetService instance.

```php
public __construct(\App\Contracts\Repositories\BudgetRepositoryInterface $budgetRepository): mixed
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$budgetRepository` | **\App\Contracts\Repositories\BudgetRepositoryInterface** | `N/A` | None. |


**Return Value:**
* **Type:** mixed* **Description:** None.






***


### getAllBudgets

Get all budgets for a user.

```php
public getAllBudgets(int $userId, int $perPage = 10): \Illuminate\Pagination\LengthAwarePaginator
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | None. |
| `$perPage` | **int** | `10` | None. |


**Return Value:**
* **Type:** \Illuminate\Pagination\LengthAwarePaginator* **Description:** None.






***


### getBudgetById

Get a budget by ID.

```php
public getBudgetById(int $id): ?\App\Models\Budget
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$id` | **int** | `N/A` | None. |


**Return Value:**
* **Type:** ?\App\Models\Budget* **Description:** None.






***


### createBudget

Create a new budget.

```php
public createBudget(array $data): \App\Models\Budget
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$data` | **array** | `N/A` | None. |


**Return Value:**
* **Type:** \App\Models\Budget* **Description:** None.






***


### updateBudget

Update an existing budget.

```php
public updateBudget(int $id, array $data): void
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$id` | **int** | `N/A` | None. |
| `$data` | **array** | `N/A` | None. |


**Return Value:**
* **Type:** void* **Description:** None.






***


### deleteBudget

Delete a budget by its ID.

```php
public deleteBudget(int $id): bool
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$id` | **int** | `N/A` | The ID of the budget to delete. |


**Return Value:**
* **Type:** bool* **Description:** True if deletion was successful, false otherwise.






***


### getActiveBudgetsWithProgress

Get all active budgets with progress information.

```php
public getActiveBudgetsWithProgress(int $userId, ?string $period = null): \Illuminate\Support\Collection
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | None. |
| `$period` | **?string** | `null` | None. |


**Return Value:**
* **Type:** \Illuminate\Support\Collection* **Description:** None.






***


### getBudgetProgress

Get budget progress for a specific budget.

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


### getCurrentBudgetsWithProgress

Get all current budgets (active and within date range) with progress.

```php
public getCurrentBudgetsWithProgress(int $userId): \Illuminate\Support\Collection
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Support\Collection* **Description:** None.






***


### getBudgetOverview

Get budget overview statistics.

```php
public getBudgetOverview(int $userId): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | None. |


**Return Value:**
* **Type:** array* **Description:** None.






***


### getPeriodOptions

Get available period options for budgets.

```php
public getPeriodOptions(): array
```









**Return Value:**
* **Type:** array* **Description:** None.






***



***
> Automatically generated on 2025-05-11
