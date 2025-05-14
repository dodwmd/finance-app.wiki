***

# FinancialGoalService





* Full name: `\App\Services\FinancialGoalService`


## Properties



### repository

The financial goal repository instance.

```php
protected \App\Contracts\Repositories\FinancialGoalRepositoryInterface $repository```







***



## Methods



### __construct

Create a new service instance.

```php
public __construct(\App\Contracts\Repositories\FinancialGoalRepositoryInterface $repository): mixed
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$repository` | **\App\Contracts\Repositories\FinancialGoalRepositoryInterface** | `N/A` | None. |


**Return Value:**
* **Type:** mixed* **Description:** None.






***


### getAllGoals

Get all financial goals for a user.

```php
public getAllGoals(int $userId, int $perPage = 10): \Illuminate\Pagination\LengthAwarePaginator
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | The user ID |
| `$perPage` | **int** | `10` | Number of items per page |


**Return Value:**
* **Type:** \Illuminate\Pagination\LengthAwarePaginator* **Description:** None.






***


### getGoalById

Get a specific financial goal by ID.

```php
public getGoalById(int $id): ?\App\Models\FinancialGoal
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$id` | **int** | `N/A` | The financial goal ID |


**Return Value:**
* **Type:** ?\App\Models\FinancialGoal* **Description:** None.






***


### createGoal

Create a new financial goal.

```php
public createGoal(array $data): \App\Models\FinancialGoal
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$data` | **array** | `N/A` | The financial goal data |


**Return Value:**
* **Type:** \App\Models\FinancialGoal* **Description:** None.






***


### updateGoal

Update an existing financial goal.

```php
public updateGoal(int $id, array $data): void
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$id` | **int** | `N/A` | The financial goal ID |
| `$data` | **array** | `N/A` | The updated financial goal data |


**Return Value:**
* **Type:** void* **Description:** None.






***


### deleteGoal

Delete a financial goal.

```php
public deleteGoal(int $id): void
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$id` | **int** | `N/A` | The financial goal ID |


**Return Value:**
* **Type:** void* **Description:** None.






***


### updateGoalAmount

Update the current amount of a financial goal.

```php
public updateGoalAmount(int $id, float $amount, bool $isIncrement = true): ?\App\Models\FinancialGoal
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$id` | **int** | `N/A` | The financial goal ID |
| `$amount` | **float** | `N/A` | The amount to add or set |
| `$isIncrement` | **bool** | `true` | Whether to increment or set directly |


**Return Value:**
* **Type:** ?\App\Models\FinancialGoal* **Description:** None.






***


### getActiveGoals

Get active financial goals for a user.

```php
public getActiveGoals(int $userId, string|null $type = null): \Illuminate\Support\Collection
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | The user ID |
| `$type` | **string&#124;null** | `null` | Filter by goal type |


**Return Value:**
* **Type:** \Illuminate\Support\Collection* **Description:** None.






***


### getGoalsWithProgress

Get financial goals with progress information.

```php
public getGoalsWithProgress(int $userId): \Illuminate\Support\Collection
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | The user ID |


**Return Value:**
* **Type:** \Illuminate\Support\Collection* **Description:** None.






***


### getGoalProgress

Get goal progress data.

```php
public getGoalProgress(int $goalId): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$goalId` | **int** | `N/A` | The financial goal ID |


**Return Value:**
* **Type:** array* **Description:** None.






***


### getUpcomingGoals

Get upcoming goals (due within a specific period).

```php
public getUpcomingGoals(int $userId, int $days = 30): \Illuminate\Support\Collection
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | The user ID |
| `$days` | **int** | `30` | Number of days to look ahead |


**Return Value:**
* **Type:** \Illuminate\Support\Collection* **Description:** None.






***


### getGoalsSummary

Get financial goals summary.

```php
public getGoalsSummary(int $userId): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | The user ID |


**Return Value:**
* **Type:** array* **Description:** None.






***


### getGoalTypeOptions

Get goal type options.

```php
public getGoalTypeOptions(): array
```









**Return Value:**
* **Type:** array* **Description:** None.






***



***
> Automatically generated on 2025-05-14
