***

# AuthenticatedSessionController





* Full name: `\App\Http\Controllers\Auth\AuthenticatedSessionController`
* Parent class: [`\App\Http\Controllers\Controller`](../Controller.md)




## Methods



### create

Display the login view.

```php
public create(): \Illuminate\View\View
```









**Return Value:**
* **Type:** \Illuminate\View\View* **Description:** None.






***


### store

Handle an incoming authentication request.

```php
public store(\App\Http\Requests\Auth\LoginRequest $request): \Illuminate\Http\RedirectResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\App\Http\Requests\Auth\LoginRequest** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\RedirectResponse* **Description:** None.






***


### destroy

Destroy an authenticated session.

```php
public destroy(\Illuminate\Http\Request $request): \Illuminate\Http\RedirectResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\RedirectResponse* **Description:** None.






***



***
> Automatically generated on 2025-05-14
