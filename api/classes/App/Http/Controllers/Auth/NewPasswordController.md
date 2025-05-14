***

# NewPasswordController





* Full name: `\App\Http\Controllers\Auth\NewPasswordController`
* Parent class: [`\App\Http\Controllers\Controller`](../Controller.md)




## Methods



### create

Display the password reset view.

```php
public create(\Illuminate\Http\Request $request): \Illuminate\View\View
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\View\View* **Description:** None.






***


### store

Handle an incoming new password request.

```php
public store(\Illuminate\Http\Request $request): \Illuminate\Http\RedirectResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\RedirectResponse* **Description:** None.


**Throws:**
* [`ValidationException`](../../../../Illuminate/Validation/ValidationException.md) - 





***



***
> Automatically generated on 2025-05-14
