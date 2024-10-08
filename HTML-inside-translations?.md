Usually it is best to avoid HTML inside translations.
One option is

NOT SO GOOD
```php
<?= __('The <strong>all-in-one</strong> platform') ?>
```

BETTER
```php
<?= __('The {0} platform', '<strong>' . __('all-in-one') . '</strong>') ?>
```