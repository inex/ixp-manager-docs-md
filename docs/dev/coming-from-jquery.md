# Coming from jQuery

Since V8, IXP Manager does not include jQuery. This page is for those who know jQuery: how you used to do it, and how to do it now. See [Frontend](frontend.md) for where scripts go and how to load them.

**First check if you need a script at all.** To delete something with a question first, to sort and search a table, or to show a part of a form, [an attribute is enough](frontend.md#without-a-script).

If you do, most of it is what browsers have built in. We add a few short functions for what scripts do the most:

```js
import { all, hide, make, on, one, show } from '../../dom.js';
```

In the script of a [skin](../features/skinning.md), there is nothing to import. Put `ixp.` before the names instead, such as `ixp.one( '#x' )`, and use `<script type="module">`.

## Finding Elements

`one()` gives you an element, and `all()` an array of them. In the examples below, `element` is one that you already have, and `$element` is the same one in jQuery.

| jQuery | Now |
|:--|:--|
| `$( '#x' )` | `one( '#x' )` |
| `$( '.x' )` | `all( '.x' )` |
| `$element.find( '.x' )` | `all( '.x', element )` |
| `$element.closest( '.box' )` | `element.closest( '.box' )` |
| `$element.parent()` | `element.parentElement` |
| `$element.children()` | `[ ...element.children ]` |
| `$element.next()` | `element.nextElementSibling` |
| `$element.prev()` | `element.previousElementSibling` |
| `$( '.x' ).first()` | `one( '.x' )` |
| `$( '.x' ).length` | `all( '.x' ).length` |
| `$( '.x' ).filter( '.on' )` | `all( '.x.on' )` |
| `$element.is( '.on' )` | `element.matches( '.on' )` |
| `$( 'input:checked' )` | `all( 'input:checked' )` |

`:visible`, `:first`, `:radio` and `:eq()` are jQuery's own, and do not work in a browser. For example, use `input[type=radio]` for `:radio`.

## Reading and Changing Elements

| jQuery | Now |
|:--|:--|
| `$( '#field' ).val()` | `one( '#field' ).value` |
| `$( '#field' ).val( 'new' )` | `one( '#field' ).value = 'new'` |
| `$( '#tick' ).prop( 'checked' )` | `one( '#tick' ).checked` |
| `$( '#field' ).prop( 'disabled', true )` | `one( '#field' ).disabled = true` |
| `$element.attr( 'title' )` | `element.getAttribute( 'title' )` |
| `$element.attr( 'title', 'New' )` | `element.setAttribute( 'title', 'New' )` |
| `$element.removeAttr( 'title' )` | `element.removeAttribute( 'title' )` |
| `$element.data( 'owner' )` | `element.dataset.owner` |
| `$element.text()` | `element.textContent` |
| `$element.text( 'a < b' )` | `element.textContent = 'a < b'` |
| `$element.addClass( 'new' )` | `element.classList.add( 'new' )` |
| `$element.removeClass( 'on' )` | `element.classList.remove( 'on' )` |
| `$element.toggleClass( 'on' )` | `element.classList.toggle( 'on' )` |
| `$element.hasClass( 'on' )` | `element.classList.contains( 'on' )` |
| `$( '.x' ).addClass( 'new' )` | `all( '.x' ).forEach( x => x.classList.add( 'new' ) )` |
| `$element.css( 'color', 'red' )` | `element.style.color = 'red'` |
| `$element.append( $( '<b>' ).text( 'Hi' ) )` | `element.append( make( 'b', {}, 'Hi' ) )` |
| `$element.prepend( 'Hi' )` | `element.prepend( 'Hi' )` |
| `$element.remove()` | `element.remove()` |
| `$element.empty()` | `element.replaceChildren()` |

To show and hide something:

| jQuery | Now |
|:--|:--|
| `$element.show()`, `.slideDown()`, `.fadeIn()` | `show( element )` |
| `$element.hide()`, `.slideUp()`, `.fadeOut()` | `hide( element )` |
| `$element.toggle( condition )` | `show( element, condition )` |

To make something new, use `make()`, with its attributes and then what is in it:

```js
// before
$( '#list' ).append( `<li><a href="${url}">${name}</a></li>` );

// now
one( '#list' ).append( make( 'li', {}, make( 'a', { href: url }, name ) ) );
```

The first is a security hole if someone puts HTML in their name. `make()` always treats it as text, so there is nothing to escape.

## Events

| jQuery | Now |
|:--|:--|
| `$( document ).ready( ... )` | Not needed: our scripts run when the page is ready |
| `$( '.x' ).click( function() { ... } )` | `on( 'click', '.x', ( event, element ) => { ... } )` |
| `$( document ).on( 'click', '.x', ... )` | The same as above |
| `$( this )` | `element`, which the function is given |
| `return false` | `event.preventDefault()` |
| `$( '#x' ).trigger( 'change' )` | `one( '#x' ).dispatchEvent( new Event( 'change', { bubbles: true } ) )` |
| `.focus( ... )`, `.blur( ... )` | `on( 'focusin', ... )`, `on( 'focusout', ... )` |

`on()` also works for elements that are added to the page later, and for rows on the other pages of a list.

## Requests

| jQuery | Now |
|:--|:--|
| `$.get( url )`, `$.getJSON( url )` | `await request( url )` |
| `$.post( url, data )` | `await request( url, { method: 'POST', data } )` |
| `$.ajax( url, { type: 'DELETE' } )` | `await request( url, { method: 'DELETE' } )` |
| `.done( function( data ) { ... } )` | The lines after `await` |
| `.fail( function() { ... } )` | `catch( error ) { ... }` |
| `.always( function() { ... } )` | `finally { ... }` |
| `error.responseJSON.errors` | `error.errors`: what is wrong with each field |
| `_token: '{{ csrf_token() }}'` | Not needed: `request()` sends it |

These are in `requests.js`. Use `failed()` to tell the user that something did not work. A function that uses `await` has to be `async`:

```js
on( 'click', '#refresh', async( event, button ) => {
    button.disabled = true;
    try {
        const { total } = await request( url );
        one( '#total' ).textContent = total;
    } catch( error ) {
        failed( 'The total could not be loaded. Please try again.', error );
    } finally {
        button.disabled = false;
    }
} );
```

## Dialogs, Dropdowns and Lists

| With jQuery | Now | From |
|:--|:--|:--|
| `bootbox.alert( text )` | `tell( title, text )` | `dialogs.js` |
| `bootbox.confirm( text, callback )` | `if( await ask( title, text ) ) { ... }` | `dialogs.js` |
| `bootbox.prompt( title, callback )` | `const text = await askFor( title )` | `dialogs.js` |
| `bootbox.dialog( { ... } )` | `openDialog( { ... } )` | `dialogs.js` |
| `$( '#dialog' ).modal( 'show' )` | `showModal( one( '#dialog' ) )` | `dialogs.js` |
| `$( '#dialog' ).modal( 'hide' )` | `closeModal( one( '#dialog' ) )` | `dialogs.js` |
| `$( '#x' ).select2()` | `<select class="chzn-select">` | |
| `.val( 5 ).trigger( 'change' )` on a dropdown | `choose( select, 5 )` | `dropdowns.js` |
| `.val( 5 ).trigger( 'change.select2' )` | `setChoice( select, 5 )` | `dropdowns.js` |
| `.html( '<option>...' )` on a dropdown | `setOptions( select, [ { value: 5, text: 'Five' } ] )` | `dropdowns.js` |
| `$( '#x' ).DataTable( { ... } )` | `<table data-ixp-list>` | |
| `$( '.x' ).tooltip()` | `data-bs-toggle="tooltip"` | |

## Looping

| jQuery | Now |
|:--|:--|
| `$( '.x' ).each( function() { ... } )` | `all( '.x' ).forEach( element => { ... } )` |
| `$.each( list, function( i, item ) { ... } )` | `list.forEach( ( item, i ) => { ... } )` |
| `$.each( object, function( key, value ) { ... } )` | `Object.entries( object ).forEach( ( [ key, value ] ) => { ... } )` |
| `$( '.x' ).map( ... ).get()` | `all( '.x' ).map( ... )` |
| `$.trim( text )` | `text.trim()` |
| `$.inArray( x, list ) !== -1` | `list.includes( x )` |

## Two Real Examples

### A Checkbox That Changes Another

A private VLAN is not exported to IX-F. This was in a template:

```js
$( document ).ready( function() {
    if( $( "#private" ).prop( 'checked' ) ) {
        $( "#export_to_ixf" ).prop( 'checked', false );
        $( "#export_to_ixf" ).attr( 'disabled', true );
    }

    $( "#private" ).on( 'change', function( e ) {
        if( $( "#private" ).prop( 'checked' ) ) {
            $( "#export_to_ixf" ).prop( 'checked', false );
            $( "#export_to_ixf" ).attr( 'disabled', true );
        } else {
            $( "#export_to_ixf" ).removeAttr( 'disabled' );
            $( "#export_to_ixf" ).prop( 'checked', true );
        }
    } );
} );
```

It is now `resources/js/pages/vlan/edit.js`:

```js
import { one } from '../../dom.js';

const isPrivate = one( '#private' );
const inExport  = one( '#export_to_ixf' );

if( isPrivate.checked ) {
    inExport.checked  = false;
    inExport.disabled = true;
}

isPrivate.addEventListener( 'change', () => {
    inExport.checked  = !isPrivate.checked;
    inExport.disabled = isPrivate.checked;
} );
```

If you already have the element, `addEventListener()` does the same as `on()`.

### A Request, With Data from PHP

The list of infrastructures shows a banner if one of them is not registered with us. This was the script, with PHP in it:

```php
let ixfids = [ {!! implode( ', ', $ids ) !!} ];
let showRegBanner = false;

$.getJSON( '{!! route( 'ixpmanager-users/ixf-ids' ) !!}' )
    .done( function( ixps ) {
        ixfids.forEach( function( id ) {
            if( !ixps.includes( id ) ) {
                showRegBanner = true;
            }
        } );

        if( showRegBanner ) {
            $( '#infra_reg_banner' ).slideDown();
        }
    } )
    .fail( function() {
        console.log( 'FAILED to fetch registered IXP Manager instances' );
    } );
```

Now the template only has the data:

```php
@include( 'layouts/page-script', [
    'script' => 'infrastructure/list',
    'data'   => [ 'url' => route( 'ixpmanager-users/ixf-ids' ), 'ids' => $ids ],
] )
```

and `resources/js/pages/infrastructure/list.js` has the script:

```js
import { one, pageData, show } from '../../dom.js';
import { request } from '../../requests.js';

const { url, ids } = pageData( 'infrastructure/list' );

try {
    const registered = await request( url );
    show( one( '#infra_reg_banner' ), ids.some( id => !registered.includes( id ) ) );
} catch( error ) {
    console.log( 'Could not fetch the registered instances', error.message );
}
```

## What Catches People Out

**An element that is not there.** jQuery does nothing, without a word. `one()` gives you `null`, and using it stops the script with `Cannot read properties of null`. If it is not always on the page, use `one( '#x' )?.remove()`, or `if( element ) { ... }`. `show()` and `hide()` allow for it.

**One or all.** `$( '.x' ).addClass( ... )` changes every element. `one( '.x' )` is only the first: use `all( '.x' ).forEach( ... )`.

**`this` does not work in an arrow function.** Use the `element` that `on()` gives you.

**`dataset` is always text.** jQuery's `.data( 'id' )` turns `"5"` into a number and `"false"` into `false`. With `dataset`, `"false"` is a text, and so counts as true. Use `Number( element.dataset.id )`, `element.dataset.active === 'true'` or `JSON.parse( ... )`. The name changes too: `data-user-id` is `dataset.userId`.

**Changing a value tells nobody.** As with jQuery, `field.value = 5` does not run what listens for `change`. Send the event yourself, or for a dropdown, use `choose()`.

**Dropdowns need to be told.** After `select.value = 5`, a dropdown that can be searched still shows the old choice. Use `setChoice()` or `choose()`.

**Functions are not global.** `onclick="doIt()"` in a template cannot see a function in a script. Use `on( 'click', ... )`.

**What you add later.** After you add a list, dropdown or tooltip to a page, call `setUpLists()`, `setUpDropdowns()` or `setUpTips()` with the element that it is in.

**`innerHTML` is not `.html()`.** It does not run any `<script>` in the HTML, and like `.html()`, it must never be given a text from a person. Use `textContent` or `make()`.

## If You Are Stuck

To find what you still have to change:

```sh
grep -rnE '\$\(|\$\.|jQuery|bootbox|select2' resources/skins/example
```

`$ is not defined` in your browser's console means that a script still uses jQuery.

For more, [You Might Not Need jQuery](https://youmightnotneedjquery.com/) has the equivalent of most functions, and [MDN](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model) explains what browsers have built in.
