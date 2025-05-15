***

# SocialAuthController





* Full name: `\App\Http\Controllers\Auth\SocialAuthController`
* Parent class: [`\App\Http\Controllers\Controller`](../Controller.md)




## Methods



### redirect

Redirect the user to the provider authentication page.

```php
public redirect(string $provider): \Symfony\Component\HttpFoundation\RedirectResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$provider` | **string** | `N/A` | None. |


**Return Value:**
* **Type:** \Symfony\Component\HttpFoundation\RedirectResponse* **Description:** None.






***


### callback

Obtain the user information from the provider.

```php
public callback(string $provider): \Illuminate\Http\RedirectResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$provider` | **string** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\RedirectResponse* **Description:** None.






***



***
> Automatically generated on 2025-05-15
