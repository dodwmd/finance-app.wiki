***

# Category





* Full name: `\App\Models\Category`
* Parent class: [`Model`](../../Illuminate/Database/Eloquent/Model.md)


## Properties



### fillable

The attributes that are mass assignable.

```php
protected array&lt;int,string&gt; $fillable = [
    &#039;name&#039;,
    &#039;type&#039;,
    &#039;user_id&#039;,
    &#039;color&#039;,
    // Optional field for UI display
    &#039;icon&#039;,
]```



* Default value: `[
    &#039;name&#039;,
    &#039;type&#039;,
    &#039;user_id&#039;,
    &#039;color&#039;,
    // Optional field for UI display
    &#039;icon&#039;,
]`




***



## Methods



### user

Get the user that owns the category.

```php
public user(): \Illuminate\Database\Eloquent\Relations\BelongsTo
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\BelongsTo* **Description:** None.






***


### transactions

Get the transactions that belong to this category.

```php
public transactions(): \Illuminate\Database\Eloquent\Relations\HasMany
```









**Return Value:**
* **Type:** \Illuminate\Database\Eloquent\Relations\HasMany* **Description:** None.






***



***
> Automatically generated on 2025-05-11
