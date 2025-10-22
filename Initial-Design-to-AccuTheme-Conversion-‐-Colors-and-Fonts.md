# Step 1 - Colors and Fonts

**Note:** below we are **optionally** disabling all the Tw4 default colors (e.g. bg-red-500 stops working)

src/tailwind.css
```
@import "tailwindcss";

@theme {
  --color-*: initial;
  --color-white: #fff;
  [ define our design/theme base colors here, oklch() recommended ]
  --color-midnight: oklch(24% 0.01 240);
  --color-glacier: oklch(88% 0.04 239);
  ...

  --font-display: "MuseoModerno", sans-serif;
  --font-sans: "Inter", sans-serif;
}
```

Important: above we have named and set our font variable, but you still need to bring them into the project. We do this in DNN/AccuTheme in includes/[_preheader.ascx - which contains a modern Google Fonts example](https://github.com/Accuraty/AccuTheme-Tw4/blob/652f7741cc90a3e99c992e2f919aec83ce3d72e9/dnn/Portals/_default/Skins/AccuTheme-Tw4/includes/preheader.ascx#L96). 

``` css
  /* these predated our final choice to use ... see /src/tailwind/theme.css */
  /* A bunch of experiments in auto-lightening and darkening colors... 20250601 JRF */
  --color-accuraty-blue-hsl: hsl(206.12deg 92.39% 36.08%);
  --color-accuraty-blue-h: 206.12;
  --color-accuraty-blue-s: 92.39%;
  --color-accuraty-blue-l: 36.08%;
  --color-accuraty-blue-lighten: hsl(var(--color-accuraty-blue-h),
      var(--color-accuraty-blue-s),
      calc(var(--color-accuraty-blue-l) + 20%));
  --color-accuraty-blue-darken: hsl(var(--color-accuraty-blue-h),
      var(--color-accuraty-blue-s),
      calc(var(--color-accuraty-blue-l) - 10%));
  /* Used for link hover - not official */
  /* What happens if we user the CSS color-mix()? */
  /* https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/color-mix */
  --color-accuraty-blue-lighter-20: color-mix(in oklch,
      var(--color-accuraty-blue) 100%,
      #fff 20%);
  --color-accuraty-blue-lighter-40: color-mix(in oklch,
      var(--color-accuraty-blue) 100%,
      #fff 40%);
  --color-accuraty-blue-lighter-60: color-mix(in oklch,
      var(--color-accuraty-blue) 100%,
      #fff 60%);

  /* End of color variation experiments */
```