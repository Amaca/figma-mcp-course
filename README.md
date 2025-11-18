# Copilot Agent & Figma MCP Development

A study has been initiated on the combined use of **Copilot Agent** and **Figma MCP (Media Context Proxy)** to optimize the generation of **React/Next.js** code from Figma designs.

**Objective:** to evaluate efficiency, limitations, and opportunities for improvement on standard Websolute projects.

## 1. What is the Figma MCP Server

Figma launched its **MCP Server**, which allows the context of Figma design files to be integrated directly into development workflows with **LLMs** (Large Language Models, e.g., ChatGPT, Claude Code, Copilot, etc.).

The idea is to give the AI not just an image of the design, but much more structured context: components, variables, interactions, design logic, and so on.

### Why It's Useful

Without context, LLMs can generate generic code that does not respect the style, structure, or conventions of your team/project.

With the Figma MCP Server, the AI can access more precise information about components, design variables, styles, and use this information to produce code that is more consistent and "aligned" with the design.

This also reduces token usage (i.e., LLM context "costs"), because structured data is provided rather than just images.

### Context Is Everything

When working with AI or transitioning from design to code, having **the right context makes all the difference**.

Seeing a component or a screenshot is not enough: knowing **styles, variables, hierarchies, and interactions** allows the AI to generate code that is consistent and faithful to the project.

In other words, the more structured and precise information you provide, the more useful and accurate the result will be.

### What Kind of Context Does the MCP Server Provide?

The server offers various "tools" / context modes:

* **Metadata**
    * Information on components, variables, and styles defined in Figma.
    * For example, if you have defined a color token in Figma with the name and code syntax, the MCP Server can pass that exact code to the model.
    * Allows mapping design and code, for example, indicating to an LLM the exact path of the component in the code (but only with “Code Connect”).

* **Screenshot / Images**
    * Provides screenshots of the screens to give a "visual" view of the interface.
    * Useful for understanding high-level context (e.g., navigation flows, layout, screen sequence) that cannot be deduced from metadata alone.
    * It's not just about copying pixels: these images are an integration to the textual / structured context.

* **Interactivity / Pseudocode**
    * The MCP Server can generate pseudocode (e.g., in React) based on how the design is structured, including interactions (states, behaviors).
    * This helps the LLM understand not only "what the design is made of," but also "how it should work."

* **Content (text, layer, annotations)**
    * Even "placeholder" text in Figma, layer names, and annotations are useful: they can give clues about the real content and how it should be linked to the data model in the code.
    * This helps the AI generate more realistic components (not just UI, but also "what goes inside").


