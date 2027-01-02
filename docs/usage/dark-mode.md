# Dark Mode

From V8, IXP Manager can be light or dark. By default it follows your computer or phone: if that is set to dark, or changes at night, so does IXP Manager.

To always have one of them, choose **Light** or **Dark** under *Appearance* in the **My Account** menu. **Automatic** follows your computer again.

The choice is kept in your browser, and not in your account, so you can have a different one on each computer. It also applies to the pages you see before you log in. Printed pages are always light.

Graphs and logos have a white background in dark mode, as most are made for a white page.

## Your Logo

The logo on the login page is `IDENTITY_BIGLOGO`. You can have another one for dark mode, which is then shown without the white background. Set it in `.env`, or under *IXP Identity* in the [settings](../features/settings.md):

```
IDENTITY_BIGLOGO=https://www.example.com/logo.png
IDENTITY_BIGLOGO_DARK=https://www.example.com/logo-for-dark-mode.png
```

The bar at the top of each page is dark in both modes, so the small logo in it needs only one version. To use your own, [skin](../features/skinning.md) `layouts/ixp-logo-header.blade.php`.

## In Your Own Skin

If your [skin](../features/skinning.md) uses Bootstrap's classes, it mostly works by itself. To check, choose Dark and open each page that you have skinned.

Colours of your own stay the same in both, which can make text hard to read. Instead of them, use:

| Instead of | Use |
|:--|:--|
| `color: #1a222b`, `color: black` | `color: var(--bs-body-color)` |
| `color: gray` | `color: var(--bs-secondary-color)` |
| `background: white` | `background: var(--bs-body-bg)` |
| `background: #f8fafc` or another light grey | `background: var(--bs-gray-100)`, or the class `bg-light` |
| `border: 1px solid #ccc` | `border: 1px solid var(--bs-border-color)` |
| `class="bg-white"` | `class="bg-body"` |
| `class="text-dark"` | `class="text-body"` |

In dark mode, `--bs-gray-100` to `--bs-gray-900` are the other way around: 100 is always the closest to the background.

For an image that needs a light background, such as a dark logo, add the class `ixp-on-light`. It does nothing in light mode.

For anything else, write a style for dark mode only:

```css
[data-bs-theme="dark"] .my-banner { background: #10161c; }
```

## When Developing

- Our styles for dark mode are in `resources/scss/ixp/_dark.scss`. If you use the variables above in the other files, there is nothing to add there.
- `tests/Browser/PagesTest.php` opens every page, and fails if there is text that is hard to read in dark mode (less contrast than WCAG AA asks for).
- To take pictures of every page in dark mode:

    ```sh
    DUSK_PICTURES=/tmp/pictures DUSK_PICTURES_THEME=dark ./vendor/bin/phpunit tests/Browser/PagesTest.php
    ```
