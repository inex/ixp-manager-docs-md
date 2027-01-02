# Templates & Skinning

> Remember that v4 is a transition version of **IXP Manager** from Zend Framework / Smarty to Laravel and so much of the frontend / templating still uses v3 templates and code. As such, how to skin a page will depend on whether the template is found in `resources/views` (v4) or `application/[modules/xxx/]views` (v3). Both are covered here.

**IXP Manager** supports template/view skinning allowing users to substitute any of their own templates in place of the default ones shipped with IXP Manager.

## Skinning 

First, set the following parameter in `.env`:

```    
VIEW_SKIN="example"
```

Skins should then be placed in the `resources/skins/example` directory (`example` should be substituted for whatever you want to call your own skin). The default templates can be found in `resources/views` directory. INEX bundles its own skinned templates in `resources/skins/inex` as an example.

Once a skin is enabled from `.env`, then any templates found in the skin directory *(using the same directory structure as found under `resouces/views`)* will take precedence over the default template file. This means you do not need to recreate / copy all the default files - just replace the ones you want.

In previous versions of **IXP Manager**, we used Smarty as the templating engine. This meant that if someone wanted to help improve **IXP Manager** then they would need to become familiar with PHP *and* Smarty. In v4 we dropped Smarty and, rather than using another compiled templating engine, we have decided to go with native PHP templates.

Until V8, we used [Foil](http://www.foilphp.it/), whose templates have the extension `.foil.php`. Since V8, all of our templates are Laravel's own [Blade templates](https://laravel.com/docs/13.x/blade), with the extension `.blade.php`.

???+ warning "Skins from before V8 need to be changed"
    V8 also has a new version of Bootstrap and no jQuery, so web pages in an older skin will not look or work as they should. See [Upgrading Your Skin to V8](../install/upgrade-skins.md).

A template in your skin takes precedence over the default one. Foil templates are still read, but write new ones in Blade, as support for Foil will be removed in a later release.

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

This is [Laravel's standard configuration file format](https://laravel.com/docs/12.x/configuration) (which is an associative PHP array). You can also use Laravel's dotenv variables here too.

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
<?= config( "custom.example.key", "default" ) ?>
```

## Finding Templates

Usually there is one of two places to find a template:

* New pages in >=v4: `resources/views/$controller/$action`
* Old pages from <v4: `application/views/$controller/$action`

If you're skinning, then there's an extra two places:

* New pages in >=v4: `resources/skins/$skin/$controller/$action`
* Old pages from <v4: `application/views/_skins/$skin/$controller/$action`

The indicated variables above mean:

* `$controller`: typically the first part of the URL (after the main IXP Manager site) for the page you are looking at. Examples include: `patch-panel`, `router` but they may also be deeper API paths such as `api/v4/router`.
* `$action`: the last part of the URL such as `edit`.
* `$skin`: the name of your skin as defined above.

**Typically**, following the URL path in the views directory will yield the template file you need.

To help identify if the page you are looking at is from the <v4 or >=v4 code base, we have added a HTML comment to the templates which appears just after the `<head>` tag as follows:

* For >=v4 (new codebase):

    ```html
    <!--  IXP MANAGER - template directory: resources/[views|skins] -->
    ```

* For <v4 (old codebase):

    ```html
    <!--  IXP MANAGER - template directory: application/views -->
    ```
