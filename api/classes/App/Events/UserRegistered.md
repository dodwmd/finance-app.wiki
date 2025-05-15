***

# UserRegistered





* Full name: `\App\Events\UserRegistered`


## Properties



### user

The user instance.

```php
public \App\Models\User $user```







***



## Methods



### __construct

Create a new event instance.

```php
public __construct(\App\Models\User $user): mixed
```








**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `$user` | **\App\Models\User** | `N/A` | None. |


**Return Value:**
* **Type:** mixed* **Description:** None.






***


### broadcastOn

Get the channels the event should broadcast on.

```php
public broadcastOn(): array&lt;int,\Illuminate\Broadcasting\Channel&gt;
```









**Return Value:**
* **Type:** array<int,\Illuminate\Broadcasting\Channel>* **Description:** None.






***



***
> Automatically generated on 2025-05-15
