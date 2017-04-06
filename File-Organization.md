# Guidelines
- Do not nest directories outside of the `components` directory.
- Within the `components` directory...
  - Do not nest more than 3 levels.
  - Use a generic `shared` directory to group shared components.
  - Use a generic `images` directory to group image assets.
  - Do not nest `shared` directories.
- File/directory names should follow one of the two following patterns.
  - `MyClassName`: Pascal case for constructors.
  - `myUtilityName`: Camel case for utilities and assets.
- If a constructor requires multiple file types, each file should be named `index`.
  - `MyClassName/index.css`
  - `MyClassName/index.js`
  - `MyClassName/index.tpl`

# Generic Directories
- `collections`: `Backbone.Collection` extensions.
- `components`: Non-routable UI components (e.g. any `Marionette.View` extension, pure React components).
- `fonts`: Global font assets.
- `images`: All shared image assets.
- `models`: `Backbone.Model` extensions.
- `screens`: Route handlers (i.e. fetch data, select top-level component to render).

# Example
```
src
├── collections
│   ├── Champs.js
│   └── Categories.js
├── components
│   ├── Champ
│   │   ├── images
│   │   │   ├── bg-champ.jpg
│   │   │   └── icon-champ.png
│   │   ├── index.css
│   │   ├── index.js
│   │   └── index.tpl
│   └── DanceParty
│       ├── DancePartyLoading
│       │   ├── Avatar
│       │   ├── DancePartyLoadingFooter
│       │   ├── DancePartyStatusIndicator
│       │   ├── index.css
│       │   ├── index.js
│       │   └── index.tpl
│       ├── TimerBar
│       ├── shared
│       │   └── SharedForDanceParyLoadingAndTimer
│       ├── index.css
│       ├── index.js
│       └── index.tpl
├── fonts
│   └── global-font.woff2
├── images
│   └── image-used-in-more-than-one-component.png
├── index.js
├── models
│   ├── Category.js
│   └── Champ.js
└── screens
    ├── categories.js
    ├── category.js
    └── settings.js
```