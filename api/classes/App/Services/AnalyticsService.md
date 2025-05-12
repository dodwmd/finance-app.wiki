***

# AnalyticsService





* Full name: `\App\Services\AnalyticsService`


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


### getAnalyticsData

Get main analytics data based on period.

```php
public getAnalyticsData(int $userId, string $period = &#039;month&#039;, ?int $categoryId = null): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | None. |
| `$period` | **string** | `&#039;month&#039;` | None. |
| `$categoryId` | **?int** | `null` | None. |


**Return Value:**
* **Type:** array* **Description:** None.






***


### getExpenseTrends

Get expense trends data.

```php
public getExpenseTrends(int $userId, string $period = &#039;month&#039;): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | None. |
| `$period` | **string** | `&#039;month&#039;` | None. |


**Return Value:**
* **Type:** array* **Description:** None.






***


### getCategoryComparison

Get category comparison data.

```php
public getCategoryComparison(int $userId, string $period = &#039;month&#039;): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | None. |
| `$period` | **string** | `&#039;month&#039;` | None. |


**Return Value:**
* **Type:** array* **Description:** None.






***


### getSpendingPatterns

Get spending patterns data.

```php
public getSpendingPatterns(int $userId, string $period = &#039;month&#039;): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | None. |
| `$period` | **string** | `&#039;month&#039;` | None. |


**Return Value:**
* **Type:** array* **Description:** None.






***


### getIncomeAnalysis

Get income analysis data.

```php
public getIncomeAnalysis(int $userId, string $period = &#039;month&#039;): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | None. |
| `$period` | **string** | `&#039;month&#039;` | None. |


**Return Value:**
* **Type:** array* **Description:** None.






***


### getComparisonData

Get comparison data for comparing different periods.

```php
public getComparisonData(int $userId, string $period = &#039;year&#039;, string $compareWith = &#039;previous&#039;): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | None. |
| `$period` | **string** | `&#039;year&#039;` | None. |
| `$compareWith` | **string** | `&#039;previous&#039;` | None. |


**Return Value:**
* **Type:** array* **Description:** None.






***


### getUserCategories

Get available categories for the user.

```php
public getUserCategories(int $userId): \Illuminate\Support\Collection
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Support\Collection* **Description:** None.






***


### getDateRangeFromPeriod

Helper method to get date range from period.

```php
protected getDateRangeFromPeriod(string $period): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$period` | **string** | `N/A` | None. |


**Return Value:**
* **Type:** array* **Description:** None.






***


### getPreviousDateRange

Get previous date range based on current period.

```php
protected getPreviousDateRange(string $period): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$period` | **string** | `N/A` | None. |


**Return Value:**
* **Type:** array* **Description:** None.






***


### getComparisonDateRange

Get comparison date range based on period and comparison type.

```php
protected getComparisonDateRange(string $period, string $compareWith): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$period` | **string** | `N/A` | None. |
| `$compareWith` | **string** | `N/A` | None. |


**Return Value:**
* **Type:** array* **Description:** None.






***


### getExpenseBreakdown

Helper to get expense breakdown by category.

```php
protected getExpenseBreakdown(\Illuminate\Support\Collection $transactions): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$transactions` | **\Illuminate\Support\Collection** | `N/A` | None. |


**Return Value:**
* **Type:** array* **Description:** None.






***


### getDailyTrends

Helper to get daily transaction trends.

```php
protected getDailyTrends(\Illuminate\Support\Collection $transactions, array $dateRange): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$transactions` | **\Illuminate\Support\Collection** | `N/A` | None. |
| `$dateRange` | **array** | `N/A` | None. |


**Return Value:**
* **Type:** array* **Description:** None.






***


### getPeriodComparison

Helper to get period comparison data.

```php
protected getPeriodComparison(int $userId, string $period, ?int $categoryId = null): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | None. |
| `$period` | **string** | `N/A` | None. |
| `$categoryId` | **?int** | `null` | None. |


**Return Value:**
* **Type:** array* **Description:** None.






***


### getCategoriesWithTotals

Helper to get categories with totals.

```php
protected getCategoriesWithTotals(\Illuminate\Support\Collection $transactions): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$transactions` | **\Illuminate\Support\Collection** | `N/A` | None. |


**Return Value:**
* **Type:** array* **Description:** None.






***


### getWeekdayAnalysis

Helper to analyze spending by weekday.

```php
protected getWeekdayAnalysis(\Illuminate\Support\Collection $transactions): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$transactions` | **\Illuminate\Support\Collection** | `N/A` | None. |


**Return Value:**
* **Type:** array* **Description:** None.






***


### getTimeOfDayAnalysis

Helper to analyze spending by time of day.

```php
protected getTimeOfDayAnalysis(\Illuminate\Support\Collection $transactions): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$transactions` | **\Illuminate\Support\Collection** | `N/A` | None. |


**Return Value:**
* **Type:** array* **Description:** None.






***


### getLargestExpenses

Helper to get largest expenses.

```php
protected getLargestExpenses(\Illuminate\Support\Collection $transactions): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$transactions` | **\Illuminate\Support\Collection** | `N/A` | None. |


**Return Value:**
* **Type:** array* **Description:** None.






***


### getFrequentVendors

Helper to get most frequent vendors/payees.

```php
protected getFrequentVendors(\Illuminate\Support\Collection $transactions): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$transactions` | **\Illuminate\Support\Collection** | `N/A` | None. |


**Return Value:**
* **Type:** array* **Description:** None.






***


### getIncomeByCategory

Helper to get income by category.

```php
protected getIncomeByCategory(\Illuminate\Support\Collection $transactions): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$transactions` | **\Illuminate\Support\Collection** | `N/A` | None. |


**Return Value:**
* **Type:** array* **Description:** None.






***


### getIncomeTrends

Helper to get income trends over time.

```php
protected getIncomeTrends(int $userId, string $period): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | None. |
| `$period` | **string** | `N/A` | None. |


**Return Value:**
* **Type:** array* **Description:** None.






***


### getAnalyticsForPeriod

Helper to get analytics for a specific period.

```php
protected getAnalyticsForPeriod(int $userId, array $dateRange): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | None. |
| `$dateRange` | **array** | `N/A` | None. |


**Return Value:**
* **Type:** array* **Description:** None.






***


### calculatePercentChanges

Helper to calculate percent changes between two periods.

```php
protected calculatePercentChanges(array $current, array $comparison): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$current` | **array** | `N/A` | None. |
| `$comparison` | **array** | `N/A` | None. |


**Return Value:**
* **Type:** array* **Description:** None.






***



***
> Automatically generated on 2025-05-12
