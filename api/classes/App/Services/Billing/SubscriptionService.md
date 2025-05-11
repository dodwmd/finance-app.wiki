***

# SubscriptionService





* Full name: `\App\Services\Billing\SubscriptionService`




## Methods



### createSubscription

Create a new subscription

```php
public createSubscription(array $data): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$data` | **array** | `N/A` | None. |


**Return Value:**
* **Type:** array* **Description:** None.






***


### cancelSubscription



```php
public cancelSubscription(string $subscriptionId): bool
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$subscriptionId` | **string** | `N/A` | None. |


**Return Value:**
* **Type:** bool* **Description:** None.






***


### upgradeSubscription

Upgrade a subscription

```php
public upgradeSubscription(string $subscriptionId, string $newPlan): array
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$subscriptionId` | **string** | `N/A` | None. |
| `$newPlan` | **string** | `N/A` | None. |


**Return Value:**
* **Type:** array* **Description:** None.






***



***
> Automatically generated on 2025-05-11
