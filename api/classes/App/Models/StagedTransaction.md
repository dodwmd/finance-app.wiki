***

# StagedTransaction





* Full name: `\App\Models\StagedTransaction`
* Parent class: [`Model`](../../Illuminate/Database/Eloquent/Model.md)


## Properties



### fillable

The attributes that are mass assignable.

```php
protected array&lt;int,string&gt; $fillable = [
    &#039;user_id&#039;,
    &#039;bank_account_id&#039;,
    &#039;bank_statement_import_id&#039;,
    &#039;transaction_date&#039;,
    &#039;description&#039;,
    &#039;amount&#039;,
    &#039;type&#039;,
    // &#039;credit&#039; or &#039;debit&#039;
    &#039;original_raw_data&#039;,
    &#039;data_hash&#039;,
    &#039;status&#039;,
    // e.g., pending_review, imported, ignored, potential_duplicate
    &#039;suggested_category_id&#039;,
    &#039;approved_by_user_id&#039;,
    &#039;approved_at&#039;,
    &#039;ignored_by_user_id&#039;,
    &#039;ignored_at&#039;,
    &#039;matched_transaction_id&#039;,
    &#039;notes&#039;,
]```



* Default value: `[
    &#039;user_id&#039;,
    &#039;bank_account_id&#039;,
    &#039;bank_statement_import_id&#039;,
    &#039;transaction_date&#039;,
    &#039;description&#039;,
    &#039;amount&#039;,
    &#039;type&#039;,
    // &#039;credit&#039; or &#039;debit&#039;
    &#039;original_raw_data&#039;,
    &#039;data_hash&#039;,
    &#039;status&#039;,
    // e.g., pending_review, imported, ignored, potential_duplicate
    &#039;suggested_category_id&#039;,
    &#039;approved_by_user_id&#039;,
    &#039;approved_at&#039;,
    &#039;ignored_by_user_id&#039;,
    &#039;ignored_at&#039;,
    &#039;matched_transaction_id&#039;,
    &#039;notes&#039;,
]`




***


### casts

The attributes that should be cast.

```php
protected array&lt;string,string&gt; $casts = [
    &#039;transaction_date&#039; =&gt; &#039;date&#039;,
    &#039;amount&#039; =&gt; &#039;decimal:2&#039;,
    &#039;original_raw_data&#039; =&gt; &#039;array&#039;,
    // If storing CSV row as JSON
    &#039;ignored_at&#039; =&gt; &#039;datetime&#039;,
]```



* Default value: `[
    &#039;transaction_date&#039; =&gt; &#039;date&#039;,
    &#039;amount&#039; =&gt; &#039;decimal:2&#039;,
    &#039;original_raw_data&#039; =&gt; &#039;array&#039;,
    // If storing CSV row as JSON
    &#039;ignored_at&#039; =&gt; &#039;datetime&#039;,
]`




***



## Methods



### newFactory

Create a new factory instance for the model.

```php
protected static newFactory(): \Database\Factories\StagedTransactionFactory
```



* This method is **static**.





**Return Value:**
* **Type:** \Database\Factories\StagedTransactionFactory* **Description:** None.






***


### user

Get the user that owns the staged transaction.

```php
public user(): \Illuminate\Database\Eloquent\Relations\BelongsTo
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\BelongsTo* **Description:** None.






***


### bankAccount

Get the bank account associated with the staged transaction.

```php
public bankAccount(): \Illuminate\Database\Eloquent\Relations\BelongsTo
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\BelongsTo* **Description:** None.






***


### bankStatementImport

Get the bank statement import associated with the staged transaction.

```php
public bankStatementImport(): \Illuminate\Database\Eloquent\Relations\BelongsTo
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\BelongsTo* **Description:** None.






***


### matchedTransaction

Get the matched transaction for the staged transaction.

```php
public matchedTransaction(): \Illuminate\Database\Eloquent\Relations\BelongsTo
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\BelongsTo* **Description:** None.






***


### suggestedCategory

Get the suggested category for the staged transaction.

```php
public suggestedCategory(): \Illuminate\Database\Eloquent\Relations\BelongsTo
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\BelongsTo* **Description:** None.






***



***
> Automatically generated on 2025-05-14
