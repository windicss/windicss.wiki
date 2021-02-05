## [Container](https://tailwindcss.com/docs/container)

A component for fixing an element's width to the current breakpoint.

| Class     | Breakpoint     | Properties         |
| :----     | :------------- | :----------------- |
| container | *None*         | width: 100%;       |
|           | sm *(640px)*   | max-width: 640px;  |
|           | md *(768px)*   | max-width: 768px;  |
|           | lg *(1024px)*  | max-width: 1024px; |
|           | xl *(1280px)*  | max-width: 1280px; |
|           | 2xl *(1536px)* | max-width: 1536px; |

### Usage

To center a container, use the mx-auto utility:

```html
<div class="container mx-auto">
  <!-- ... -->
</div>
```

To add horizontal padding, use the `px-{size}` utilities:

```html
<div class="container mx-auto px-4">
  <!-- ... -->
</div>
```

To use a container at only a certain breakpoint and up:

```html
<!-- Full-width fluid until the `lg` breakpoint, then lock to container -->
<div class="md:container md:mx-auto">
  <!-- ... -->
</div>
```

### Customizing

#### Centering by default

```js
// tailwind.config.js
module.exports = {
  theme: {
    container: {
      center: true,
    },
  },
}
```

#### Horizontal padding

```js
// tailwind.config.js
module.exports = {
  theme: {
    container: {
      padding: '2rem',
    },
  },
}
```

Specify a different padding amount for each breakpoint

```js
// tailwind.config.js
module.exports = {
  theme: {
    container: {
      padding: {
        DEFAULT: '1rem',
        sm: '2rem',
        lg: '4rem',
        xl: '5rem',
        '2xl': '6rem',
      },
    },
  },
};
```

***

## [Box Sizing](https://tailwindcss.com/docs/box-sizing)

Utilities for controlling how the browser should calculate an element's total size.

| Class       | Properties                |
| :---------- | :------------------------ |
| box-border  | box-sizing: border-box;   |
| box-content | box-sizing: content-box;  |

## [Display](https://tailwindcss.com/docs/display)

Utilities for controlling the display box type of an element.

| Class  | Properties |
| :----- | :--------- |
| block	| display: block; |
| inline-block | display: inline-block; |
| inline	| display: inline; |
| flex	| display: flex; |
| inline-flex	| display: inline-flex; |
| table	| display: table; |
| table-caption	| display: table-caption; |
| table-cell	| display: table-cell; |
| table-column	| display: table-column; |
| table-column-group	| display: table-column-group; |
| table-footer-group	| display: table-footer-group; |
| table-header-group	| display: table-header-group; |
| table-row-group	| display: table-row-group; |
| table-row	| display: table-row; |
| flow-root	| display: flow-root; |
| grid	| display: grid; |
| inline-grid	| display: inline-grid; |
| contents	| display: contents; |
| hidden	| display: none; |

## [Floats](https://tailwindcss.com/docs/float)

Utilities for controlling the wrapping of content around an element.

| Class  | Properties |
| :----- | :--------- |
| float-right | float: right; |
| float-left | float: left; |
| float-none | float: none; |

## [Clear](https://tailwindcss.com/docs/clear)

Utilities for controlling the wrapping of content around an element.

| Class  | Properties |
| :----- | :--------- |
| clear-left | clear: left; |
| clear-right | clear: right; |
| clear-both | clear: both; |
| clear-none | clear: none; |

## [Object Fit](https://tailwindcss.com/docs/object-fit)

Utilities for controlling how a replaced element's content should be resized.

| Class  | Properties |
| :----- | :--------- |
| object-contain | object-fit: contain; |
| object-cover | object-fit: cover; |
| object-fill | object-fit: fill; |
| object-none | object-fit: none; |
| object-scale-down | object-fit: scale-down; |