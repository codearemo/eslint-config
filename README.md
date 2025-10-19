# @codearemo/eslint-config

A shareable ESLint configuration that includes React, TypeScript, and accessibility best practices.

## Installation

```bash
npm install --save-dev @codearemo/eslint-config

# Install peer dependencies
npm install --save-dev eslint @typescript-eslint/eslint-plugin @typescript-eslint/parser eslint-plugin-react eslint-plugin-react-hooks eslint-plugin-jsx-a11y eslint-plugin-import
```

## Usage

Add this to your `.eslintrc.js` or `.eslintrc.json`:

### .eslintrc.js
```javascript
module.exports = {
  extends: ['@codearemo/eslint-config'],
  // Add any project-specific rules here
  rules: {
    // Your custom rules
  }
};
```

### .eslintrc.json
```json
{
  "extends": ["@codearemo/eslint-config"]
}
```

## What's Included

This config includes rules for:

- **ESLint Recommended**: Core JavaScript best practices
- **TypeScript**: Type-safe coding patterns
- **React**: Modern React development (17+ with hooks)
- **React Hooks**: Proper hooks usage patterns
- **Accessibility (jsx-a11y)**: WCAG compliance and a11y best practices
- **Import/Export**: Clean module organization and imports

## Key Features

- ✅ **React 17+ Ready**: No need for `React` imports in JSX files
- ✅ **TypeScript First**: Optimized for TypeScript projects
- ✅ **Accessibility Focus**: Comprehensive a11y rules
- ✅ **Import Organization**: Automatic import sorting and organization
- ✅ **Code Quality**: Enforces modern JavaScript/TypeScript patterns
- ✅ **Test-Friendly**: Special rules for test files

## Rule Highlights

- Enforces single quotes and trailing commas
- Warns on console statements (perfect for catching debug logs)
- Requires proper alt text for images
- Enforces proper ARIA attributes
- Organizes imports alphabetically with proper grouping
- Prevents common React anti-patterns
- Uses TypeScript for prop validation (no PropTypes needed)

## Scripts

Add these to your `package.json`:

```json
{
  "scripts": {
    "lint": "eslint . --ext .js,.jsx,.ts,.tsx",
    "lint:fix": "eslint . --ext .js,.jsx,.ts,.tsx --fix"
  }
}
```

## VS Code Integration

Install the ESLint extension and add this to your VS Code settings:

```json
{
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "eslint.validate": [
    "javascript",
    "javascriptreact",
    "typescript",
    "typescriptreact"
  ]
}
```

## Extending the Configuration

You can extend this config with your own rules:

```javascript
module.exports = {
  extends: ['@codearemo/eslint-config'],
  rules: {
    // Override or add rules
    'no-console': 'error', // Make console statements errors instead of warnings
    'react/jsx-props-no-spreading': 'warn', // Warn about prop spreading
  },
  overrides: [
    {
      files: ['src/components/**/*.tsx'],
      rules: {
        // Component-specific rules
        'max-len': ['error', { code: 120 }],
      },
    },
  ],
};
```

## License

MIT
