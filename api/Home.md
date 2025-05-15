
***

# Vibe Finance Documentation



This is an automatically generated documentation for **Vibe Finance Documentation**.


## Namespaces


### \App\Console\Commands

#### Classes

| Class | Description |
|-------|-------------|
| [`DuskTestCommand`](./classes/App/Console/Commands/DuskTestCommand.md) | |
| [`GenerateSampleTransactions`](./classes/App/Console/Commands/GenerateSampleTransactions.md) | |
| [`MigrateTransactionCategories`](./classes/App/Console/Commands/MigrateTransactionCategories.md) | |
| [`ProcessRecurringTransactionsCommand`](./classes/App/Console/Commands/ProcessRecurringTransactionsCommand.md) | |
| [`TestDusk`](./classes/App/Console/Commands/TestDusk.md) | |




### \App\Contracts\Repositories




#### Interfaces

| Interface | Description |
|-----------|-------------|
| [`BudgetRepositoryInterface`](./classes/App/Contracts/Repositories/BudgetRepositoryInterface.md) | Interface for Budget repository operations.|
| [`FinancialGoalRepositoryInterface`](./classes/App/Contracts/Repositories/FinancialGoalRepositoryInterface.md) | Interface for FinancialGoal repository operations.|
| [`RecurringTransactionRepositoryInterface`](./classes/App/Contracts/Repositories/RecurringTransactionRepositoryInterface.md) | |
| [`RepositoryInterface`](./classes/App/Contracts/Repositories/RepositoryInterface.md) | |
| [`TransactionRepositoryInterface`](./classes/App/Contracts/Repositories/TransactionRepositoryInterface.md) | |



### \App\Events

#### Classes

| Class | Description |
|-------|-------------|
| [`UserRegistered`](./classes/App/Events/UserRegistered.md) | |




### \App\Http\Controllers

#### Classes

| Class | Description |
|-------|-------------|
| [`AnalyticsController`](./classes/App/Http/Controllers/AnalyticsController.md) | |
| [`BankAccountController`](./classes/App/Http/Controllers/BankAccountController.md) | |
| [`BankStatementImportController`](./classes/App/Http/Controllers/BankStatementImportController.md) | |
| [`BudgetController`](./classes/App/Http/Controllers/BudgetController.md) | |
| [`CategoryController`](./classes/App/Http/Controllers/CategoryController.md) | |
| [`ChartOfAccountController`](./classes/App/Http/Controllers/ChartOfAccountController.md) | |
| [`Controller`](./classes/App/Http/Controllers/Controller.md) | |
| [`DashboardController`](./classes/App/Http/Controllers/DashboardController.md) | |
| [`FinancialGoalController`](./classes/App/Http/Controllers/FinancialGoalController.md) | |
| [`HomeController`](./classes/App/Http/Controllers/HomeController.md) | |
| [`ProfileController`](./classes/App/Http/Controllers/ProfileController.md) | |
| [`RecurringTransactionController`](./classes/App/Http/Controllers/RecurringTransactionController.md) | |
| [`RegisterUserController`](./classes/App/Http/Controllers/RegisterUserController.md) | |
| [`StagedTransactionController`](./classes/App/Http/Controllers/StagedTransactionController.md) | |
| [`TransactionController`](./classes/App/Http/Controllers/TransactionController.md) | |




### \App\Http\Controllers\Api

#### Classes

| Class | Description |
|-------|-------------|
| [`ApiDocController`](./classes/App/Http/Controllers/Api/ApiDocController.md) | |
| [`ChartOfAccountController`](./classes/App/Http/Controllers/Api/ChartOfAccountController.md) | |




### \App\Http\Controllers\Api\V1

#### Classes

