***

# User





* Full name: `\App\Models\User`
* Parent class: [`User`](../../Illuminate/Foundation/Auth/User.md)


## Properties



### fillable

The attributes that are mass assignable.

```php
protected list&lt;string&gt; $fillable = [&#039;name&#039;, &#039;email&#039;, &#039;password&#039;, &#039;provider&#039;, &#039;provider_id&#039;, &#039;avatar&#039;]```



* Default value: `[&#039;name&#039;, &#039;email&#039;, &#039;password&#039;, &#039;provider&#039;, &#039;provider_id&#039;, &#039;avatar&#039;]`




***


### hidden

The attributes that should be hidden for serialization.

```php
protected list&lt;string&gt; $hidden = [&#039;password&#039;, &#039;remember_token&#039;]```



* Default value: `[&#039;password&#039;, &#039;remember_token&#039;]`




***



## Methods



### casts

Get the attributes that should be cast.

```php
protected casts(): array&lt;string,string&gt;
```









**Return Value:**
* **Type:** array<string,string>* **Description:** None.






***


### transactions

Get the transactions for the user.

```php
public transactions(): \Illuminate\Database\Eloquent\Relations\HasMany
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\HasMany* **Description:** None.






***


### recurringTransactions

Get the recurring transactions for the user.

```php
public recurringTransactions(): \Illuminate\Database\Eloquent\Relations\HasMany
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\HasMany* **Description:** None.






***


### categories

Get the categories for the user.

```php
public categories(): \Illuminate\Database\Eloquent\Relations\HasMany
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\HasMany* **Description:** None.






***


### budgets

Get the budgets for the user.

```php
public budgets(): \Illuminate\Database\Eloquent\Relations\HasMany
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\HasMany* **Description:** None.






***


### chartOfAccounts

Get the chart of accounts for the user.

```php
public chartOfAccounts(): \Illuminate\Database\Eloquent\Relations\HasMany
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\HasMany* **Description:** None.






***


### bankAccounts

Get the bank accounts for the user.

```php
public bankAccounts(): \Illuminate\Database\Eloquent\Relations\HasMany
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\HasMany* **Description:** None.






***



***
> Automatically generated on 2025-05-14
