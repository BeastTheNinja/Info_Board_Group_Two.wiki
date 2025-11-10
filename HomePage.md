# **Info Board Struktur**

***
## Figma design

***

[Info Board](https://www.figma.com/design/cKTtlpEhMuGPzWncm6ivx0/Untitled?node-id=0-1&t=nRc7rUosMDbbo745-1)

***

## mappe struktur

***
```
Info Board/
├── index.html                 # Main HTML file
├── assets/
│   ├── css/
│   │   ├── main.css          # Compiled CSS output
│   │   └── main.css.map      # Source map for debugging
│   └── js/
│       ├── main.js           # Main application entry point
│       ├── utils/            # Utility modules
│       │   ├── dom.js        # DOM manipulation utilities
│       │   ├── helpers.js    # General helper functions
│       │   └── validation.js # Form validation utilities
│       ├── components/       # Reusable UI components
│       │   ├── Modal.js      # Modal dialog component
│       │   ├── Navigation.js # Navigation component
│       │   ├── Form.js       # Form validation component
│       │   └── FormSimple.js # Simplified form component
│       ├── modules/          # Feature modules
│       │   └── localstorage.js # LocalStorage utilities
│       └── services/         # API and data services (ready for expansion)
├── scss/                     # SCSS source files (7-1 Architecture)
│   ├── main.scss            # Main SCSS entry point
│   ├── abstracts/           # Variables, mixins, functions
│   │   ├── _variables.scss  # Color palette, typography, spacing
│   │   ├── _mixins.scss     # Reusable mixins
│   │   └── _functions.scss  # SCSS utility functions
│   ├── base/                # Base and reset styles
│   │   ├── _reset.scss      # Modern CSS reset
│   │   ├── _typography.scss # Typography styles
│   │   └── _base.scss       # Base element styles
│   ├── layout/              # Layout components
│   │   ├── _header.scss     # Header styles
│   │   ├── _footer.scss     # Footer styles
│   │   ├── _navigation.scss # Navigation styles
│   │   └── _grid.scss       # Grid system and utilities
│   ├── components/          # UI components
│   │   ├── _buttons.scss    # Button styles and variants
│   │   ├── _forms.scss      # Form controls and validation
│   │   └── _cards.scss      # Card component styles
│   ├── pages/               # Page-specific styles
│   ├── themes/              # Theme variations
│   └── vendors/             # Third-party styles
├── LICENSE                  # MIT License
└── README.md               # This documentation
```

***

