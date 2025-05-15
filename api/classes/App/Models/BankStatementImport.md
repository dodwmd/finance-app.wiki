***

# BankStatementImport





* Full name: `\App\Models\BankStatementImport`
* Parent class: [`Model`](../../Illuminate/Database/Eloquent/Model.md)


## Properties



### fillable

The attributes that are mass assignable.

```php
protected array&lt;int,string&gt; $fillable = [&#039;user_id&#039;, &#039;bank_account_id&#039;, &#039;original_file_path&#039;, &#039;original_filename&#039;, &#039;file_hash&#039;, &#039;status&#039;, &#039;original_headers&#039;, &#039;column_mapping&#039;, &#039;total_row_count&#039;, &#039;processed_row_count&#039;]```



* Default value: `[&#039;user_id&#039;, &#039;bank_account_id&#039;, &#039;original_file_path&#039;, &#039;original_filename&#039;, &#039;file_hash&#039;, &#039;status&#039;, &#039;original_headers&#039;, &#039;column_mapping&#039;, &#039;total_row_count&#039;, &#039;processed_row_count&#039;]`




***


### casts

The attributes that should be cast to native types.

```php
protected array $casts = [&#039;original_headers&#039; =&gt; &#039;array&#039;, &#039;column_mapping&#039; =&gt; &#039;array&#039;, &#039;total_row_count&#039; =&gt; &#039;integer&#039;, &#039;processed_row_count&#039; =&gt; &#039;integer&#039;]```



* Default value: `[&#039;original_headers&#039; =&gt; &#039;array&#039;, &#039;column_mapping&#039; =&gt; &#039;array&#039;, &#039;total_row_count&#039; =&gt; &#039;integer&#039;, &#039;processed_row_count&#039; =&gt; &#039;integer&#039;]`




***



## Methods



### newFactory

Create a new factory instance for the model.

```php
protected static newFactory(): \Database\Factories\BankStatementImportFactory
```



* This method is **static**.





**Return Value:**
* **Type:** \Database\Factories\BankStatementImportFactory* **Description:** None.






***


### user

Get the user that owns the bank statement import.

```php
public user(): \Illuminate\Database\Eloquent\Relations\BelongsTo
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\BelongsTo* **Description:** None.






***


### bankAccount

Get the bank account that owns the bank statement import.

```php
public bankAccount(): \Illuminate\Database\Eloquent\Relations\BelongsTo
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\BelongsTo* **Description:** None.






***


### stagedTransactions

Get the staged transactions for the bank statement import.

```php
public stagedTransactions(): \Illuminate\Database\Eloquent\Relations\HasMany
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\HasMany* **Description:** None.






***



***
> Automatically generated on 2025-05-15
