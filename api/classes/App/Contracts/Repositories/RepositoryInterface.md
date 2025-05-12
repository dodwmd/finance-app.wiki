***

# RepositoryInterface





* Full name: `\App\Contracts\Repositories\RepositoryInterface`






## Methods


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
> Automatically generated on 2025-05-12
