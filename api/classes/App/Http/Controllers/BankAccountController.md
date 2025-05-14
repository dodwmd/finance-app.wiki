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








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$bankAccount` | **\App\Models\BankAccount** | `N/A` | None. |
| `$import` | **\App\Models\BankStatementImport** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\View\View* **Description:** None.






***


### updateMapping

Update the CSV column mapping for a specific import and re-process staged transactions.

```php
public updateMapping(\App\Http\Requests\UpdateBankStatementMappingRequest $request, \App\Models\BankAccount $bankAccount, \App\Models\BankStatementImport $import): \Illuminate\Http\RedirectResponse
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$request` | **\App\Http\Requests\UpdateBankStatementMappingRequest** | `N/A` | None. |
| `$bankAccount` | **\App\Models\BankAccount** | `N/A` | None. |
| `$import` | **\App\Models\BankStatementImport** | `N/A` | None. |


**Return Value:**
* **Type:** \Illuminate\Http\RedirectResponse* **Description:** None.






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



***
> Automatically generated on 2025-05-14
