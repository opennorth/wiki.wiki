* Avoid using inline styles. A common exception is `<p style="text-align: center;">`.
* Include `width`, `height` and `alt` attributes for all images. `alt` may be empty.
* Don't use self-closing tags like `<br />`. Just write `<br>`.
* Never use an empty `<p>` tag to create whitespace.

## Allowed tags

<table>
<tr><td>h3</td><td>for a first-level header</td></tr>
<tr><td>h4</td><td>for a second-level header</td></tr>
<tr><td>p</td><td>for <strong>p</strong>aragraphs</td></tr>
<tr><td>blockquote</td><td>for quotations</td></tr>
<tr><td>ul</td><td>for <strong>u</strong>nordered <strong>l</strong>ists</td></tr>
<tr><td>ol</td><td>for <strong>o</strong>rdered <strong>l</strong>ists</td></tr>
<tr><td>li</td><td>or <strong>l</strong>ist <strong>i</strong>tems</td></tr>
<tr><td>a</td><td>for hyperlinks</td></tr>
<tr><td>img</td><td>for images</td></tr>
<tr><td>strong</td><td>to <strong>highlight</strong></td></tr>
<tr><td>em</td><td>to <em>em</em>phasize</td></tr>
</table>

The blog post title uses `h2`, which is why headers start at `h3`.

## Forbidden tags

* `b`, use `strong` instead
* `i`, use `em` instead
* `br`, unless you are writing an address, e.g.:
    ```
    <p>
      Organization<br>
      123 Main St<br>
      Anytown
    </p>
    ```