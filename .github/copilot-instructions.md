# GammaVilla Project - Copilot Instructions

This codebase is a TypeScript/React monorepo for a luxury villa web platform, organized into reusable modules for UI components, form logic, hooks, sections, and theme management with a custom design system.

## Instruction Files

The following instruction files contain domain-specific rules and must be read before making changes:

| Pattern | File Path | Description |
| ------- | --------- | ----------- |
| **/*.ts,**/*.tsx | `.github/instructions/figma-mcp.instructions.md` | Figma MCP integration workflow and component creation |
| **/*.ts,**/*.tsx | `.github/instructions/theme.instructions.md` | Theme system and design tokens guidelines |
| **/*.ts,**/*.tsx | `.github/instructions/ui-components.instructions.md` | UI component development standards |
| **/*.json | `.github/instructions/store-collections.instructions.md` | JSON collections structure and routing conventions |
| **/*.ts,**/*.tsx | `.github/chatmodes/Front-end.chatmode.md` | Frontend development workflow and component formatting rules |

## Main Structure

- **src/mixer/packages/ui/components/**: Reusable UI components (cards, banners, sliders, tabs, etc.).
- **src/mixer/packages/ui/hooks/**: Custom React hooks for dialogs, layout, menus, and summaries.
- **src/mixer/packages/ui/layouts/**: Page layout components.
- **src/mixer/packages/ui/lazy/**: Lazy loading logic for sections/components.
- **src/mixer/packages/ui/sections/**: Modular page sections (hero, footer, forms, project-tabs, etc.), each with its own logic and UI.
- **src/mixer/packages/ui/theme/**: Global variables, styles, and theme configuration.
- **src/mixer/packages/models/src/**: Contains TypeScript interfaces, types, and data models used throughout the application for type safety and data structure definition.
- **src/mixer/packages/icons/src/svg/**: Place SVG assets here. These SVGs are compiled and transformed into React components.
- **src/mixer/packages/icons/src/icons/**: Generated React components from SVG assets. These can be imported from `@moca/ui`.

## @gammavilla Libraries

This project includes custom `@gammavilla` scoped packages for internal use:

### Core Packages

- **`@gammavilla/ui`** - Main UI components library
  - Exports all components from `src/mixer/packages/ui/components/`
  - Includes compiled React icon components from `src/mixer/packages/icons/src/icons/`
  - Usage: `import { Button, Card, Icon } from '@gammavilla/ui';`

- **`@gammavilla/models`** - TypeScript interfaces and data models
  - Located in `src/mixer/packages/models/src/`
  - Contains type definitions used throughout the application
  - Usage: `import { UserModel, ProjectModel } from '@gammavilla/models';`

### Additional Internal Packages

- **`@gammavilla/hooks`** - Custom React hooks from `src/mixer/packages/ui/hooks/`
- **`@gammavilla/sections`** - Page sections from `src/mixer/packages/ui/sections/`
- **`@gammavilla/layouts`** - Layout components from `src/mixer/packages/ui/layouts/`
- **`@gammavilla/theme`** - Theme configuration from `src/mixer/packages/ui/theme/`

## Component Creation Commands

This project supports automated component creation through three main commands:

1. **`new comp ComponentName collection-name.json`** - Creates a new lazy component with data structure integration and JSON collection updates
2. **`new comp ComponentName hardcoded`** - Creates a new lazy component with hardcoded content data embedded in the component
3. **`new comp ComponentName`** - Creates a new lazy component with basic structure and empty data model

All commands integrate with **Figma MCP** to extract design tokens, typography, spacing, and layout information from Figma designs. For detailed workflow, implementation patterns, and examples, see `.github/instructions/figma-mcp.instructions.md`.

## Conventions

- Each folder has an `index.ts` file exporting its modules.
- React components use styled-components for styling.
- Forms are managed via components in `fields/` and custom validators.
- Sections are modular and can be loaded dynamically using the lazy system.
- Data models in `models/src/` are imported wherever type definitions are required.
- Data models of components, lazycomponents, sections and layout are defined in their respective files.

## Usage Examples

- To add a new custom field, create a component in `fields/` and export it in `fields.tsx`.
- For a new page section, create a folder in `sections/` and implement the main component.
- Theme variables are defined in `theme/global.vars.ts` and `theme/global.vars.scss`.
- To add a new icon, place the SVG file in `src/mixer/packages/icons/src/svg/`. The build process will generate a React component in `icons/src/icons/`, importable from `@gammavilla/ui`.

## Imports

Import components via their respective `index.ts` files to maintain modularity. 
Doesn't needed to create index.ts for every component folder.


```typescript
// ✅ Preferred
import { Button, Text, Flex } from '@gammavilla/ui';
import { ComponentProps } from '@gammavilla/models';

// ❌ Avoid when @gammavilla package is available
import { Button } from '../../components/button';
```

## Main Dependencies

- React, styled-components, @websolutespa/bom-core, @websolutespa/bom-mixer-forms, @websolutespa/bom-mixer-ui.

## 🧱 Component conventions

- React components → `PascalCase`
- File names → `kebab-case`
- Folders → `kebab-case`
- Props → `camelCase`