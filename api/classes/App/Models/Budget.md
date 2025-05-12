***

# Budget





* Full name: `\App\Models\Budget`
* Parent class: [`Model`](../../Illuminate/Database/Eloquent/Model.md)


## Properties



### fillable

The attributes that are mass assignable.

```php
protected array&lt;int,string&gt; $fillable = [&#039;user_id&#039;, &#039;category_id&#039;, &#039;name&#039;, &#039;amount&#039;, &#039;period&#039;, &#039;start_date&#039;, &#039;end_date&#039;, &#039;notes&#039;, &#039;is_active&#039;]```



* Default value: `[&#039;user_id&#039;, &#039;category_id&#039;, &#039;name&#039;, &#039;amount&#039;, &#039;period&#039;, &#039;start_date&#039;, &#039;end_date&#039;, &#039;notes&#039;, &#039;is_active&#039;]`




***


### casts

The attributes that should be cast.

```php
protected array&lt;string,string&gt; $casts = [&#039;amount&#039; =&gt; &#039;decimal:2&#039;, &#039;start_date&#039; =&gt; &#039;date&#039;, &#039;end_date&#039; =&gt; &#039;date&#039;, &#039;is_active&#039; =&gt; &#039;boolean&#039;]```



* Default value: `[&#039;amount&#039; =&gt; &#039;decimal:2&#039;, &#039;start_date&#039; =&gt; &#039;date&#039;, &#039;end_date&#039; =&gt; &#039;date&#039;, &#039;is_active&#039; =&gt; &#039;boolean&#039;]`




***



## Methods



### user

Get the user that owns the budget.

```php
public user(): \Illuminate\Database\Eloquent\Relations\BelongsTo
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\BelongsTo* **Description:** None.






***


### category

Get the category associated with this budget.

```php
public category(): \Illuminate\Database\Eloquent\Relations\BelongsTo
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\BelongsTo* **Description:** None.






***


### scopeActive

Scope a query to only include active budgets.

```php
public scopeActive(\Illuminate\Database\Eloquent\Builder $query): \Illuminate\Database\Eloquent\Builder
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$query` | **\Illuminate\Database\Eloquent\Builder** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Builder* **Description:** None.






***


### scopeByPeriod

Scope a query to include budgets for a specific period.

```php
public scopeByPeriod(\Illuminate\Database\Eloquent\Builder $query, string $period): \Illuminate\Database\Eloquent\Builder
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$query` | **\Illuminate\Database\Eloquent\Builder** | `N/A` | None. |
| `$period` | **string** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Builder* **Description:** None.






***


### scopeCurrent

Scope a query to include budgets for the current date.

```php
public scopeCurrent(\Illuminate\Database\Eloquent\Builder $query): \Illuminate\Database\Eloquent\Builder
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$query` | **\Illuminate\Database\Eloquent\Builder** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Builder* **Description:** None.






***



***
> Automatically generated on 2025-05-12
