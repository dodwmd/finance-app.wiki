***

# BankAccountPolicy





* Full name: `\App\Policies\BankAccountPolicy`




## Methods



### viewAny

Determine whether the user can view any models.

```php
public viewAny(\App\Models\User $_user): bool
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$_user` | **\App\Models\User** | `N/A` | None. |


**Return Value:**
* **Type:** bool* **Description:** None.






***


### view

Determine whether the user can view the model.

```php
public view(\App\Models\User $user, \App\Models\BankAccount $bankAccount): bool
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$user` | **\App\Models\User** | `N/A` | None. |
| `$bankAccount` | **\App\Models\BankAccount** | `N/A` | None. |


**Return Value:**
* **Type:** bool* **Description:** None.






***


### create

Determine whether the user can create models.

```php
public create(\App\Models\User $_user): bool
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$_user` | **\App\Models\User** | `N/A` | None. |


**Return Value:**
* **Type:** bool* **Description:** None.






***


### update

Determine whether the user can update the model.

```php
public update(\App\Models\User $user, \App\Models\BankAccount $bankAccount): bool
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$user` | **\App\Models\User** | `N/A` | None. |
| `$bankAccount` | **\App\Models\BankAccount** | `N/A` | None. |


**Return Value:**
* **Type:** bool* **Description:** None.






***


### delete

Determine whether the user can delete the model.

```php
public delete(\App\Models\User $user, \App\Models\BankAccount $bankAccount): bool
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$user` | **\App\Models\User** | `N/A` | None. |
| `$bankAccount` | **\App\Models\BankAccount** | `N/A` | None. |


**Return Value:**
* **Type:** bool* **Description:** None.






***


### restore

Determine whether the user can restore the model.

```php
public restore(\App\Models\User $user, \App\Models\BankAccount $bankAccount): bool
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$user` | **\App\Models\User** | `N/A` | None. |
| `$bankAccount` | **\App\Models\BankAccount** | `N/A` | None. |


**Return Value:**
* **Type:** bool* **Description:** None.






***


### forceDelete

Determine whether the user can permanently delete the model.

```php
public forceDelete(\App\Models\User $user, \App\Models\BankAccount $bankAccount): bool
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$user` | **\App\Models\User** | `N/A` | None. |
| `$bankAccount` | **\App\Models\BankAccount** | `N/A` | None. |


**Return Value:**
* **Type:** bool* **Description:** None.






***



***
> Automatically generated on 2025-05-14
