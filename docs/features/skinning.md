# Templates & Skinning

**IXP Manager** supports template/view skinning allowing users to substitute any of their own templates in place of the default ones shipped with IXP Manager.

## Skinning 

First, set the following parameter in `.env`:

```    
VIEW_SKIN="example"
```

Skins should then be placed in the `resources/skins/example` directory (`example` should be substituted for whatever you want to call your own skin). The default templates can be found in `resources/views` directory. INEX bundles its own skinned templates in `resources/skins/inex` as an example.

Once a skin is enabled from `.env`, then any templates found in the skin directory *(using the same directory structure as found under `resources/views`)* will take precedence over the default template file. This means you do not need to recreate / copy all the default files - just replace the ones you want.

Templates are Laravel's own [Blade templates](https://laravel.com/docs/13.x/blade), with the extension `.blade.php`. Until V8, they were [Foil](http://www.foilphp.it/) templates (`.foil.php`).

???+ warning "Skins from before V8 need to be changed"
    V8 also has a new version of Bootstrap and no jQuery, so web pages in an older skin will not look or work as they should. See [Upgrading Your Skin to V8](../install/upgrade-skins.md).

Foil templates in a skin are still read, but write new ones in Blade, as support for Foil will be removed in a later release.

When writing a Blade template that generates configuration rather than a web page:

* Use `{!! $value !!}` rather than `{{ $value }}`. The latter is for HTML, and would change characters such as `<`, `>`, `&` and quotes.
* Blank lines and spaces at the very start of a template are removed.

### Example

The [graphing](../grapher/introduction.md) MRTG configuration generator allows for custom configuration content at the top and bottom of the file. In order to have your custom configuration enabled, you need to skin two files.

Here's an example:

```
# position ourselves in the IXP Manager root directory
cd ${IXPROOT}

# make the skin directory
mkdir resources/skins/example

# create the full path required for the MRTG configuration files:
mkdir -p resources/skins/example/services/grapher/mrtg

# copy over the customisation files:
cp resources/views/services/grapher/mrtg/custom-header.blade.php resources/skins/example/services/grapher/mrtg
cp resources/views/services/grapher/mrtg/custom-footer.blade.php resources/skins/example/services/grapher/mrtg

# edit the above files as required
vi resources/skins/example/services/grapher/mrtg/custom-header.blade.php
vi resources/skins/example/services/grapher/mrtg/custom-footer.blade.php
```

Then, finally, edit `.env` and set the skin to use:

```
VIEW_SKIN="example"
```

You can of course skin any file including the non-custom MRTG files as suits your needs.


### Custom Variables / Configuration Options

When you are skinning your own templates, you may find you need to create custom configuration options for values you do not want to store directly in your own templates. For this, we have a configuration file which is excluded from Git. Initiate it via::

```    
cp config/custom.php.dist config/custom.php
```

This is [Laravel's standard configuration file format](https://laravel.com/docs/13.x/configuration) (which is an associative PHP array). You can also use Laravel's dotenv variables here too.

As an example, if you were to create a configuration option:

```php
<?php
'example' => [
    'key' => 'my own config value',
],
```

then in code this would be accessible as:

```php   
<?php
config( "custom.example.key", "default value if not set|null" )
```

where the second parameter is a default option if the requested configuration setting has not been defined (which defaults to `null`). In templates, this can be accessed the same way or rendered in the template with::

```php    
{{ config( "custom.example.key", "default" ) }}
```

## Finding Templates

**Typically**, following the URL path in the views directory will yield the template file you need:

* the default template: `resources/views/$controller/$action.blade.php`
* the one in your skin: `resources/skins/$skin/$controller/$action.blade.php`

where:

* `$controller`: typically the first part of the URL (after the main IXP Manager site, and `admin/` if it has that) for the page you are looking at. Examples include: `patch-panel`, `router` but they may also be deeper API paths such as `api/v4/router`.
* `$action`: the last part of the URL such as `edit`.
* `$skin`: the name of your skin as defined above.

Many lists and forms, such as those for racks and vendors, share the templates in `resources/views/frontend`.
