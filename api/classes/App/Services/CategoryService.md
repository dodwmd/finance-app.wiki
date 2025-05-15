***

# CategoryService





* Full name: `\App\Services\CategoryService`




## Methods



### createCategory

Create a new category.

```php
public createCategory(array $data): \App\Models\Category
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$data` | **array** | `N/A` | None. |


**Return Value:**
* **Type:** \App\Models\Category* **Description:** None.






***


### getCategoriesByUser

Get all categories for a user.

```php
public getCategoriesByUser(int $userId): \Illuminate\Database\Eloquent\Collection
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$userId` | **int** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Collection* **Description:** None.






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


### createDefaultCategoriesForUser

Create default categories for a new user.

```php
public createDefaultCategoriesForUser(\App\Models\User $user): void
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$user` | **\App\Models\User** | `N/A` | None. |


**Return Value:**
* **Type:** void* **Description:** None.






***


### deleteCategory

Delete a category.

```php
public deleteCategory(int $categoryId): bool
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$categoryId` | **int** | `N/A` | None. |


**Return Value:**
* **Type:** bool* **Description:** None.






***


### updateCategory

Update a category.

```php
public updateCategory(int $categoryId, array $data): bool
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$categoryId` | **int** | `N/A` | None. |
| `$data` | **array** | `N/A` | None. |


**Return Value:**
* **Type:** bool* **Description:** None.






***


### generateRandomColor

Generate a random color for a new category.

```php
public generateRandomColor(): string
```









**Return Value:**
* **Type:** string* **Description:** None.






***



***
> Automatically generated on 2025-05-15
