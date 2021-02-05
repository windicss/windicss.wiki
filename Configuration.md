## Sample File

```js
// Example `tailwind.config.js` file
const colors = require('windicss/colors');
const plugin = require('windicss/plugin');

module.exports = {
  darkMode: "class", // or 'media'
  theme: {
    screens: {
      sm: "640px",
      md: "768px",
      lg: "1024px",
      xl: "1280px",
      "2xl": "1536px",
    },
    colors: {
      gray: colors.coolGray,
      blue: colors.lightBlue,
      red: colors.rose,
      pink: colors.fuchsia,
    },
    fontFamily: {
      sans: ['Graphik', 'sans-serif'],
      serif: ['Merriweather', 'serif'],
    },
    extend: {
      spacing: {
        '128': '32rem',
        '144': '36rem',
      },
      borderRadius: {
        '4xl': '2rem',
      }
    }
  },
  variants: {
    extend: {
      borderColor: ['focus-visible'],
      opacity: ['disabled'],
    }
  },
  plugins: [
    plugin(function({ addUtilities }) {
      const newUtilities = {
        '.skew-10deg': {
          transform: 'skewY(-10deg)',
        },
        '.skew-15deg': {
          transform: 'skewY(-15deg)',
        },
      }
      addUtilities(newUtilities)
    }),
    plugin(function({ addComponents }) {
      const buttons = {
        '.btn': {
          padding: '.5rem 1rem',
          borderRadius: '.25rem',
          fontWeight: '600',
        },
        '.btn-blue': {
          backgroundColor: '#3490dc',
          color: '#fff',
          '&:hover': {
            backgroundColor: '#2779bd'
          },
        },
        '.btn-red': {
          backgroundColor: '#e3342f',
          color: '#fff',
          '&:hover': {
            backgroundColor: '#cc1f1a'
          },
        },
      }
      addComponents(buttons)
    }),
    plugin(function({ addDynamic, variants }) {
      addDynamic("skew", ({ Utility, theme }) => {
        return Utility.handler
          .handleStatic(theme("skew"))
          .handleNumber(0, 360, "int", (number) => `skewY(-${number}deg)`)
          .createProperty('transform');
        }, variants('skew'));
    }),
    require('windicss/plugin/filters'),
    require('windicss/plugin/forms'),
    require('windicss/plugin/aspect-ratio'),
    require('windicss/plugin/line-clamp'),
    require('windicss/plugin/typography')({
      modifiers: ['DEFAULT', 'sm', 'lg', 'red'],
    }),
  ]
}
```

The sample file is shown above, you don't have to name it `tailwind.config.js`, because you need to specify the file name in the preprocessor after all. Basically all tailwind configurations are supported, please refer to the following table for details.

However, there are still two key points that may be inconsistent with the performance of tailwind. One is **extend**. Both directly defined configuration or extend configuration will preform like extend. That is to say, you can not clear and no need to clear the original configurations because if you don't use the configuration, the corresponding css will not be generated, so there is no need to remove them. The second is that the **variant configuration will not be used**. Windicss enables all variants for all utilities by default. When you input the corresponding class, such as hover:bg-red-500, the corresponding variant css will be generated. This feature is suitable for All utilities, including those added by plugins.

## Supported Configuration

- [x] presets
- [x] darkMode
- [x] prefix
- [x] separator
- [x] important
- [x] theme
- [x] variantOrder
- [x] plugins

> The following configurations can be defined, but they will not be used, and maybe will in the future. I am considering about this.

- [ ] variants
- [ ] corePlugins

## Core Plugins Reference

