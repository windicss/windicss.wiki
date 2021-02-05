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
