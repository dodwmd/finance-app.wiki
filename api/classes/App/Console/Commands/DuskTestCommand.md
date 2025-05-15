***

# DuskTestCommand





* Full name: `\App\Console\Commands\DuskTestCommand`
* Parent class: [`Command`](../../../Illuminate/Console/Command.md)


## Properties



### signature

The name and signature of the console command.

```php
protected string $signature = &#039;app:test-dusk
                            {--filter= : Filter which tests to run (e.g. LoginTest)}
                            {--fresh : Run migrations:fresh before running tests}
                            {--seed : Seed the database after migrations}
                            {--setup : Just set up the testing environment without running tests}&#039;```



* Default value: `&#039;app:test-dusk
                            {--filter= : Filter which tests to run (e.g. LoginTest)}
                            {--fresh : Run migrations:fresh before running tests}
                            {--seed : Seed the database after migrations}
                            {--setup : Just set up the testing environment without running tests}&#039;`




***


### description

The console command description.

```php
protected string $description = &#039;Run Laravel Dusk browser tests with proper environment setup&#039;```



* Default value: `&#039;Run Laravel Dusk browser tests with proper environment setup&#039;`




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



***
> Automatically generated on 2025-05-15
