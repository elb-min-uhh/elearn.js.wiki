# Additional Elements

There are more elements available when using _elearn.js_.

## Emphasized Blocks

Similar to default _blockcode_ elements, there three additional block types
which display a small image next to the content. To create these blocks you
have to use a `blockcode` element with a specific class containing a `p` with
your content.

### Task

Example:

```html
<blockquote class="task">
    <p>
        Heading
        <br>
        The rest of the content.
    </p>
</blockquote>
```

![Task Block](images/additional_block_task.png)

### Hint

Example:

```html
<blockquote class="hint">
    <p>
        Heading
        <br>
        The rest of the content.
    </p>
</blockquote>
```

![Hint Block](images/additional_block_hint.png)

### Links

Example:

```html
<blockquote class="links">
    <p>
        Heading
        <br>
        The rest of the content.
    </p>
</blockquote>
```

![Links Block](images/additional_block_links.png)

### Emphasize Heading

You can emphasize the first line in each `blockquote > p` by adding the class
`emph-heading`:

```html
<blockquote class="hint emph-heading">
    ...
</blockquote>
```

![Emphasized Heading Block](images/additional_block_emph.png)

## Mouseover Blocks

You can create simple mouseover blocks, which display a specific div whenever you hover the element (or touch on it on a touch device).

Normal:  
![Mouseover Block](images/additional_hover_normal.png)

Hovered:  
![Mouseover Block Hovered](images/additional_hover_hovered.png)

To create this element, use the following syntax:

```html
<div class="hover-info">
    Information
    <div>
        Additional content displayed on hover.
    </div>
</div>
```

You will always need to create a `div.hover-info` with some simple text. This
text will be visible like a normal text and can be used inline, which means in
another text like this

```html
This is an example with some
<div class="hover-info">
    information
    <div>
        Additional content displayed on hover.
    </div>
</div>
in the middle of the line.
```

![Mouseover Block Hovered Inline](images/additional_hover_inline.png)

### Custom Width

By default the block displayed on hovering will never be wider than 50% of the
section width. To change this, you can add the class `full`:

```html
<div class="hover-info full">
    Information
    <div>
        Additional content displayed on hover. With a Very long text.
    </div>
</div>
```

Adding this class the block can get up to 100% wide.

Without `.full`:  
![Mouseover Block Hovered](images/additional_hover_not_full.png)

With `.full`:  
![Mouseover Block Hovered Full](images/additional_hover_full.png)

You can further customize this by using the attributes `data-width` and
`data-full-width`.

* `data-width`: The maximum width of the hover block. Units are `%` and `px`.
This will change the maximum of `100%` which is the default for
`.hover-info.full` elements.  
Example: `<div class="hover-info full" data-width="80%">`
* `data-full-width`: The maximum window width to force the block width to `100%`.
This way you can say, that you block uses a `100%` max width up to devices with
a width of e.g. `400px` and devices wider than that will use the `data-width`.
You cannot use units here. Enter only an integer.  
Example: `<div class="hover-info full" data-width="80%" data-full-width="400">`

![Mouseover Block Hovered Full](images/additional_hover_full_70.png)

## Display on Click or Hideables

If you want a block to only be visible, when the user clicks a button or
a block which can be hidden using a button, you can use `.hideable` elements.

```html
<div class="hideable" show="Show block" hide="Hide block">
    This is some hidden content.
</div>
```

By default a `.hideable` is hidden and only visible after a click on the
corresponding button. You can change this by adding the class `.visible`:

```html
<div class="hideable visible" show="Show block" hide="Hide block">
    This is some hideable content.
</div>
```

The attributes `show` and `hide` will be displayed on the corresponding button,
which is automatically created. The `show` value will be display when the
block is hidden and can be displayed and `hide` the other way around.
You can also use a `name` value which will be appended to the `show` and `hide`
values to save some character space:

```html
<div class="hideable" show="Show" hide="Hide" name="this block with a long name">
    This is some hidden content.
</div>
```

## Multiboxes

Multiboxes are box elements with multiple tabs. This might be useful for
multiple translations of the same content or other things.

![Mouseover Block Hovered Full](images/additional_tabbed_box.png)

```html
<div class="tabbed-box">
    <div class="tab" name="English">
        This block will be visible when English is selected.
    </div>
    <div class="tab" name="Deutsch">
        Dieser Block wird unter dem deutschen Tab angezeigt.
    </div>
</div>
```

The syntax is also pretty simple. Each tab needs to be in the `.tabbed-box`.
The tabs (`.tab`) have a `name` attribute. This should only be basic text
and will be visible in the tab selection. You might use `em` or `b` html
elements.
Within the `.tab` element you can use whatever you want, there are no
restrictions.
