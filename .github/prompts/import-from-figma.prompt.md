---
agent: Front-end
description: 'Import components from Figma into React using Figma MCP integration.'
tools: ['runCommands', 'runTasks', 'edit', 'search', 'figma/*', 'extensions', 'problems', 'changes', 'fetch']
---
# Import React Components from Figma using Figma MCP

## Objective

Automate the process of importing UI components from Figma designs into React components using the Figma MCP integration, following established project conventions and patterns.

**Follow this procedure strictly and in the exact order:**

---

## 1. Load Global Instructions

If the user doesn't write the name of the component to make in React, ask for it.
Before doing anything else, read and internalize all global project instructions, including:

* `.github/copilot-instructions.md` | Domain-specific rules and project structure
* `.github/instructions/theme.instructions.md` | Theme system and design tokens guidelines |
* naming conventions
* code architecture rules
* file structure conventions

Never generate code until all context has been fully processed.

---

## 2. Use Figma MCP to Inspect the Selected Component

Use Figma MCP to:

1. Select the Figma frame or component specified by the user.
2. Retrieve complete metadata, including:

   * layer hierarchy
   * autolayout rules
   * constraints
   * typography and text styles
   * spacing
   * variants and states
   * referenced tokens
   * interactions (if any)

Always treat metadata as the primary source of truth. Use all Figma MCP tools to extract detailed information about the component structure and styles.

---

## 3. Capture a Figma Screenshot

After reading metadata, request or generate a screenshot of the selected frame/component.
Use it to clarify details not expressed in metadata.

---

## 4. Read the UI Component Configuration File

Load the project's component configuration, such as:

* `.github/instructions/ui-components.instructions.md` | UI component development standards |
* `.github/instructions/figma-mcp.instructions.md` | Figma MCP specific guidelines |
* mappings between Figma and React components
* allowed UI components
* available tokens (color, spacing, typography, sizes)
* reusable patterns

Only use components defined in the design system.
Do not invent new components or props.

---

## 5. Generate new Section folder and React File

Create a new section component with the following steps:

* Create a new folder called as the New Component inside the path `src/mixer/packages/ui/src/section/`.
* Create a new file called as the New Component with the extension `.tsx` inside the newly created folder in section.
* Register the new section in the `SECTION_MODULES` located in `src/mixer/packages/ui/src/section/index.ts`.
* Generate the React code for the new section component following the project conventions and using the Figma MCP informations and copilot context as reference.
* Verify if the component has navigation or interaction props and implement them using the project conventions.
* Verify if the component is using icons and import them from `@gammavilla/icons` package or add a new .svg file into `src/mixer/packages/icons/svg` then use the new IconComponent in the new component.
* Add mock data in `src/mixer/web/store/staticpage.json` into components array. You can add an object like this:
{
  "schema: "NewComponent",
  ... // add here the props needed for the new component
}
 before "schema": "Iframe" object following the patterns used in other components. Fix the models structure of the new component if needed. 

Remember to follow the project conventions strictly.

---

## 6. Generate Lazy Component

Create the lazy component. This will act as a wrapper for the new component, allowing you to map the props from the collection JSON to the new section component by following these steps:

* Create a new folder called as the New Component inside the path `src/mixer/packages/ui/src/lazy/`.
* Create a new file called as the New Component with the extension `.tsx` inside the newly created folder in lazy.
* Register the new lazy in the `LAZY_MODULES` located in `src/mixer/packages/ui/src/lazy/index.ts`.
* Generate the React code for the new lazy component following the project conventions and using the Figma MCP informations and copilot context as reference. 

Remember to follow the project conventions strictly.

---

## 7. Final Validation

Before delivering the final code:

* verify all tokens and components match the design system and the UI components
* verify all the typescript models to match the other components models
* follow naming conventions
* if localhost is available, open the page on the right port /en-ww/staticpage if not, run "npm run mixer" then open the page on the right port /en-ww/staticpage 

If any information is missing or unclear, ask clarifying questions before writing code.

