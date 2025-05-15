***

# TransactionRepository





* Full name: `\App\Repositories\TransactionRepository`
* Parent class: [`\App\Repositories\BaseRepository`](./BaseRepository.md)
* This class implements:
  * [`\App\Contracts\Repositories\TransactionRepositoryInterface`](../Contracts/Repositories/TransactionRepositoryInterface.md)



## Methods



### __construct

TransactionRepository constructor.

```php
public __construct(\App\Models\Transaction $model): mixed
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$model` | **\App\Models\Transaction** | `N/A` | None. |


**Return Value:**
* **Type:** mixed* **Description:** None.






***


### getByUserId

Get transactions by user ID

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


### getByUserIdAndType

Get transactions by user ID and type

```php
public getByUserIdAndType(int $userId, string $type): \Illuminate\Database\Eloquent\Collection
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | None. |
| `$type` | **string** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Collection* **Description:** None.






***


### getByDateRange

Get transactions by date range

```php
public getByDateRange(int $userId, string $startDate, string $endDate): \Illuminate\Database\Eloquent\Collection
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | None. |
| `$startDate` | **string** | `N/A` | None. |
| `$endDate` | **string** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Collection* **Description:** None.






***


### getSumByType

Get sum of transactions by type

```php
public getSumByType(int $userId, string $type): float
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | None. |
| `$type` | **string** | `N/A` | None. |


**Return Value:**
* **Type:** float* **Description:** None.






***



## Inherited methods


### __construct

BaseRepository constructor.

```php
public __construct(\Illuminate\Database\Eloquent\Model $model): mixed
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$model` | **\Illuminate\Database\Eloquent\Model** | `N/A` | None. |


**Return Value:**
* **Type:** mixed* **Description:** None.






***

### all

Get all records

```php
public all(array $columns = [&#039;*&#039;]): \Illuminate\Database\Eloquent\Collection
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$columns` | **array** | `[&#039;*&#039;]` | None. |


**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Collection* **Description:** None.






***

### find

Find record by id

```php
public find(int|string $id, array $columns = [&#039;*&#039;]): ?\Illuminate\Database\Eloquent\Model
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$id` | **int&#124;string** | `N/A` | None. |
| `$columns` | **array** | `[&#039;*&#039;]` | None. |


**Return Value:**
* **Type:** ?\Illuminate\Database\Eloquent\Model* **Description:** None.






***

### create

Create new record

```php
public create(array $data): \Illuminate\Database\Eloquent\Model
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$data` | **array** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Model* **Description:** None.






***

### update

Update record

```php
public update(int|string $id, array $data): \Illuminate\Database\Eloquent\Model
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$id` | **int&#124;string** | `N/A` | None. |
| `$data` | **array** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Model* **Description:** None.






***

### delete

Delete record

```php
public delete(int|string $id): void
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$id` | **int&#124;string** | `N/A` | None. |


**Return Value:**
* **Type:** void* **Description:** None.






***


***
> Automatically generated on 2025-05-15