| Class | Description |
|-------|-------------|
| [`AuthController`](./classes/App/Http/Controllers/Api/V1/AuthController.md) | |
| [`BudgetController`](./classes/App/Http/Controllers/Api/V1/BudgetController.md) | |
| [`CategoryController`](./classes/App/Http/Controllers/Api/V1/CategoryController.md) | |
| [`ChartOfAccountController`](./classes/App/Http/Controllers/Api/V1/ChartOfAccountController.md) | |
| [`FinancialGoalController`](./classes/App/Http/Controllers/Api/V1/FinancialGoalController.md) | |
| [`RecurringTransactionController`](./classes/App/Http/Controllers/Api/V1/RecurringTransactionController.md) | |
| [`TransactionController`](./classes/App/Http/Controllers/Api/V1/TransactionController.md) | |
| [`UserController`](./classes/App/Http/Controllers/Api/V1/UserController.md) | |




### \App\Http\Controllers\Auth

#### Classes

| Class | Description |
|-------|-------------|
| [`AuthenticatedSessionController`](./classes/App/Http/Controllers/Auth/AuthenticatedSessionController.md) | |
| [`ConfirmablePasswordController`](./classes/App/Http/Controllers/Auth/ConfirmablePasswordController.md) | |
| [`EmailVerificationNotificationController`](./classes/App/Http/Controllers/Auth/EmailVerificationNotificationController.md) | |
| [`EmailVerificationPromptController`](./classes/App/Http/Controllers/Auth/EmailVerificationPromptController.md) | |
| [`NewPasswordController`](./classes/App/Http/Controllers/Auth/NewPasswordController.md) | |
| [`PasswordController`](./classes/App/Http/Controllers/Auth/PasswordController.md) | |
| [`PasswordResetLinkController`](./classes/App/Http/Controllers/Auth/PasswordResetLinkController.md) | |
| [`RegisteredUserController`](./classes/App/Http/Controllers/Auth/RegisteredUserController.md) | |
| [`SocialAuthController`](./classes/App/Http/Controllers/Auth/SocialAuthController.md) | |
| [`VerifyEmailController`](./classes/App/Http/Controllers/Auth/VerifyEmailController.md) | |




### \App\Http\Requests

#### Classes

| Class | Description |
|-------|-------------|
| [`ProfileUpdateRequest`](./classes/App/Http/Requests/ProfileUpdateRequest.md) | |
| [`StoreBankAccountRequest`](./classes/App/Http/Requests/StoreBankAccountRequest.md) | |
| [`StoreBankStatementImportRequest`](./classes/App/Http/Requests/StoreBankStatementImportRequest.md) | |
| [`StoreChartOfAccountRequest`](./classes/App/Http/Requests/StoreChartOfAccountRequest.md) | |
| [`StoreDepositRequest`](./classes/App/Http/Requests/StoreDepositRequest.md) | |
| [`StoreUserRequest`](./classes/App/Http/Requests/StoreUserRequest.md) | |
| [`StoreWithdrawalRequest`](./classes/App/Http/Requests/StoreWithdrawalRequest.md) | |
| [`UpdateBankAccountRequest`](./classes/App/Http/Requests/UpdateBankAccountRequest.md) | |
| [`UpdateBankStatementMappingRequest`](./classes/App/Http/Requests/UpdateBankStatementMappingRequest.md) | |
| [`UpdateChartOfAccountRequest`](./classes/App/Http/Requests/UpdateChartOfAccountRequest.md) | |




### \App\Http\Requests\Auth

#### Classes

| Class | Description |
|-------|-------------|
| [`LoginRequest`](./classes/App/Http/Requests/Auth/LoginRequest.md) | |




### \App\Http\Resources

#### Classes

| Class | Description |
|-------|-------------|
| [`ChartOfAccountResource`](./classes/App/Http/Resources/ChartOfAccountResource.md) | |




### \App\Http\Resources\Api\V1

#### Classes

