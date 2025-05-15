***

# BankAccountController





* Full name: `\App\Http\Controllers\BankAccountController`
* Parent class: [`\App\Http\Controllers\Controller`](./Controller.md)




## Methods



### index

Display a listing of the resource.

```php
public index(): \Illuminate\View\View
```









**Return Value:**
* **Type:** \Illuminate\View\View* **Description:** None.






***


### showMappingForm

Display the CSV column mapping form for a specific import.

```php
public showMappingForm(\App\Models\BankAccount $bankAccount, \App\Models\BankStatementImport $import): \Illuminate\View\View
```

Shows a form allowing users to manually map CSV columns to transaction fields
when automatic detection was insufficient. The form displays original CSV headers
and allows users to select the appropriate columns for transaction date, description,
and amount fields (either single amount or separate debit/credit columns).






**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$bankAccount` | **\App\Models\BankAccount** | `N/A` | The bank account the import belongs to |
| `$import` | **\App\Models\BankStatementImport** | `N/A` | The import record needing column mapping |


**Return Value:**
* **Type:** \Illuminate\View\View* **Description:** The column mapping form view


**Throws:**
* [`AuthorizationException`](../../../Illuminate/Auth/Access/AuthorizationException.md) - <p>If user is not authorized</p>






***


### updateMapping

Update the CSV column mapping for a specific import and re-process staged transactions.

```php
public updateMapping(\App\Http\Requests\UpdateBankStatementMappingRequest $request, \App\Models\BankAccount $bankAccount, \App\Models\BankStatementImport $import): \Illuminate\Http\RedirectResponse
```

Processes the user-defined column mapping, updates the BankStatementImport record,
deletes any previously staged transactions for this import, and re-processes the
original CSV file with the new mapping. Creates new staged transactions based on
the updated mapping and handles duplicate detection.






**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\App\Http\Requests\UpdateBankStatementMappingRequest** | `N/A` | Validated request with mapping data |
| `$bankAccount` | **\App\Models\BankAccount** | `N/A` | The bank account the import belongs to |
| `$import` | **\App\Models\BankStatementImport** | `N/A` | The import record to update |


**Return Value:**
* **Type:** \Illuminate\Http\RedirectResponse* **Description:** Redirect to review page or back to mapping form with errors


**Throws:**
* [`AuthorizationException`](../../../Illuminate/Auth/Access/AuthorizationException.md) - <p>If user is not authorized</p>






***


### create

Show the form for creating a new resource.

```php
public create(): \Illuminate\View\View
```









**Return Value:**
* **Type:** \Illuminate\View\View* **Description:** None.






***


### store

Store a newly created resource in storage.

```php
public store(\App\Http\Requests\StoreBankAccountRequest $request): \Illuminate\Http\RedirectResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\App\Http\Requests\StoreBankAccountRequest** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\RedirectResponse* **Description:** None.






***


### show

Display the specified resource.

```php
public show(\App\Models\BankAccount $bankAccount): \Illuminate\Contracts\View\View
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$bankAccount` | **\App\Models\BankAccount** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Contracts\View\View* **Description:** None.






***


### edit

Show the form for editing the specified resource.

```php
public edit(\App\Models\BankAccount $bankAccount): \Illuminate\View\View
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$bankAccount` | **\App\Models\BankAccount** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\View\View* **Description:** None.






***


### update

Update the specified resource in storage.

```php
public update(\App\Http\Requests\UpdateBankAccountRequest $request, \App\Models\BankAccount $bankAccount): \Illuminate\Http\RedirectResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\App\Http\Requests\UpdateBankAccountRequest** | `N/A` | None. |
| `$bankAccount` | **\App\Models\BankAccount** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\RedirectResponse* **Description:** None.






***


### destroy

Remove the specified resource from storage.

```php
public destroy(\App\Models\BankAccount $bankAccount): \Illuminate\Http\RedirectResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$bankAccount` | **\App\Models\BankAccount** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\RedirectResponse* **Description:** None.






***


### createWithdrawal

Show the form for creating a new withdrawal for a bank account.

```php
public createWithdrawal(\App\Models\BankAccount $bankAccount): \Illuminate\Http\Response
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$bankAccount` | **\App\Models\BankAccount** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\Response* **Description:** None.






***


### showImportForm

Show the form for importing a CSV bank statement.

```php
public showImportForm(\App\Models\BankAccount $bankAccount): \Illuminate\View\View
```

Displays a form where users can upload CSV bank statements for import.






**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$bankAccount` | **\App\Models\BankAccount** | `N/A` | The bank account to import transactions for |


**Return Value:**
* **Type:** \Illuminate\View\View* **Description:** The CSV import form view






***


### storeImport

Process the imported CSV file, detect columns, and create a BankStatementImport.

```php
public storeImport(\Illuminate\Http\Request $request, \App\Models\BankAccount $bankAccount): \Illuminate\Http\RedirectResponse
```

This method handles the CSV file upload, attempts to auto-detect column mappings,
creates a BankStatementImport record, and either:
1. Redirects to the column mapping form if essential columns cannot be detected, or
2. Processes the transactions and redirects to the review page if mappings are successful

The process includes:
- CSV parsing and header detection
- Intelligent column mapping based on common header names
- Transaction date, description, and amount field detection
- Support for both single amount columns and separate debit/credit columns
- Duplicate transaction detection






**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\Illuminate\Http\Request** | `N/A` | The HTTP request containing the uploaded file |
| `$bankAccount` | **\App\Models\BankAccount** | `N/A` | The bank account to import transactions for |


**Return Value:**
* **Type:** \Illuminate\Http\RedirectResponse* **Description:** Redirect to either mapping form or review page






***


### reviewStagedTransactions

Method to display staged transactions for review

```php
public reviewStagedTransactions(\App\Models\BankAccount $bankAccount): \Illuminate\View\View
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$bankAccount` | **\App\Models\BankAccount** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\View\View* **Description:** None.






***



***
> Automatically generated on 2025-05-15
