Usually it is best to avoid HTML inside translations.
One option is

NOT SO GOOD
```php
<?= __('The <strong>all-in-one</strong> platform') ?>
```

BETTER - if the order usually stays the same or can be controlled using {0} placeholder
```php
<?= __('The {0} platform', '<strong>' . __('all-in-one') . '</strong>') ?>
```

ALTERNATIVE using an abstraction like bbcode:
```php
<?= __('The [b]all-in-one[/b] platform') ?>
```

