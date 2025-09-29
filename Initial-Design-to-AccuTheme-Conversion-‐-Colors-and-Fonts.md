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