| Core Plugin | Description |
| :---------- | :---------- |
| [container](Layout#container)	| The container component |
| [accessibility](Accessibility)	| The sr-only and not-sr-only utilities |
| [alignContent](Box-alignment#align-content)	| The align-content utilities like content-end |
| [alignItems](Box-alignment#align-items)	| The align-items utilities like items-center |
| [alignSelf](Box-alignment#align-self)	| The align-self utilities like self-end |
| [animation](Transitions-and-animation#animation)	| The animation utilities like animate-none |
| [appearance](Interactivity#appearance)	| The appearance utilities like appearance-none |
| [backgroundAttachment](Backgrounds#background-attachment)	| The background-attachment utilities like bg-local |
| [backgroundClip](Backgrounds#background-clip)	| The background-clip utilities like bg-clip-padding |
| [backgroundColor](Backgrounds#background-color-%EF%B8%8F)	| The background-color utilities like bg-green-700 |
| [backgroundImage](Backgrounds#background-image)	| The background-image utilities like bg-gradient-to-br |
| [backgroundOpacity](Backgrounds#background-opacity-%EF%B8%8F)	| The background-color opacity utilities like bg-opacity-25 |
| [backgroundPosition](Backgrounds#background-position)	| The background-position utilities like bg-left-top |
| [backgroundRepeat](Backgrounds#background-repeat) | The background-repeat utilities like bg-repeat-x |
| [backgroundSize](Backgrounds#background-size)	| The background-size utilities like bg-cover |
| [borderCollapse](Tables#border-collapse)	| The border-collapse utilities like border-collapse |
| [borderColor](Borders#border-color-%EF%B8%8F)	| The border-color utilities like border-green-700 |
| [borderOpacity](Borders#border-opacity-%EF%B8%8F)	| The border-color opacity utilities like border-opacity-25 |
| [borderRadius](Borders#border-radius-%EF%B8%8F)	| The border-radius utilities like rounded-l-3xl |
| [borderStyle](Borders#border-style)	| The border-style utilities like border-dotted |
| [borderWidth](Borders#border-width-%EF%B8%8F)	| The border-width utilities like border-l-2 |
| [boxShadow](Effects#box-shadow)	| The box-shadow utilities like shadow-lg |
| [boxSizing](Layout#box-sizing)	| The box-sizing utilities like box-border |
| [clear](Layout#clear)	| The clear utilities like clear-right |
| [cursor](Interactivity#cursor)	| The cursor utilities like cursor-wait |
| [display](Layout#display)	| The display utilities like table-column-group |
| [divideColor](Borders#divide-color-%EF%B8%8F)	| The between elements border-color utilities like divide-gray-500 |
| [divideOpacity](Borders#divide-opacity-%EF%B8%8F)	| The divide-opacity utilities like divide-opacity-50 |
| [divideStyle](Borders#divide-style)	| The divide-style utilities like divide-dotted |
| [divideWidth](Borders#divide-width-%EF%B8%8F)	| The between elements border-width utilities like divide-x-2 |
| [fill](SVG#fill-%EF%B8%8F)	| The fill utilities like fill-current |
| [flex](Flexbox#flex)	| The flex utilities like flex-auto |
| [flexDirection](Flexbox#flex-direction)	| The flex-direction utilities like flex-row-reverse |
| [flexGrow](Flexbox#flex-grow)	| The flex-grow utilities like flex-grow-0 |
| [flexShrink](Flexbox#flex-shrink)	| The flex-shrink utilities like flex-shrink-0 |
| [flexWrap](Flexbox#flex-wrap)	| The flex-wrap utilities like flex-wrap-reverse |
| [float](Layout#floats)	| The float utilities like float-left |
| [fontFamily](Typography#font-family)	| The font-family utilities like font-serif |
| [fontSize](Typography#font-size-%EF%B8%8F)	| The font-size utilities like text-3xl |
| [fontSmoothing](Typography#font-smoothing)	| The font-smoothing utilities like antialiased |
| [fontStyle](Typography#font-style)	| The font-style utilities like italic |
| [fontVariantNumeric](Typography#font-variant-numeric)	| The font-variant-numeric utilities like lining-nums |
| [fontWeight](Typography#font-weight-%EF%B8%8F)	| The font-weight utilities like font-medium |
| [gap](Grid#gap-%EF%B8%8F)	| The gap utilities like gap-x-28 |
| [gradientColorStops](Backgrounds#gradient-color-stops-%EF%B8%8F)	| The gradient-color-stops utilities like via-green-700 |
| [gridAutoColumns](Grid#grid-auto-columns)	| The grid-auto-columns utilities like auto-cols-min |
| [gridAutoFlow](Grid#grid-auto-flow)	| The grid-auto-flow utilities like grid-flow-col |
| [gridAutoRows](Grid#grid-auto-rows)	| The grid-auto-rows utilities like auto-rows-min |
| [gridColumn](Grid#grid-column-start--end-%EF%B8%8F)	| The grid-column utilities like col-span-6 |
| [gridColumnEnd](Grid#grid-column-start--end-%EF%B8%8F)	| The grid-column-end utilities like col-end-7 |
| [gridColumnStart](Grid#grid-column-start--end-%EF%B8%8F)	| The grid-column-start utilities like col-start-7 |
| [gridRow](Grid#grid-row-start--end-%EF%B8%8F)	| The grid-row utilities like row-span-3 |
| [gridRowEnd](Grid#grid-row-start--end-%EF%B8%8F)	| The grid-row-end utilities like row-end-4 |
| [gridRowStart](Grid#grid-row-start--end-%EF%B8%8F)	| The grid-row-start utilities like row-start-4 |
| [gridTemplateColumns](Grid#grid-template-columns-%EF%B8%8F)	| The grid-template-columns utilities like grid-cols-7 |
| [gridTemplateRows](Grid#grid-template-rows-%EF%B8%8F)	| The grid-template-rows utilities like grid-rows-4 |
| [height](Sizing#height-%EF%B8%8F)	| The height utilities like h-64 |
| [inset](Layout#top--right--bottom--left-%EF%B8%8F)	| The inset utilities like bottom-10 |
| [justifyContent](Box-alignment#justify-content)	| The justify-content utilities like justify-center |
| [justifyItems](Box-alignment#justify-items)	| The justify-items utilities like justify-items-end |
| [justifySelf](Box-alignment#justify-self)	| The justify-self utilities like justify-self-end |
| [letterSpacing](Typography#letter-spacing-%EF%B8%8F)	| The letter-spacing utilities like tracking-normal |
| [lineHeight](Typography#line-height-%EF%B8%8F)	| The line-height utilities like leading-9 |
| [listStylePosition](Typography#list-style-position)	| The list-style-position utilities like list-inside |
| [listStyleType](Typography#list-style-type)	| The list-style-type utilities like list-disc |
| [margin](Spacing#margin-%EF%B8%8F)	| The margin utilities like ml-8 |
| [maxHeight](Sizing#max-height-%EF%B8%8F)	| The max-height utilities like max-h-32 |
| [maxWidth](Sizing#max-width-%EF%B8%8F)	| The max-width utilities like max-w-5xl |
| [minHeight](Sizing#min-height-%EF%B8%8F)	| The min-height utilities like min-h-full |
| [minWidth](Sizing#min-width-%EF%B8%8F)	| The min-width utilities like min-w-full |
| [objectFit](Layout#object-fit)	| The object-fit utilities like object-fill |
| [objectPosition](Layout#object-position)	| The object-position utilities like object-left-top |
| [opacity](Effects#opacity-%EF%B8%8F)	| The opacity utilities like opacity-50 |
| [order](Flexbox#order-%EF%B8%8F)	| The order utilities like order-8 |
| [outline](Interactivity#outline-%EF%B8%8F)	| The outline utilities like outline-white |
| [overflow](Layout#overflow)	| The overflow utilities like overflow-y-auto |
| [overscrollBehavior](Layout#overscroll-behavior)	| The overscroll-behavior utilities like overscroll-y-contain |
| [padding](Spacing#padding-%EF%B8%8F)	| The padding utilities like pr-4 |
| [placeContent](Box-alignment#place-content)	| The place-content utilities like place-content-between |
| [placeholderColor](Typography#placeholder-color-%EF%B8%8F)	| The placeholder color utilities like placeholder-red-600 |
| [placeholderOpacity](Typography#placeholder-opacity-%EF%B8%8F)	| The placeholder color opacity utilities like placeholder-opacity-25 |
| [placeItems](Box-alignment#place-items)	| The place-items utilities like place-items-end |
| [placeSelf](Box-alignment#place-self)	| The place-self utilities like place-self-end |
| [pointerEvents](Interactivity#pointer-events)	| The pointer-events utilities like pointer-events-none |
| [position](Layout#position)	| The position utilities like absolute |
| [resize](Interactivity#resize)	| The resize utilities like resize-y |
| [ringColor](Borders#ring-color-%EF%B8%8F)	| The ring-color utilities like ring-green-700 |
| [ringOffsetColor](Borders#ring-offset-color-%EF%B8%8F)	| The ring-offset-color utilities like ring-offset-green-700 |
| [ringOffsetWidth](Borders#ring-offset-width-%EF%B8%8F)	| The ring-offset-width utilities like ring-offset-2 |
| [ringOpacity](Borders#ring-opacity-%EF%B8%8F)	| The ring-opacity utilities like ring-opacity-50 |
| [ringWidth](Borders#ring-width-%EF%B8%8F)	| The ring-width utilities like ring-2 |
| [rotate](#rotate)	| The rotate utilities like rotate-180 |
| [scale](Transforms#scale-%EF%B8%8F)	| The scale utilities like scale-x-95 |
| [skew](Transforms#skew-%EF%B8%8F)	| The skew utilities like -skew-x-1 |
| [space](Spacing#space-between-%EF%B8%8F)	| The "space-between" utilities like space-x-4 |
| [stroke](SVG#stroke-%EF%B8%8F) | The stroke utilities like stroke-current |
| [strokeWidth](SVG#stroke-width-%EF%B8%8F)	| The stroke-width utilities like stroke-1 |
| [tableLayout](Tables#table-layout)	| The table-layout utilities like table-auto |
| [textAlign](Typography#text-alignment)	| The text-align utilities like text-center |
| [textColor](Typography#text-color-%EF%B8%8F)	| The text-color utilities like text-green-700 |
| [textDecoration](Typography#text-decoration)	| The text-decoration utilities like line-through |
| [textOpacity](Typography#text-opacity-%EF%B8%8F)	| The text-opacity utilities like text-opacity-50 |
| [textOverflow](Typography#text-overflow)	| The text-overflow utilities like overflow-ellipsis |
| [textTransform](Typography#text-transforms)	| The text-transform utilities like lowercase |
| [transform](Transforms#transform)	| The transform utility (for enabling transform features) |
| [transformOrigin](Transforms#transform-origin)	| The transform-origin utilities like origin-bottom-right |
| [transitionDelay](Transitions-and-animation#transition-delay-%EF%B8%8F)	| The transition-delay utilities like delay-200 |
| [transitionDuration](Transitions-and-animation#transition-duration-%EF%B8%8F)	| The transition-duration utilities like duration-200 |
| [transitionProperty](Transitions-and-animation#transition-property)	| The transition-property utilities like transition-colors |
| [transitionTimingFunction](Transitions-and-animation#transition-timing-function)	| The transition-timing-function utilities like ease-in |
| [translate](Transforms#translate-%EF%B8%8F)	| The translate utilities like -translate-x-full |
| [userSelect](Interactivity#user-select)	| The user-select utilities like select-text |
| [verticalAlign](Typography#vertical-alignment)	| The vertical-align utilities like align-middle |
| [visibility](Layout#visibility)	| The visibility utilities like visible |
| [whitespace](Typography#whitespace)	| The whitespace utilities like whitespace-pre |
| [width](Sizing#width-%EF%B8%8F)	| The width utilities like w-0.5 |
| [wordBreak](Typography#word-break)	| The word-break utilities like break-words |
| [zIndex](Layout#z-index-%EF%B8%8F)	| The z-index utilities like z-30 |