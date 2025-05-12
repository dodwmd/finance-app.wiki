***

# LoginRequest





* Full name: `\App\Http\Requests\Auth\LoginRequest`
* Parent class: [`FormRequest`](../../../../Illuminate/Foundation/Http/FormRequest.md)




## Methods



### authorize

Determine if the user is authorized to make this request.

```php
public authorize(): bool
```









**Return Value:**
* **Type:** bool* **Description:** None.






***


### rules

Get the validation rules that apply to the request.

```php
public rules(): array&lt;string,\Illuminate\Contracts\Validation\ValidationRule|array|string&gt;
```









**Return Value:**
* **Type:** array<string,\Illuminate\Contracts\Validation\ValidationRule&#124;array&#124;string>* **Description:** None.






***


### authenticate

Attempt to authenticate the request's credentials.

```php
public authenticate(): void
```









**Return Value:**
* **Type:** void* **Description:** None.


**Throws:**
* [`ValidationException`](../../../../Illuminate/Validation/ValidationException.md) - 





***


### ensureIsNotRateLimited

Ensure the login request is not rate limited.

```php
public ensureIsNotRateLimited(): void
```









**Return Value:**
* **Type:** void* **Description:** None.


**Throws:**
* [`ValidationException`](../../../../Illuminate/Validation/ValidationException.md) - 





***


### throttleKey

Get the rate limiting throttle key for the request.

```php
public throttleKey(): string
```









**Return Value:**
* **Type:** string* **Description:** None.






***



***
> Automatically generated on 2025-05-12
