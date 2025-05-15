***

# BankStatementImportController





* Full name: `\App\Http\Controllers\BankStatementImportController`
* Parent class: [`\App\Http\Controllers\Controller`](./Controller.md)




## Methods



### showMapping

Show the mapping UI for a pending BankStatementImport.

```php
public showMapping(mixed $bankAccountId, mixed $importId): mixed
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$bankAccountId` | **mixed** | `N/A` | None. |
| `$importId` | **mixed** | `N/A` | None. |


**Return Value:**
* **Type:** mixed* **Description:** None.






***


### updateMapping

Update the mapping for a BankStatementImport and re-process staged transactions.

```php
public updateMapping(mixed $bankAccountId, mixed $importId, \Illuminate\Http\Request $request): mixed
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$bankAccountId` | **mixed** | `N/A` | None. |
| `$importId` | **mixed** | `N/A` | None. |
| `$request` | **\Illuminate\Http\Request** | `N/A` | None. |


**Return Value:**
* **Type:** mixed* **Description:** None.






***



***
> Automatically generated on 2025-05-15
