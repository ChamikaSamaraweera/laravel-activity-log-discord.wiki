### Custom Event Colors and Icons

Modify `config/activity-log-discord.php` to customize event appearance:

```php
'events' => [
    'user.login' => [
        'enabled' => true,
        'color' => 0x00ff00, // Green
        'icon' => '🔐',
    ],
    'order.failed' => [
        'enabled' => true,
        'color' => 0xff0000, // Red
        'icon' => '❌',
    ],
],
```

### Queue Configuration

For high-traffic applications, enable queue processing:

```php
// config/activity-log-discord.php
'queue_notifications' => true,
'queue_connection' => 'redis', // or your preferred connection
'queue_name' => 'discord-notifications',
```

Don't forget to run your queue workers:

```bash
php artisan queue:work
```
