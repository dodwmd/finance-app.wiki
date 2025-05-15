***

# Transaction





* Full name: `\App\Models\Transaction`
* Parent class: [`Model`](../../Illuminate/Database/Eloquent/Model.md)


## Properties



### fillable

The attributes that are mass assignable.

```php
protected array&lt;int,string&gt; $fillable = [&#039;user_id&#039;, &#039;bank_account_id&#039;, &#039;description&#039;, &#039;amount&#039;, &#039;type&#039;, &#039;category_id&#039;, &#039;transaction_date&#039;]```



* Default value: `[&#039;user_id&#039;, &#039;bank_account_id&#039;, &#039;description&#039;, &#039;amount&#039;, &#039;type&#039;, &#039;category_id&#039;, &#039;transaction_date&#039;]`




***


### casts

The attributes that should be cast.

```php
protected array&lt;string,string&gt; $casts = [&#039;amount&#039; =&gt; &#039;decimal:2&#039;, &#039;transaction_date&#039; =&gt; &#039;datetime&#039;]```



* Default value: `[&#039;amount&#039; =&gt; &#039;decimal:2&#039;, &#039;transaction_date&#039; =&gt; &#039;datetime&#039;]`




***



## Methods



### user

Get the user that owns the transaction.

```php
public user(): \Illuminate\Database\Eloquent\Relations\BelongsTo
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\BelongsTo* **Description:** None.






***


### category

Get the category that this transaction belongs to.

```php
public category(): \Illuminate\Database\Eloquent\Relations\BelongsTo
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\BelongsTo* **Description:** None.






***


### bankAccount

Get the bank account that this transaction belongs to.

```php
public bankAccount(): \Illuminate\Database\Eloquent\Relations\BelongsTo
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\BelongsTo* **Description:** None.






***


### matchedStagedTransaction

Get the staged transaction that this transaction was matched by (if any).

```php
public matchedStagedTransaction(): \Illuminate\Database\Eloquent\Relations\HasOne
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\HasOne* **Description:** None.






***



***
> Automatically generated on 2025-05-15
