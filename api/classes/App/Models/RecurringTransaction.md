***

# RecurringTransaction





* Full name: `\App\Models\RecurringTransaction`
* Parent class: [`Model`](../../Illuminate/Database/Eloquent/Model.md)


## Properties



### fillable

The attributes that are mass assignable.

```php
protected array&lt;int,string&gt; $fillable = [&#039;user_id&#039;, &#039;description&#039;, &#039;amount&#039;, &#039;type&#039;, &#039;category_id&#039;, &#039;frequency&#039;, &#039;start_date&#039;, &#039;end_date&#039;, &#039;next_due_date&#039;, &#039;last_processed_date&#039;, &#039;status&#039;]```



* Default value: `[&#039;user_id&#039;, &#039;description&#039;, &#039;amount&#039;, &#039;type&#039;, &#039;category_id&#039;, &#039;frequency&#039;, &#039;start_date&#039;, &#039;end_date&#039;, &#039;next_due_date&#039;, &#039;last_processed_date&#039;, &#039;status&#039;]`




***


### casts

The attributes that should be cast.

```php
protected array&lt;string,string&gt; $casts = [&#039;amount&#039; =&gt; &#039;decimal:2&#039;, &#039;start_date&#039; =&gt; &#039;date&#039;, &#039;end_date&#039; =&gt; &#039;date&#039;, &#039;next_due_date&#039; =&gt; &#039;date&#039;, &#039;last_processed_date&#039; =&gt; &#039;date&#039;]```



* Default value: `[&#039;amount&#039; =&gt; &#039;decimal:2&#039;, &#039;start_date&#039; =&gt; &#039;date&#039;, &#039;end_date&#039; =&gt; &#039;date&#039;, &#039;next_due_date&#039; =&gt; &#039;date&#039;, &#039;last_processed_date&#039; =&gt; &#039;date&#039;]`




***



## Methods



### user

Get the user that owns the recurring transaction.

```php
public user(): \Illuminate\Database\Eloquent\Relations\BelongsTo
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\BelongsTo* **Description:** None.






***


### category

Get the category that this recurring transaction belongs to.

```php
public category(): \Illuminate\Database\Eloquent\Relations\BelongsTo
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\BelongsTo* **Description:** None.






***


### calculateNextDueDate

Calculate the next occurrence date based on frequency and current date.

```php
public calculateNextDueDate(?\Illuminate\Support\Carbon $fromDate = null): \Illuminate\Support\Carbon
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$fromDate` | **?\Illuminate\Support\Carbon** | `null` | None. |


**Return Value:**
* **Type:** \Illuminate\Support\Carbon* **Description:** None.






***


### isActive

Check if the recurring transaction is active.

```php
public isActive(): bool
```









**Return Value:**
* **Type:** bool* **Description:** None.






***


### shouldGenerateTransaction

Check if a transaction should be generated for the current date.

```php
public shouldGenerateTransaction(): bool
```









**Return Value:**
* **Type:** bool* **Description:** None.






***



***
> Automatically generated on 2025-05-11
