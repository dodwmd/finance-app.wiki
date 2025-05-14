***

# ChartOfAccount





* Full name: `\App\Models\ChartOfAccount`
* Parent class: [`Model`](../../Illuminate/Database/Eloquent/Model.md)


## Properties



### fillable

The attributes that are mass assignable.

```php
protected array&lt;int,string&gt; $fillable = [&#039;user_id&#039;, &#039;account_code&#039;, &#039;name&#039;, &#039;type&#039;, &#039;description&#039;, &#039;parent_id&#039;, &#039;is_active&#039;, &#039;allow_direct_posting&#039;, &#039;system_account_tag&#039;]```



* Default value: `[&#039;user_id&#039;, &#039;account_code&#039;, &#039;name&#039;, &#039;type&#039;, &#039;description&#039;, &#039;parent_id&#039;, &#039;is_active&#039;, &#039;allow_direct_posting&#039;, &#039;system_account_tag&#039;]`




***


### casts

The attributes that should be cast.

```php
protected array&lt;string,string&gt; $casts = [&#039;is_active&#039; =&gt; &#039;boolean&#039;, &#039;allow_direct_posting&#039; =&gt; &#039;boolean&#039;]```



* Default value: `[&#039;is_active&#039; =&gt; &#039;boolean&#039;, &#039;allow_direct_posting&#039; =&gt; &#039;boolean&#039;]`




***



## Methods



### user

Get the user that owns the chart of account.

```php
public user(): \Illuminate\Database\Eloquent\Relations\BelongsTo
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\BelongsTo* **Description:** None.






***


### parent

Get the parent account of this account.

```php
public parent(): \Illuminate\Database\Eloquent\Relations\BelongsTo
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\BelongsTo* **Description:** None.






***


### children

Get the child accounts of this account.

```php
public children(): \Illuminate\Database\Eloquent\Relations\HasMany
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\HasMany* **Description:** None.






***


### scopeActive



```php
public scopeActive(mixed $query): mixed
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$query` | **mixed** | `N/A` | None. |


**Return Value:**
* **Type:** mixed* **Description:** None.






***


### scopeDirectPosting



```php
public scopeDirectPosting(mixed $query): mixed
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$query` | **mixed** | `N/A` | None. |


**Return Value:**
* **Type:** mixed* **Description:** None.






***



***
> Automatically generated on 2025-05-14
