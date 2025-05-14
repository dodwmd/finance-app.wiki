***

# TransactionService





* Full name: `\App\Services\TransactionService`


## Properties



### transactionRepository

The transaction repository instance.

```php
protected $transactionRepository```







***



## Methods



### __construct

Create a new service instance.

```php
public __construct(\App\Contracts\Repositories\TransactionRepositoryInterface $transactionRepository): mixed
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$transactionRepository` | **\App\Contracts\Repositories\TransactionRepositoryInterface** | `N/A` | None. |


**Return Value:**
* **Type:** mixed* **Description:** None.






***


### createTransaction

Create a new transaction.

```php
public createTransaction(array $data): void
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$data` | **array** | `N/A` | None. |


**Return Value:**
* **Type:** void* **Description:** None.






***


### getUserBalance

Get user balance.

```php
public getUserBalance(int $userId): float
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | None. |


**Return Value:**
* **Type:** float* **Description:** None.






***


### getMonthlySummary

Get monthly summary.

```php
public getMonthlySummary(int $userId, int $month, int $year): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | None. |
| `$month` | **int** | `N/A` | None. |
| `$year` | **int** | `N/A` | None. |


**Return Value:**
* **Type:** array* **Description:** None.






***


### getTransactionsByCategory

Get transactions by category.

```php
public getTransactionsByCategory(int $userId, int $categoryId): \Illuminate\Database\Eloquent\Collection
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | None. |
| `$categoryId` | **int** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Collection* **Description:** None.






***


### getTransactionsByCategoryAndDateRange

Get transactions by category and date range.

```php
public getTransactionsByCategoryAndDateRange(int $userId, int|null $categoryId, string $startDate, string $endDate): \Illuminate\Database\Eloquent\Collection
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | User ID |
| `$categoryId` | **int&#124;null** | `N/A` | Category ID (optional) |
| `$startDate` | **string** | `N/A` | Start date in Y-m-d format |
| `$endDate` | **string** | `N/A` | End date in Y-m-d format |


**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Collection* **Description:** None.






***


### getExpenseCategoriesWithTotals

Get expense categories with totals.

```php
public getExpenseCategoriesWithTotals(int $userId): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | None. |


**Return Value:**
* **Type:** array* **Description:** None.






***


### getCategoriesByType

Get categories by type.

```php
public getCategoriesByType(int $userId, ?string $type = null): \Illuminate\Database\Eloquent\Collection
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | None. |
| `$type` | **?string** | `null` | None. |


**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Collection* **Description:** None.






***



***
> Automatically generated on 2025-05-14
