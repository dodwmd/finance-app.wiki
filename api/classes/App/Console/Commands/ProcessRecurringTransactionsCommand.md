***

# ProcessRecurringTransactionsCommand





* Full name: `\App\Console\Commands\ProcessRecurringTransactionsCommand`
* Parent class: [`Command`](../../../Illuminate/Console/Command.md)


## Properties



### signature

The name and signature of the console command.

```php
protected string $signature = &#039;app:process-recurring-transactions {--date= : The date to process transactions for (format: Y-m-d)}&#039;```



* Default value: `&#039;app:process-recurring-transactions {--date= : The date to process transactions for (format: Y-m-d)}&#039;`




***


### description

The console command description.

```php
protected string $description = &#039;Process recurring transactions that are due&#039;```



* Default value: `&#039;Process recurring transactions that are due&#039;`




***


### recurringTransactionService

The recurring transaction service.

```php
protected $recurringTransactionService```







***


### transactionService

The transaction service.

```php
protected $transactionService```







***



## Methods



### __construct

Create a new command instance.

```php
public __construct(\App\Services\RecurringTransactionService $recurringTransactionService, \App\Services\TransactionService $transactionService): mixed
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$recurringTransactionService` | **\App\Services\RecurringTransactionService** | `N/A` | None. |
| `$transactionService` | **\App\Services\TransactionService** | `N/A` | None. |


**Return Value:**
* **Type:** mixed* **Description:** None.






***


### handle

Execute the console command.

```php
public handle(): int
```









**Return Value:**
* **Type:** int* **Description:** None.






***


### createTransactionFromRecurring

Create a transaction from a recurring transaction.

```php
protected createTransactionFromRecurring(\App\Models\RecurringTransaction $recurringTransaction): \App\Models\Transaction
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$recurringTransaction` | **\App\Models\RecurringTransaction** | `N/A` | None. |


**Return Value:**
* **Type:** \App\Models\Transaction* **Description:** None.






***



***
> Automatically generated on 2025-05-15
