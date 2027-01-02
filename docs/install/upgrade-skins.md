# Upgrading Your Skin to V8

IXP Manager V8 has a new frontend:

| | V7 and earlier | V8 |
|:--|:--|:--|
| Templates | [Foil](http://www.foilphp.it/), `.foil.php` | [Blade](https://laravel.com/docs/13.x/blade), `.blade.php` |
| CSS | Bootstrap 4, with some Tailwind CSS | Bootstrap 5.3 |
| JavaScript | jQuery | No jQuery |
| Layout | Needed a wide screen | Fits any screen, from a phone up |

**If you do not have a [skin](../features/skinning.md)** (`VIEW_SKIN` is not set in your `.env`), there is nothing for you to do here.

If you do, convert every template in it. The paths and names of the templates have not changed, other than `.foil.php` becoming `.blade.php`, and neither have the variables that they are given.

???+ warning "Start with your generated configuration"
    A skin can change the configuration of your route servers, monitoring and more, and not only web pages. Do those templates first, and compare what they generate before and after the upgrade (see [below](#generated-configuration)).

## Before You Start

List what you have:

```sh
cd $IXPROOT
find resources/skins/example -name '*.foil.php'
```

For each one, decide which of these to do:

1. **Delete it**, if the default now does what you need. Many skins have a copy of a default template from years ago, with one small change.
2. **Start again from the new default.** This is best for web pages: copy the V8 template from `resources/views` to the same path in your skin, and make your changes to it again.
3. **Convert it.** This is best for templates that are mostly your own.

To see what you had changed in a template, compare it with the default of the version that you copied it from. If you do not know which that was, use v7.6.0, the last version with Foil templates:

```sh
diff -u <(git show v7.6.0:resources/views/PATH.foil.php) resources/skins/example/PATH.foil.php
```

Do this on a test system and not in production. Delete the `.foil.php` file once its `.blade.php` replacement works. If a directory has both, the Blade one is used.

## From Foil to Blade

| Foil | Blade |
|:--|:--|
| `<?php $this->layout( 'layouts/ixpv4' ) ?>` | `@extends( 'layouts/ixpv4' )`, as the first line |
| `<?php $this->section( 'content' ) ?>` ... `<?php $this->append() ?>`, `stop()` or `replace()` | `@section( 'content' )` ... `@endsection` |
| `$t->customer`, `$this->customer` | `$customer` |
| `<?= $t->ee( $x ) ?>` | `{{ $x }}` |
| `<?= $x ?>` | `{{ $x }}` for text, or `{!! $x !!}` for HTML: see below |
| `<?php if( $x ): ?>` ... `<?php endif; ?>` | `@if( $x )` ... `@endif`, and likewise for `else`, `elseif`, `foreach`, `for` and `while` |
| `<?php ... ?>` | `@php` ... `@endphp` |
| `<?= $t->insert( 'x', [ 'a' => 1 ] ) ?>` | `@include( 'x', [ 'a' => 1 ] )` |
| `<?= $t->insertif( 'x' ) ?>` | `@includeIf( 'x' )` |
| `<?= $t->alerts() ?>` | `{!! AlertContainer::html() !!}` |
| `$t->asNumber()`, `$t->scaleBits()`, `$t->softwrap()` and other helpers | `ViewHelper::asNumber()` and so on |

**Escaping has changed.** Foil's `<?= $x ?>` puts out `$x` as it is. Blade's `{{ $x }}` escapes it, so that a name with `<` or `&` in it is safe and is displayed correctly. In web pages, use `{{ }}` for everything other than what is HTML by design, such as form fields, `AlertContainer::html()` and `ViewHelper::asNumber()`. Those need `{!! !!}`.

### Generated Configuration

This is for templates that do not make a web page: BIRD, MRTG, Nagios, DNS, RIR objects, TACACS and emails in plain text.

* **Always use `{!! $x !!}` and never `{{ $x }}`.** The latter would change `<`, `>`, `&` and quotes to HTML entities, which would break a BIRD filter.
* **Line endings differ.** PHP removes the line ending straight after `?>`. Blade keeps it after `{!! !!}`. If a line of your Foil template ended with `<?= $x ?>`, there was no line ending there in the output, and now there is.
* **Blade removes blank lines and spaces at the very start of a template.** This includes a template that is included by another.
* Write `@@` where the output needs an `@` that is followed by the name of a Blade directive, such as `@@if`.

Before the upgrade, save what you generate, using the scripts or API calls that you use already. For example, for a router:

```sh
curl -s -H "X-IXP-Manager-API-Key: $KEY" https://ixp.example.com/api/v4/router/gen-config/rs1-ipv4 > before.conf
```

Do the same on your upgraded test system, with a copy of the same database, and compare them with `diff`. Expect differences in the comments with the date and version, and check that there are no others.

## From Bootstrap 4 to 5

Bootstrap has [a full guide](https://getbootstrap.com/docs/5.3/migration/). These are the changes that are the most likely to affect a skin:

| Bootstrap 4 | Bootstrap 5 |
|:--|:--|
| `data-toggle`, `data-target`, `data-dismiss`, `data-placement`, `data-content` | `data-bs-toggle`, `data-bs-target`, `data-bs-dismiss`, `data-bs-placement`, `data-bs-content` |
| `ml-2`, `mr-2`, `pl-2`, `pr-2`, `mr-auto` | `ms-2`, `me-2`, `ps-2`, `pe-2`, `me-auto` (start and end, for left and right) |
| `text-left`, `text-right`, `float-left`, `float-right` | `text-start`, `text-end`, `float-start`, `float-end` |
| `dropdown-menu-right` | `dropdown-menu-end` |
| `badge badge-success` | `badge text-bg-success` |
| `thead-dark`, `thead-light` | `table-dark`, `table-light` |
| `form-group` | `mb-3` |
| `form-inline` | A row that wraps: `d-flex flex-wrap gap-2` |
| `form-control` on a `<select>` | `form-select` |
| `input-group-append`, `input-group-prepend` | Not needed: put the button or `input-group-text` directly in the `input-group` |
| `<button class="close">&times;</button>` | `<button class="btn-close" aria-label="Close"></button>`, with nothing in it |
| `sr-only`, `font-weight-bold`, `text-monospace` | `visually-hidden`, `fw-bold`, `font-monospace` |
| `col-sm-offset-2` | `offset-sm-2` |
| Any class with `tw:` in it, e.g. `tw:mt-4` | Tailwind is gone: use Bootstrap's own, e.g. `mt-3` |
| `btn-xs`, `pull-right`, `label label-success`, `img-responsive` (older still) | `btn-sm`, `float-end`, `badge text-bg-success`, `img-fluid` |

A menu, dialog or tab that does nothing when clicked almost always still has a `data-` attribute without the `bs-`.

This lists the lines of your skin that need a look:

```sh
grep -rnE 'data-(toggle|target|dismiss|placement|content)=|\b[mp][lr]-([0-5]|auto)\b|(float|text)-(left|right)\b|\b(badge|label)-(success|danger|warning|info|secondary|primary)\b|form-(group|inline)|input-group-(append|prepend)|thead-|class="close"|sr-only|dropdown-menu-right|tw:' resources/skins/example
```

It is only a guide. For example, `data-target` is still right where your own JavaScript reads it.

### Icons

Font Awesome's names from version 4 no longer work. Most icons still have the same name, but logos need `fa-brands`, and some were renamed:

| Old | New |
|:--|:--|
| `fa fa-github`, `fa fa-linkedin`, `fa fa-youtube` | `fa-brands fa-github`, `fa-brands fa-linkedin`, `fa-brands fa-youtube` |
| `fa fa-external-link` | `fa fa-up-right-from-square` |
| `fa fa-pencil-square-o` and others that end in `-o` | `fa-regular fa-pen-to-square`: search on [Font Awesome's site](https://fontawesome.com/search?ic=free) |

### Removed Libraries and Files

jQuery, Bootbox, Select2, jQuery UI, jQuery Knob, Moment, axios, Alpine and clipboard.js are no longer included. The old files in `public/css`, `public/js`, `public/fonts` and `public/img` are gone too: use `@extends( 'layouts/ixpv4' )` to have our styles, rather than a link to a file.

### Use IXP Manager's Own Classes

| Class | For |
|:--|:--|
| `btn btn-white` | The plain button, as used for most actions |
| `ixp-filters`, with an `ixp-filter` for each field | The row of options above graphs and lists, in place of a `navbar` |
| `well` | A box around some text |
| `alert alert-info`, `-success`, `-warning`, `-danger` | A notice, in place of Tailwind's colours |

### Make it Fit Every Screen

* Put wide tables in `<div class="table-responsive">`, so that the table scrolls and not the page.
* Set the width of columns for large screens only, such as `col-lg-6`. On smaller ones they are then the full width.
* Avoid fixed widths (`style="width: 900px"`).
* A row of buttons should be able to wrap: use `d-flex flex-wrap gap-2`.

## JavaScript Without jQuery

**A script in your skin that uses `$` or `jQuery` no longer works.** Often you do not need it any more, as attributes do the work: see [Frontend](../dev/frontend.md#without-a-script).

| Before | Now |
|:--|:--|
| `$( '#list' ).DataTable( ... )` | `<table data-ixp-list>` |
| `$( '#x' ).select2()` | `<select class="chzn-select">` |
| A class such as `btn-2f-list-delete`, or a `bootbox.dialog()`, to ask before something is deleted | `data-ixp-confirm="..."` on the link |
| `bootbox.alert( text )` | `ixp.tell( title, text )` |
| `bootbox.confirm( text, callback )` | `if( await ixp.ask( title, text ) ) { ... }` |
| `$.ajax( url, { type: 'POST', data } )` | `await ixp.request( url, { method: 'POST', data } )` |
| `$( '#dialog' ).modal( 'show' )` | `ixp.showModal( document.querySelector( '#dialog' ) )` |
| `$( '.x' ).click( function() { ... } )` | `ixp.on( 'click', '.x', ( event, element ) => { ... } )` |
| `$( '#x' ).html( ... ).trigger( 'change.select2' )` | `ixp.setOptions( select, [ { value: 1, text: 'One' } ] )` |
| `onclick="ixpAsnumber( ... )"` | `ViewHelper::asNumber( $asn )` in the template |

For everything else, such as `.val()`, `.addClass()` and `.each()`, see [Coming from jQuery](../dev/coming-from-jquery.md).

A script that uses `ixp` needs `type="module"`, so that it runs after ours. **Every script in a template also needs the `nonce`**, as the [content security policy](security.md#content-security-policy) blocks it otherwise, and attributes such as `onclick="..."` no longer work:

```html
<script type="module" nonce="{{ Vite::cspNonce() }}">
    ixp.on( 'click', '#hello', () => ixp.tell( 'Hello', 'It works' ) );
</script>
```

If you have a long script that needs jQuery, you can load jQuery yourself in your skin, before the script. DataTables, Select2 and Bootbox would also have to come with it.

To find them:

```sh
grep -rnE '\$\(|\$\.|jQuery|bootbox|select2' resources/skins/example
```

Templates in `js/` directories, such as `customer/js/edit`, are mostly gone. If your skin has one, it is no longer used.

## Changes to Particular Templates

**The layout and menus.** If you have your own `layouts/ixpv4`, `layouts/menu`, or any of `layouts/menus/*`, start again from the new defaults. Their structure is different: the side menu opens from the edge on small screens. To add links, skin `layouts/header-documentation` or `layouts/staff-links` instead, which are small and rarely change.

**Diagnostics:** `diagnostics/results` is gone. Both diagnostics pages use `diagnostics/newresults`.

**The footer** (`layouts/footer-content`) is now a `<footer class="ixp-footer mt-auto p-3 bg-dark text-light text-center">`, with no `navbar` in it.

**Dark mode:** pages can now be [dark](../features/dark-mode.md#in-your-own-skin), so replace fixed colours in your skin, such as `style="color: black"`.

## Check Your Work

1. Clear the compiled templates: `php artisan view:clear`.
2. Open each page that you have skinned, as an administrator, a member and without logging in, with your browser's developer tools open, and look for errors in its console.
3. Make the window narrow, and check that the page does not scroll sideways.
4. Compare your generated configuration, as above.
