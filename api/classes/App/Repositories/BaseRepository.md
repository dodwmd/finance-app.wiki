***

# BaseRepository





* Full name: `\App\Repositories\BaseRepository`
* This class implements:
  * [`\App\Contracts\Repositories\RepositoryInterface`](../Contracts/Repositories/RepositoryInterface.md)* This class is an **Abstract class**


## Properties



### model



```php
protected \Illuminate\Database\Eloquent\Model $model```







***



## Methods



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
> Automatically generated on 2025-05-14
