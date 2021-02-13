## Installation

    npm i -g windicss

#### Learn how to use it

    windicss --help

#### Initialize a simple html project

    windicss --init <project>

    windicss --init <project> --compile

#### Compile to tailwindcss

    windicss './**/*.html' -to tailwind.css

    windicss './**/*.html' -mto tailwind.min.css

#### Transform tailwindcss to normal css file

    windicss './**/*.html' -cto windi.css

    windicss './**/*.html' -ts

    windicss './**/*.html' -cts

***

## Using with Preprocessors

vue: [vue-windicss-preprocess](https://github.com/voorjaar/vue-windicss-preprocess)

svelte: [svelte-windicss-preprocess](https://github.com/voorjaar/svelte-windicss-preprocess)

vite: [vite-plugin-windicss](https://github.com/antfu/vite-plugin-windicss)

react and angular: coming soon...