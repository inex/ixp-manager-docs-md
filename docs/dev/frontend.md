# Frontend

The pages of IXP Manager are [Blade](https://laravel.com/docs/13.x/blade) templates with [Bootstrap 5.3](https://getbootstrap.com/docs/5.3/). [Vite](https://vite.dev/) builds the CSS and JavaScript.

| What | Where |
|:--|:--|
| Templates | `resources/views` |
| Colours, sizes and spacing | `resources/scss/ixp/_variables.scss` |
| Our own styles | the other files in `resources/scss/ixp` |
| JavaScript for every page | `resources/js/ixp-pack.js`, and the files that it imports |
| JavaScript for one page | `resources/js/pages` |
| What is built | `public/build` |

## Building

While you work on styles or JavaScript, run `npm run dev`. It updates the page in your browser as you save. It writes `public/hot`, which tells IXP Manager to use it. If pages have no styles after you stop it, delete that file.

If you only change templates or PHP, there is nothing to build.

To build everything, such as before running the browser tests, use the version of Node in `.nvmrc`:

```sh
npm ci --ignore-scripts
npm run build
```

**You do not need to commit `public/build` during development.** It must be up to date on the release branches (`release-vX`), as the servers of IXPs do not have Node: see the [release procedure](release-procedure.md). There, the *CI Frontend Build* workflow builds it again, and fails if the result is not the same.

To add or update a library, use `npm install --ignore-scripts`, commit `package-lock.json`, and check `npm audit`.

## Writing Pages

* Use Bootstrap's own classes and components first. Change how they look in `_variables.scss`, and not in the templates.
* Every page must fit any screen from 500 pixels wide. Put wide tables in `table-responsive`, let rows of buttons wrap (`d-flex flex-wrap gap-2`), and avoid fixed widths.
* For icons, use the current names from [Font Awesome 7 Free](https://fontawesome.com/search?ic=free): `fa fa-trash`, or `fa-brands fa-github` for logos.

These are our own classes:

| Class | For |
|:--|:--|
| `btn btn-white` | The plain button, for most actions |
| `ixp-filters`, with an `ixp-filter` for each field | The options above graphs and lists |
| `well` | A box around some text |
| `result-set`, `result-line` | Lists of results, such as for diagnostics |
| `ixp-number` | Columns of numbers |
| `ixp-narrow` | A short form in the middle of the page, such as to log in |

## JavaScript

There is no jQuery. Scripts are plain JavaScript modules, with these libraries: [Bootstrap](https://getbootstrap.com/docs/5.3/getting-started/javascript/), [DataTables](https://datatables.net/) for lists and [Tom Select](https://tom-select.js.org/) for dropdowns. If you know jQuery, see [Coming from jQuery](coming-from-jquery.md) for how to do the same things now.

### Without a Script

These attributes do what most pages need:

| In the template | What it does |
|:--|:--|
| `<table data-ixp-list>` | A list that can be sorted and searched, in pages, which hides the columns that do not fit. DataTables' own `data-` attributes change it, e.g. `data-order='[[ 1, "desc" ]]'` |
| `<table data-ixp-list="plain">` | The same, but only hides columns |
| `<select class="chzn-select">` | A dropdown that can be searched. `chzn-select-deselect` can also be cleared, and in `chzn-select-tag` a new value can be typed |
| `<a href="..." data-ixp-confirm="Do you really want to delete this rack?" data-ixp-title="Delete Rack">` | Asks first, and then sends the link as a form with the method `DELETE`. See `resources/js/confirm.js` for other methods and texts |
| `<a href="..." data-ixp-submit>` | Sends the link as a form, with `POST` |
| `data-ixp-go="/statistics/{category}"` | On a dropdown or around several: goes to another page when something is chosen. `{category}` is what is chosen in the dropdown with that ID |
| `<select data-ixp-change-submits>` | Sends the form that it is in when something is chosen |
| `data-ixp-checked-shows="#extra"`, `data-ixp-checked-hides="#extra"` | On a checkbox: shows or hides a part of the form |
| `data-ixp-fill="#date" data-ixp-value="2026-01-31"` | On a button: fills in a field |
| `data-ixp-copy-to="#shortname"` | On a field: what is entered is also put in another one, if that is empty |
| `<input type="file" data-ixp-drop="200 MB">` | An area to drop a file on, with a Browse button. The value is the largest size, to show |

In forms that are made with Former, write these as methods: `->dataIxpCheckedShows( '#extra' )`.

Lists remember their filters and searches. If a link from another page opens a list with a filter, add `reset=1` to it, such as `route( 'customer@list', [ 'reset' => 1, 'tag' => 5 ] )`, so that it only shows what the link says.

### With a Script

Put it in a file in `resources/js/pages`, and load it at the end of the template:

```php
@section( 'scripts' )
    @include( 'layouts/page-script', [
        'script' => 'customer/edit',
        'data'   => [ 'url' => route( 'customer@list' ) ],
    ] )
@endsection
```

**Do not put scripts in templates**, nor attributes such as `onclick`: the [content security policy](../install/security.md#content-security-policy) blocks them.

**Do not put PHP in scripts.** The script gets `data` like this:

```js
import { one, on, pageData } from '../../dom.js';
import { failed, request } from '../../requests.js';

const { url } = pageData( 'customer/edit' );

on( 'click', '#refresh', async() => {
    try {
        const { total } = await request( url );
        one( '#total' ).textContent = total;
    } catch( error ) {
        failed( 'The total could not be loaded. Please try again.', error );
    }
} );
```

What scripts share is in `resources/js`:

| File | For |
|:--|:--|
| `dom.js` | Finding, making, showing and hiding elements, and events |
| `requests.js` | Requests in the background, which include the CSRF token |
| `dialogs.js` | `tell()`, `ask()`, `askFor()` and `openDialog()` |
| `dropdowns.js` | Changing the options of a dropdown, or what is chosen |
| `forms.js` | Saying what is wrong with a field |
| `uploads.js` | Uploading files, with their progress |

Use `textContent` or `make()` to put text in a page, and not `innerHTML`. Names and descriptions come from people, and could have HTML in them.

After you add a file to `pages`, run `npm run build`, or start `npm run dev` again.

## Testing

`tests/Browser/PagesTest.php` opens every page as each type of user. It fails on JavaScript errors, on menus, tabs and dialogs that point at nothing, and on pages that do not fit on a small screen.

To compare how pages look before and after a change, have it save pictures of them:

```sh
DUSK_PICTURES=/tmp/before ./vendor/bin/phpunit tests/Browser/PagesTest.php
```
