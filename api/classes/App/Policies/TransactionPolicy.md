***

# TransactionPolicy





* Full name: `\App\Policies\TransactionPolicy`




## Methods



### view

Determine whether the user can view the model.

```php
public view(\App\Models\User $user, \App\Models\Transaction $transaction): bool
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$user` | **\App\Models\User** | `N/A` | None. |
| `$transaction` | **\App\Models\Transaction** | `N/A` | None. |


**Return Value:**
* **Type:** bool* **Description:** None.






***


### update

Determine whether the user can update the model.

```php
public update(\App\Models\User $user, \App\Models\Transaction $transaction): bool
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$user` | **\App\Models\User** | `N/A` | None. |
| `$transaction` | **\App\Models\Transaction** | `N/A` | None. |


**Return Value:**
* **Type:** bool* **Description:** None.






***


### delete

Determine whether the user can delete the model.

```php
public delete(\App\Models\User $user, \App\Models\Transaction $transaction): bool
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$user` | **\App\Models\User** | `N/A` | None. |
| `$transaction` | **\App\Models\Transaction** | `N/A` | None. |


**Return Value:**
* **Type:** bool* **Description:** None.






***



***
> Automatically generated on 2025-05-11
