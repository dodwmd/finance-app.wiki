***

# BankAccount





* Full name: `\App\Models\BankAccount`
* Parent class: [`Model`](../../Illuminate/Database/Eloquent/Model.md)


## Properties



### fillable

The attributes that are mass assignable.

```php
protected array&lt;int,string&gt; $fillable = [
    &#039;user_id&#039;,
    &#039;account_name&#039;,
    // User-facing account name
    &#039;type&#039;,
    // &#039;bank&#039;, &#039;credit_card&#039;, &#039;cash&#039; - Broad type
    &#039;bank_name&#039;,
    &#039;branch_name&#039;,
    &#039;account_type&#039;,
    // More specific type like &#039;chequing&#039;, &#039;savings&#039;
    &#039;account_number&#039;,
    &#039;bsb&#039;,
    &#039;currency&#039;,
    &#039;opening_balance&#039;,
    &#039;current_balance&#039;,
    &#039;is_active&#039;,
    &#039;chart_of_account_id&#039;,
]```



* Default value: `[
    &#039;user_id&#039;,
    &#039;account_name&#039;,
    // User-facing account name
    &#039;type&#039;,
    // &#039;bank&#039;, &#039;credit_card&#039;, &#039;cash&#039; - Broad type
    &#039;bank_name&#039;,
    &#039;branch_name&#039;,
    &#039;account_type&#039;,
    // More specific type like &#039;chequing&#039;, &#039;savings&#039;
    &#039;account_number&#039;,
    &#039;bsb&#039;,
    &#039;currency&#039;,
    &#039;opening_balance&#039;,
    &#039;current_balance&#039;,
    &#039;is_active&#039;,
    &#039;chart_of_account_id&#039;,
]`




***


### casts

The attributes that should be cast.

```php
protected array&lt;string,string&gt; $casts = [&#039;opening_balance&#039; =&gt; &#039;decimal:2&#039;, &#039;current_balance&#039; =&gt; &#039;decimal:2&#039;, &#039;type&#039; =&gt; &#039;string&#039;]```



* Default value: `[&#039;opening_balance&#039; =&gt; &#039;decimal:2&#039;, &#039;current_balance&#039; =&gt; &#039;decimal:2&#039;, &#039;type&#039; =&gt; &#039;string&#039;]`




***



## Methods



### user

Get the user that owns the bank account.

```php
public user(): \Illuminate\Database\Eloquent\Relations\BelongsTo
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\BelongsTo* **Description:** None.






***


### transactions

Get the transactions for the bank account.

```php
public transactions(): \Illuminate\Database\Eloquent\Relations\HasMany
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\HasMany* **Description:** None.






***


### latestTransaction

Get the latest transaction for the bank account.

```php
public latestTransaction(): \Illuminate\Database\Eloquent\Relations\HasOne
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\HasOne* **Description:** None.






***


### setBsbAttribute

Set the BSB, stripping non-numeric characters.

```php
public setBsbAttribute(?string $value): void
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$value` | **?string** | `N/A` | None. |


**Return Value:**
* **Type:** void* **Description:** None.






***


### getFormattedBsbAttribute

Get the BSB formatted for display (e.g., XXX-XXX).

```php
public getFormattedBsbAttribute(): ?string
```









**Return Value:**
* **Type:** ?string* **Description:** None.






***



***
> Automatically generated on 2025-05-14
