***

# FinancialGoalRepository

Repository implementation for FinancialGoal operations.



* Full name: `\App\Repositories\FinancialGoalRepository`
* This class implements:
  * [`\App\Contracts\Repositories\FinancialGoalRepositoryInterface`](../Contracts/Repositories/FinancialGoalRepositoryInterface.md)

## Properties



### model

FinancialGoal model instance.

```php
protected \App\Models\FinancialGoal $model```







***



## Methods



### __construct

Create a new repository instance.

```php
public __construct(\App\Models\FinancialGoal $model): mixed
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$model` | **\App\Models\FinancialGoal** | `N/A` | None. |


**Return Value:**
* **Type:** mixed* **Description:** None.






***


### getAllForUser

Get all financial goals for a user with optional pagination.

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

Get a specific financial goal by ID.

```php
public getById(int $id): ?\App\Models\FinancialGoal
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$id` | **int** | `N/A` | The financial goal ID |


**Return Value:**
* **Type:** ?\App\Models\FinancialGoal* **Description:** None.






***


### create

Create a new financial goal.

```php
public create(array $data): \App\Models\FinancialGoal
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$data` | **array** | `N/A` | The financial goal data |


**Return Value:**
* **Type:** \App\Models\FinancialGoal* **Description:** None.






***


### update

Update an existing financial goal.

```php
public update(int $id, array $data): ?\App\Models\FinancialGoal
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$id` | **int** | `N/A` | The financial goal ID |
| `$data` | **array** | `N/A` | The updated financial goal data |


**Return Value:**
* **Type:** ?\App\Models\FinancialGoal* **Description:** None.






***


### delete

Delete a financial goal.

```php
public delete(int $id): void
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$id` | **int** | `N/A` | The financial goal ID |


**Return Value:**
* **Type:** void* **Description:** None.






***


### updateAmount

Update the current amount of a financial goal.

```php
public updateAmount(int $id, float $amount, bool $isIncrement = true): ?\App\Models\FinancialGoal
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$id` | **int** | `N/A` | The financial goal ID |
| `$amount` | **float** | `N/A` | The amount to add to current_amount |
| `$isIncrement` | **bool** | `true` | Whether to increment (true) or set directly (false) |


**Return Value:**
* **Type:** ?\App\Models\FinancialGoal* **Description:** None.






***


### getActiveGoals

Get active financial goals for a user.

```php
public getActiveGoals(int $userId, ?string $type = null): \Illuminate\Support\Collection
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | The user ID |
| `$type` | **?string** | `null` | Filter by goal type |


**Return Value:**
* **Type:** \Illuminate\Support\Collection* **Description:** None.






***


### getGoalsDueWithin

Get financial goals that are due within a specific timeframe.

```php
public getGoalsDueWithin(int $userId, int $days): \Illuminate\Support\Collection
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | The user ID |
| `$days` | **int** | `N/A` | Number of days to look ahead |


**Return Value:**
* **Type:** \Illuminate\Support\Collection* **Description:** None.






***


### getGoalProgress

Get goals progress data with percentage information.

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



***
> Automatically generated on 2025-05-15
