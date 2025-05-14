***

# AuthController





* Full name: `\App\Http\Controllers\Api\V1\AuthController`
* Parent class: [`\App\Http\Controllers\Controller`](../../Controller.md)




## Methods



### login

Create a new API token for the user.

```php
public login(\Illuminate\Http\Request $request): \Illuminate\Http\JsonResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\JsonResponse* **Description:** None.






***


### user

Get the authenticated user.

```php
public user(\Illuminate\Http\Request $request): \Illuminate\Http\JsonResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\JsonResponse* **Description:** None.






***


### logout

Revoke the user's current API token.

```php
public logout(\Illuminate\Http\Request $request): \Illuminate\Http\JsonResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\JsonResponse* **Description:** None.






***


### logoutAll

Revoke all of the user's API tokens.

```php
public logoutAll(\Illuminate\Http\Request $request): \Illuminate\Http\JsonResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\JsonResponse* **Description:** None.






***



***
> Automatically generated on 2025-05-14