**Further Reading:** - [Guide to the Figma MCP Server](https://help.figma.com/hc/en-us/articles/32132100833559-Guide-to-the-Figma-MCP-server)
- [Figma MCP Installation](https://developers.figma.com/docs/figma-mcp-server/local-server-installation/)
- [Installation Video Tutorial](https://www.youtube.com/watch?v=nPnkMPabCfI)
- [Latest news on Figma MCP and Code Connect](https://www.youtube.com/watch?v=QFjIaN_wlWg&t=2187s)

---

## 2. How to Use It

### Practical Example

Let's try importing components from the Gammavilla project with these prompts:

> **Import all instructions** @workspace load workspace informations, #file:ui and #file:models and make a context with them. Load all #file:copilot-instructions.md files and display their content. Include instructions from all directories and subdirectories, showing them in a structured and readable format. 

> **Simple Import** import from #figma the current selection and add it to #file:iframe.tsx into a simple Flex.Col

> **Import a new component TestComponent** import a new component from #figma using the current selection. It's called TestComponent, add into #file:sections  . Read #file:copilot-instructions.md  #file:figma-mcp.instructions.md and  #file:ui-components.instructions.md then import the figma component. Use also #get_design_context and #get_screenshot before generating code. 

> **Import a new component SuperGallery** import a new component from #figma using the current selection. It's called SuperGallery, add into #file:sections  . Read #file:copilot-instructions.md  #file:figma-mcp.instructions.md and  #file:ui-components.instructions.md then import the figma component. Use also #get_design_context and #get_screenshot before generating code. 


### Focus on MCP Server Features (Tools & Prompts)

* `get_design_context`
    * Extracts the design context of a selection (frame, layer) in Figma.
    * By default, it generates code in `React + Tailwind`, but you can customize the result: other frameworks or existing components in your project.
    * Prompt Examples:
        * generate my Figma selection in React
        * generate my Figma selection using components from src/components/ui
        * `#get_design_context` of the current selection
* `get_variable_defs`
    * Returns variables and styles used in the selection: colors, spacing, typography, etc.
    * Prompt Examples:
        * Which variables are used in my design?
        * I only want the colors and spacing.
        * Give me the variable names and their values.

* `get_code_connect_map`
    * Provides a **mapping** between Figma nodes (node ID) and the actual components in your code.
    * Returns objects with information like:
        * `codeConnectSrc`: path to the component in the code
        * `codeConnectName`: name of the component in the code
    * Useful for realigning the design with the existing codebase.

* `get_screenshot`
    * Allows capturing a screenshot of the selection in Figma.
    * Useful for preserving layout fidelity when the AI generates the code.
    * It is recommended to keep it active, unless there are token consumption issues.
    * Prompt Examples:
        * `#get_screenshot` of current selection and give me some informations about

* `create_design_system_rules`
    * Creates a "rules file" that helps the agent (AI) translate the design while respecting the design system and code architecture.
    * Used to provide instructions on how to generate high-quality, consistent code.
    * The result should be saved to a specific path (e.g., `rules/`) to be used by the agent.
    * Provides a **lightweight** representation of the selection: layers, names, types, dimensions, positions.
    * Useful when the selection is very large and `get_design_context` would generate too much context.
    * Allows working on multiple selections or an entire page.

**Further Reading:** [Figma MCP tools & prompts](https://developers.figma.com/docs/figma-mcp-server/tools-and-prompts/)

### Optimizing Figma MCP Server with Copilot Instructions

**Copilot Instructions** are a fundamental configuration layer when using Figma's MCP: they act as a **technical contract** between the project and the AI, defining rules, conventions, and constraints that ensure consistent output.

**What they allow you to define**

* Clear **naming conventions** for components, tokens, files, and variables.
* **Architecture rules**: folder structure, component placement, variant patterns, organization of Figma libraries.
* **Technical policies**: no hardcoding, mandatory use of design tokens, mapping with `.ts/.json` files.
* **Allowed patterns**: atomic design, component factories, internal hooks, Zod schemas, layout primitives, etc.
* Recognition of internal abstractions, so the AI uses them correctly without continuous reminders.

**Operational Patterns for using Figma MCP**

Instructions can also define **how** the AI should operate using the MCP tools, for example:
* querying variables and tokens;
* navigating the component structure;
* generating MCP requests to extract, update, or validate values;
* combining tools in sequence (e.g., variables → filtering → TS mapping → repo update).

Thanks to these rules, the AI not only knows the standards but follows consistent and repeatable operating procedures using Figma's MCP.

**Further Reading:** [Figma-provided example of copilot instructions](https://github.com/figma/sds/blob/main/.github/copilot-instructions.md)

## 3. Observations

The approach proves useful in component development but requires **constant monitoring and revision**, especially in combination with Figma MCP.

It is advisable to apply it to **atomic components** and **isolated sections**, not to entire pages.

### Areas of Greatest Effectiveness

**AI Agent**

* UI components with interactions (e.g., opening/closing dropdowns, active filters, tabs, accordions).
* Custom hooks and managing React contexts/states.
* Integration of external libraries (e.g., `Ariakit` for accessibility, `Framer Motion` for animations).
* Support for TypeScript models and compilation fixes.

**Figma MCP**

* Sections with simple layouts.
* Strips with logic or layouts similar to others already developed.
* Layouts with clear visual hierarchies and consistent spacing.
* Components with repetitive content types (e.g., product lists, logos, team).
* Good effectiveness when the Figma design is **clean**, with **consistent naming**, **correct auto-layout**, and **well-defined variants**.
* More stable results if the project uses a **shared UI library or design system**.

## 4. Limitations

* The effectiveness of Figma MCP is **strictly correlated** to the structure of the Figma project: if the file does not meet certain standards, the generated code is often unusable.
* Figma MCP cannot correctly interpret some complex layouts.
* When the agent uses Figma MCP, it often does not correctly interpret the logic of the **Mixer** core library (media queries, typography, variants), making code revisions or replacements necessary.
* **Context loss**: data models, patterns, and conventions are not always respected.
* Some proposed solutions are **too articulated or inefficient**, often requiring code revision or prompt adaptation.
* Difficulty in making the agent understand the **global structure** of the application: it works better on localized parts.
* **Extended times** for complex requests: the need for revisions and new prompts can reduce overall efficiency.
* Some libraries, such as **Swiper**, are less integratable autonomously with Figma MCP.

## 5. Ongoing Activities

* Testing on **real projects**.
* Optimization of **Copilot Instructions** to stabilize the **context window**.
* Study of **Tailwind** as a standard UI library to make code generation more efficient compared to Mixer's core components.
* In-depth study of MCP and Copilot during internal training.
* Testing the **Shadcn** library, which uses Tailwind, along with Figma plugins and libraries for code export, to speed up the development process.

## 6. Project Tests

| Project    | Context                                                                                         | Copilot Instructions | Results                                                               | Notes                                                                       |
| :--------- | :---------------------------------------------------------------------------------------------- | :------------------- | :-------------------------------------------------------------------- | :-------------------------------------------------------------------------- |
| Gammavilla | Mixer already started, filesystem populated, instructions introduced only near project end      | No                   | Generated code acceptable but always requires revision                | The context window is easily lost; effectiveness depends on the layout      |
| Moca       | Design project by third parties, without using a library. Project started from scratch on Mixer | Yes                  | Improvement with Copilot Instructions and use of the English language | More stable context window; the non-optimized design library affects export |

**GAMMAVILLA EXAMPLES:**

* map component (on figma `components/select`) `http://localhost:3000/en-ww/staticpage`
* faq component
* plus-list component

**MOCA EXAMPLES:**

* filters component `https://moca-dev.ws-deploy-02.wslabs.it/casi-studio`

**Development Examples with Agents**

* `container-context` and `useWrapper` (`lazy/bannercta`)
* `chapter-context` and `useChapters` (`lazy/block-chapter` and `components/sidebar`)

**Other MCP Use Cases:**

* importing simple atomic components, see Teamsystem Buttons
* importing data entry:
> import from current #figma selection the description of all cards and put them into a <ul></ul> list element use #get_design_context , ex: “first card title name”
* generating styleguide from figma (list of typography, list of colors, list of icons etc), such as:
>import from #figma the list of the typography informations you find from the current selection and list them into a <section>

## 6. Summary

The **Copilot Agent + Figma MCP** integration is promising for the rapid creation of **atomic components** and **consistent UI sections**.

**Main Limitations:**

* Loss of the context window.
* Need for frequent, sometimes massive, revision.
* Dependence on the quality of the Figma design.
* Components not always standardized.
* Cost/Benefit Ratio

## 7. Next Steps

* Automatic generation of **Copilot Instructions** for every new project.
* Improvement of the **internal Figma library** to maximize consistency and efficiency.
* Integration of **Tailwind** on Mixer.
* Comparison between the results of using Figma MCP and tests conducted with **Shadcn**.
* Testing on Figma Code Connect.