| Class | Description |
|-------|-------------|
| [`BudgetResource`](./classes/App/Http/Resources/Api/V1/BudgetResource.md) | |
| [`CategoryResource`](./classes/App/Http/Resources/Api/V1/CategoryResource.md) | |
| [`FinancialGoalResource`](./classes/App/Http/Resources/Api/V1/FinancialGoalResource.md) | |
| [`RecurringTransactionResource`](./classes/App/Http/Resources/Api/V1/RecurringTransactionResource.md) | |
| [`TransactionResource`](./classes/App/Http/Resources/Api/V1/TransactionResource.md) | |
| [`UserResource`](./classes/App/Http/Resources/Api/V1/UserResource.md) | |




### \App\Listeners

#### Classes

| Class | Description |
|-------|-------------|
| [`SendWelcomeEmail`](./classes/App/Listeners/SendWelcomeEmail.md) | |




### \App\Models

#### Classes

| Class | Description |
|-------|-------------|
| [`BankAccount`](./classes/App/Models/BankAccount.md) | |
| [`BankStatementImport`](./classes/App/Models/BankStatementImport.md) | |
| [`Budget`](./classes/App/Models/Budget.md) | |
| [`Category`](./classes/App/Models/Category.md) | |
| [`ChartOfAccount`](./classes/App/Models/ChartOfAccount.md) | |
| [`FinancialGoal`](./classes/App/Models/FinancialGoal.md) | |
| [`RecurringTransaction`](./classes/App/Models/RecurringTransaction.md) | |
| [`StagedTransaction`](./classes/App/Models/StagedTransaction.md) | |
| [`Transaction`](./classes/App/Models/Transaction.md) | |
| [`User`](./classes/App/Models/User.md) | |




### \App\Policies

#### Classes

| Class | Description |
|-------|-------------|
| [`BankAccountPolicy`](./classes/App/Policies/BankAccountPolicy.md) | |
| [`BudgetPolicy`](./classes/App/Policies/BudgetPolicy.md) | |
| [`FinancialGoalPolicy`](./classes/App/Policies/FinancialGoalPolicy.md) | |
| [`RecurringTransactionPolicy`](./classes/App/Policies/RecurringTransactionPolicy.md) | |
| [`TransactionPolicy`](./classes/App/Policies/TransactionPolicy.md) | |




### \App\Repositories

#### Classes

| Class | Description |
|-------|-------------|
| [`BaseRepository`](./classes/App/Repositories/BaseRepository.md) | |
| [`BudgetRepository`](./classes/App/Repositories/BudgetRepository.md) | Repository implementation for Budget operations.|
| [`FinancialGoalRepository`](./classes/App/Repositories/FinancialGoalRepository.md) | Repository implementation for FinancialGoal operations.|
| [`RecurringTransactionRepository`](./classes/App/Repositories/RecurringTransactionRepository.md) | |
| [`TransactionRepository`](./classes/App/Repositories/TransactionRepository.md) | |




### \App\Services

#### Classes

| Class | Description |
|-------|-------------|
| [`AnalyticsService`](./classes/App/Services/AnalyticsService.md) | |
| [`BudgetService`](./classes/App/Services/BudgetService.md) | Service class for budget-related business logic.|
| [`CategoryService`](./classes/App/Services/CategoryService.md) | |
| [`FinancialGoalService`](./classes/App/Services/FinancialGoalService.md) | |
| [`RecurringTransactionService`](./classes/App/Services/RecurringTransactionService.md) | |
| [`TransactionService`](./classes/App/Services/TransactionService.md) | |




### \App\Services\Billing

#### Classes

| Class | Description |
|-------|-------------|
| [`SubscriptionService`](./classes/App/Services/Billing/SubscriptionService.md) | |




### \App\View\Components

#### Classes

| Class | Description |
|-------|-------------|
| [`AppLayout`](./classes/App/View/Components/AppLayout.md) | |
| [`GuestLayout`](./classes/App/View/Components/GuestLayout.md) | |




***
> Automatically generated on 2025-05-15
