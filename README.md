# Packages.jons
AdaptML/
├── package.json
├── package-loader.js
├── compiler.js
├── parser.js
├── lexer.js
└── packages/
    └── adapt.ui/
        ├── package.json
        └── index.js
1. package.json
{
  "name": "adaptml-project",
  "version": "1.0.0",
  "description": "AdaptML Adaptive Markup Language project",
  "type": "module",
  "main": "compiler.js",
  "packages": [
    "adapt.ui"
  ]
}
