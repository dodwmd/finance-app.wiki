***

# GenerateSampleTransactions





* Full name: `\App\Console\Commands\GenerateSampleTransactions`
* Parent class: [`Command`](../../../Illuminate/Console/Command.md)


## Properties



### signature

The name and signature of the console command.

```php
protected string $signature = &#039;app:generate-sample-transactions {--user=} {--count=30}&#039;```



* Default value: `&#039;app:generate-sample-transactions {--user=} {--count=30}&#039;`




***


### description

The console command description.

```php
protected string $description = &#039;Generate sample transactions for testing purposes&#039;```



* Default value: `&#039;Generate sample transactions for testing purposes&#039;`




***



## Methods



### handle

Execute the console command.

```php
public handle(): int
```









**Return Value:**
* **Type:** int* **Description:** None.






***


### generateDescription

Generate a realistic description based on category

```php
protected generateDescription(string $category): string
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$category` | **string** | `N/A` | None. |


**Return Value:**
* **Type:** string* **Description:** None.






***



***
> Automatically generated on 2025-05-15
