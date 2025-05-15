***

# FinancialGoal





* Full name: `\App\Models\FinancialGoal`
* Parent class: [`Model`](../../Illuminate/Database/Eloquent/Model.md)


## Properties



### fillable

The attributes that are mass assignable.

```php
protected array&lt;int,string&gt; $fillable = [&#039;user_id&#039;, &#039;category_id&#039;, &#039;name&#039;, &#039;target_amount&#039;, &#039;current_amount&#039;, &#039;type&#039;, &#039;start_date&#039;, &#039;target_date&#039;, &#039;description&#039;, &#039;is_completed&#039;, &#039;is_active&#039;]```



* Default value: `[&#039;user_id&#039;, &#039;category_id&#039;, &#039;name&#039;, &#039;target_amount&#039;, &#039;current_amount&#039;, &#039;type&#039;, &#039;start_date&#039;, &#039;target_date&#039;, &#039;description&#039;, &#039;is_completed&#039;, &#039;is_active&#039;]`




***


### casts

The attributes that should be cast.

```php
protected array&lt;string,string&gt; $casts = [&#039;target_amount&#039; =&gt; &#039;decimal:2&#039;, &#039;current_amount&#039; =&gt; &#039;decimal:2&#039;, &#039;start_date&#039; =&gt; &#039;date&#039;, &#039;target_date&#039; =&gt; &#039;date&#039;, &#039;is_completed&#039; =&gt; &#039;boolean&#039;, &#039;is_active&#039; =&gt; &#039;boolean&#039;]```



* Default value: `[&#039;target_amount&#039; =&gt; &#039;decimal:2&#039;, &#039;current_amount&#039; =&gt; &#039;decimal:2&#039;, &#039;start_date&#039; =&gt; &#039;date&#039;, &#039;target_date&#039; =&gt; &#039;date&#039;, &#039;is_completed&#039; =&gt; &#039;boolean&#039;, &#039;is_active&#039; =&gt; &#039;boolean&#039;]`




***



## Methods



### user

Get the user that owns the financial goal.

```php
public user(): \Illuminate\Database\Eloquent\Relations\BelongsTo
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\BelongsTo* **Description:** None.






***


### category

Get the category associated with this financial goal.

```php
public category(): \Illuminate\Database\Eloquent\Relations\BelongsTo
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\BelongsTo* **Description:** None.






***


### scopeActive

Scope a query to only include active goals.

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


### scopeIncomplete

Scope a query to only include incomplete goals.

```php
public scopeIncomplete(\Illuminate\Database\Eloquent\Builder $query): \Illuminate\Database\Eloquent\Builder
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$query` | **\Illuminate\Database\Eloquent\Builder** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Builder* **Description:** None.






***


### scopeCompleted

Scope a query to only include completed goals.

```php
public scopeCompleted(\Illuminate\Database\Eloquent\Builder $query): \Illuminate\Database\Eloquent\Builder
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$query` | **\Illuminate\Database\Eloquent\Builder** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Builder* **Description:** None.






***


### scopeDueWithin

Scope a query to include goals that are due within a certain timeframe.

```php
public scopeDueWithin(\Illuminate\Database\Eloquent\Builder $query, int $days): \Illuminate\Database\Eloquent\Builder
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$query` | **\Illuminate\Database\Eloquent\Builder** | `N/A` | None. |
| `$days` | **int** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Builder* **Description:** None.






***


### getProgressPercentageAttribute

Calculate the percentage of progress towards the goal.

```php
public getProgressPercentageAttribute(): float
```









**Return Value:**
* **Type:** float* **Description:** None.






***


### getRemainingAmountAttribute

Calculate the remaining amount to reach the goal.

```php
public getRemainingAmountAttribute(): float
```









**Return Value:**
* **Type:** float* **Description:** None.






***



***
> Automatically generated on 2025-05-15
