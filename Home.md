![M²VP](https://m2vp.org/logo-partial.svg)

# _Monona•McFarland Voters for Progress_

## Style Guide

|              | SVG                                        | PNG                                        |
|:------------:|--------------------------------------------|--------------------------------------------|
| Partial Logo | ![M²VP](https://m2vp.org/logo-partial.svg) | ![M²VP](https://m2vp.org/logo-partial.png) |
| Email Logo   | ![M²VP](https://m2vp.org/logo-email.svg)   | ![M²VP](https://m2vp.org/logo-email.png)   |
| Full Logo    | ![M²VP](https://m2vp.org/logo-full.svg)    | ![M²VP](https://m2vp.org/logo-full.png)    |

* Logo font is Arial Bold Italic
* Logo color is `#00a0ff` (i.e. `rgb(0, 160, 255)`)
* Use Unicode `U+00B2` (`&#xB2;` or `&sup2;`) rather than `<sup>2</sup>` in _M²VP_ because it renders better in properly designed fonts like Arial
* Use Unicode `U+2022` (`&#x2022;` or `&bull;`) rather than `*` or the like in _Monona•McFarland Voters for Progress_

### HTML / CSS

Add the following to the `<head>` section of your `<html>` document:

```html
<link rel="stylesheet" href="./m2vp.css">
```

(See [m2vp.css].)

You can than use the `logo` class in your HTML `<body>`, e.g.

```html
<div class="logo">
    <div>
        M&sup2;VP
    </div>
    <hr>
    <div>
        Monona&bull;McFarland Voters for Progress
    </div>
</div>
```

Assuming that the Arial font is properly installed (see [fonts.css] and the contents of the [public] directory) then the preceding HTML fragment will render compatibly with the pre-made PNG and SVG logo images.

<details>

<summary>Unicode</summary>

Of course, you can always just use the actual Unicode characters in your HTML if your editor supports it, as in:

```html
<div class="logo">
    <div>
        M²VP
    </div>
    <hr>
    <div>
        Monona•McFarland Voters for Progress
    </div>
</div>
```

But then you are on your own remembering the key combinations to insert `U+00B2` and `U+2022` in your IDE.

</details>

[public]: https://github.com/M2VP/m2vp.org/tree/main/public
[fonts.css]: https://github.com/M2VP/m2vp.org/blob/main/fonts.css
[m2vp.css]: https://github.com/M2VP/m2vp.org/blob/main/m2vp.css