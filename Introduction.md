## What is windicss?

If you are already familiar with [tailwindcss](https://github.com/tailwindlabs/tailwindcss), then you can think of windicss as a compiler for tailwind, which is similar to the relationship between sass and css or typescript and javascript. It supports all the features of tailwind v2.0, and adds many new features.

Just in case you have never touched tailwindcss, you can think of it as an inline replacement for css.

## Why using it?

### Speed

When windicss was originally developed, the idea was to adapt to the modern JavaScript frameworks, so every time it was built, it was built according to the called utilities, instead of simply generating all the utilities like tailwindcss. This makes windicss build very fast and no need to purge.

Of course you might say that tailwindcss only needs to be built once, and then there is no need to build it again, but is this really correct? Every time you modify the configuration file, it will result in 2-3s or even longer build time, which may make people crazy in practice. Even if you don't modify the configuration file, when you modify the tailwind directives in each module, the build speed is not satisfactory, because tailwind is based on postcss and does not have its own css builder. It is difficult to bring satisfactory speed when using postcss, because it has too many tasks to deal with, such as variables, syntax analysis, syntax debugging and correction, etc., which seriously slows down his compilation speed.

We can imagine that SFC frameworks like vuejs and sveltejs have built-in CSS syntax analysis and error correction, and when we use tailwind, do we really need nested syntax supported by sass or postcss? The answer is obviously no. So windicss comes with a simple CSS parser. Its only job is to transform CSS and process tailwind directives, which makes the compilation speed of tailwind directives significantly improved.

### Unrestricted build

Tailwindcss generates css based on your css configuration file, so it can only generate the ones you configured, as for the ones you don't configured, it can't do anything. Windicss not only supports configuration files, but also supports Unrestricted build. This means that for variables like numbers, sizes, scores, colors, you don't need to configure them, windicss will automatically generate them according to your semantics. You can even pass in variable names, which is very useful in combination with css variables.

#### 1. Number

```js
p-${float[0,...infinite]} -> padding: ${float/4}rem

p-2.5 -> padding: 0.625rem;
p-3.2 -> padding: 0.8rem;
```

#### 2. Size

```js
p-${size} -> padding: ${size} // ${size} should end up with rem|em|px|vh|vw|ch|ex

p-3px -> padding: 3px;
p-4rem -> padding: 4rem;
```

#### 3. Fraction
```js
w-${fraction} -> width: ${fraction -> precent}

w-9/12 -> width: 75%;
```

#### 4. Color
```js
bg-${color} -> background-color: rgba(...)

bg-gray-300 -> background-color: rgba(209, 213, 219, var(--tw-bg-opacity);

bg-hex-${hex} -> background-color: rgba(...)

bg-hex-1c1c1e -> background-color: rgba(28, 28, 30, var(--tw-bg-opacity));
```

#### 5. Variable
```js
bg-$${variableName}

.bg-$test-variable {
  --tw-bg-opacity: 1;
  background-color: rgba(var(--test-variable), var(--tw-bg-opacity));
}
```

### New Features

In addition to Unrestricted build, windicss has many other features.

#### 1. variant attribute

You can use all variants as html attributes to group your utilities. But you should not use mixed attributes, such as sm:hover will not be supported, in this case you should use utility group instead.

```html
<div sm="bg-white font-bold" hover="bg-gray-200" dark="bg-gray-900"/>
```

#### 2. utility group

```html
<div class="bg-white font-light sm:hover:(bg-gray-100 font-medium)"/>
```

#### 3. cross browser support

Windicss has native cross-browser support, which is meant to replace autoprefixer. The implementation method is simply to add cross-browser properties. We believe that if each of your utilities implements cross-browser support, then the entire css will implement cross-browser support. In this way, we transfer the work of autoprefixer to the utility developers, which may be better.

#### 4. new screens

```css
sm: @media (min-width:640px);
+sm: @media (min-width:640px) and (max-width:768px);
-sm: @media (max-width:640px);
...
```

#### 5. new themes

```js
dark: .dark // base on your configuration 
@dark: @media (prefers-color-scheme:dark);
light: .light
@light: @media (prefers-color-scheme:light);
```

#### 6. new states

Support all css [pseudo elements and pseudo classes](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes).

#### 7. postcss build support

Since windicss will not pollute your runtime, it will still generate simple css files, so you can still use postcss plugins in the final build if you want other features.


## How it works?

Windicss has two operating modes, one is called **Interpretation Mode** and the other is called **Compilation Mode**. If you know the classification of programming languages, you should easily think of why they are named so.

The following html as an example:

```html
<div class="py-8 px-8 max-w-sm mx-auto bg-white rounded-xl shadow-md space-y-2 sm:py-4 sm:flex sm:items-center sm:space-y-0 sm:space-x-6">
  <img class="block mx-auto h-24 rounded-full sm:mx-0 sm:flex-shrink-0" src="/img/erin-lindford.jpg" alt="Woman's Face">
  <div class="text-center space-y-2 sm:text-left">
    <div class="space-y-0.5">
      <p class="text-lg text-black font-semibold">
        Erin Lindford
      </p>
      <p class="text-gray-500 font-medium">
        Product Engineer
      </p>
    </div>
    <button class="px-4 py-1 text-sm text-purple-600 font-semibold rounded-full border border-purple-200 hover:text-white hover:bg-purple-600 hover:border-transparent focus:outline-none focus:ring-2 focus:ring-purple-600 focus:ring-offset-2">Message</button>
  </div>
</div>
```

### Interpretation Mode

When set to Interpret Mode, windicss will parse and build each utilities then generate our css file based on the input html.

```css
/* preflight... */

.bg-white {
  --tw-bg-opacity: 1;
  background-color: rgba(255, 255, 255, var(--tw-bg-opacity));
}

.block {
  display: block;
}

/* ... */

@media (min-width: 640px) {
  .sm\:flex {
    display: -webkit-box;
    display: -ms-flexbox;
    display: -webkit-flex;
    display: flex;
  }
  .sm\:flex-shrink-0 {
    -ms-flex-negative: 0;
    -webkit-flex-shrink: 0;
    flex-shrink: 0;
  }
  /* ... */
}
```

### Compilation Mode

The Compilation Mode synthesizes all the css attributes corresponding to the utilities defined in the class attribute, which brings us back to the traditional css writing method, and includes all the great features of tailwindcss. This mode is conducive to JavaScript Frameworks based on SFC templates like [vuejs](https://github.com/vuejs/vue) and [sveltejs](https://github.com/sveltejs/svelte). All we need is a preprocessor.

```html
<div class="windi-15wa4me">
  <img class="windi-1q7lotv" src="/img/erin-lindford.jpg" alt="Woman's Face">
  <div class="windi-7831z4">
    <div class="windi-x3f008">
      <p class="windi-2lluw6">
        Erin Lindford
      </p>
      <p class="windi-1caa1b7">
        Product Engineer
      </p>
    </div>
    <button class="windi-d2pog2">Message</button>
  </div>
</div>
```

```css
/* preflight... */

.windi-15wa4me {
  --tw-bg-opacity: 1; /* bg-white */
  --tw-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06); /* shadow-md */
  -webkit-box-shadow: var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow); /* shadow-md */
  background-color: rgba(255, 255, 255, var(--tw-bg-opacity)); /* bg-white */
  border-radius: 0.75rem; /* rounded-xl */
  box-shadow: var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow); /* shadow-md */
  margin-left: auto; /* mx-auto */
  margin-right: auto; /* mx-auto */
  max-width: 24rem; /* max-w-sm */
  padding-left: 2rem; /* px-8 */
  padding-right: 2rem; /* px-8 */
  padding-top: 2rem; /* py-8 */
  padding-bottom: 2rem; /* py-8 */
}

/* ... */

@media (min-width: 640px) {
  .windi-15wa4me {
    -ms-flex-align: center; /* items-center */
    -webkit-align-items: center; /* items-center */
    -webkit-box-align: center; /* items-center */
    align-items: center; /* items-center */
    display: -ms-flexbox; /* flex */
    display: -webkit-box; /* flex */
    display: -webkit-flex; /* flex */
    display: flex; /* flex */
    padding-top: 1rem; /* py-4 */
    padding-bottom: 1rem; /* py-4 */
  }
  
  /* ... */
}