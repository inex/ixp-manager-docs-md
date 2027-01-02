# Foil

Until V8, the pages of IXP Manager were [Foil](http://www.foilphp.it/) templates (`.foil.php`). They are now [Blade](https://laravel.com/docs/13.x/blade) templates (`.blade.php`): see [Frontend](frontend.md).

Foil is still included, for templates in the [skins](../features/skinning.md) of IXPs. **Do not write new ones.** To convert those that you have, see [Upgrading Your Skin to V8](../install/upgrade-skins.md).

## Undefined Variables

If you still have Foil templates, note that Foil throws an exception if a variable is undefined. Test a variable like this:

```php
<?= isset( $t->aaa ) ? 'b' : 'c' ?>
```

This **does not** work:

```php
<?= $t->aaa ?? 'c' ?>
```
