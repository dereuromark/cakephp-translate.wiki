Some strings need special testing/treatment

Especially around
- escape characters `'` and `"`
- newline/whitespace
- placeholders

### Notes/Tests

```html
    <ul>
        <li><?php echo __("A \"quoted\" string"); ?></li>
        <li><?php echo __("A \"\"escape-quoted\"\" string"); ?></li>
        <li><?php echo __("A 'literally quoted' string"); ?></li>
        <li><?php echo __("A variable ''{0}'' be replaced.", __('will')); ?></li>
    </ul>

    <ul>
        <li><?php echo __('A "quoted" string'); ?></li>
        <li><?php echo __('A ""escape-quoted"" string'); ?></li>
        <li><?php echo __('A \'literally quoted\' string'); ?></li>
        <li><?php echo __('A variable \'\'{0}\'\' be replaced.', __('will')); ?></li>
    </ul>
```
are both working with the translation PO content of

```
msgid "A \"quoted\" string"
msgstr "Ein \"quoted\" String"

msgid "A ""escape-quoted"" string"
msgstr "Ein ""escape-quoted"" String"

msgid "A 'literally quoted' string"
msgstr "Ein 'wörtlich quoted' String"

msgid "A variable ''{0}'' be replaced."
msgstr "Eine Variable ''{0}'' ersetzt."

msgid "will"
msgstr "WIRD"
```
resulting in

- Ein "quoted" String
- Ein ""escape-quoted"" String
- Ein 'wörtlich quoted' String
- Eine Variable 'WIRD' ersetzt.

and

- Ein "quoted" String
- Ein ""escape-quoted"" String
- Ein 'wörtlich quoted' String
- Eine Variable 'WIRD' ersetzt.
