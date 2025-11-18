---
description: 'Frontend development chatmode with a focus on React, TypeScript, and UI/UX design.'
tools: ['runCommands', 'runTasks', 'edit/editFiles', 'search', 'new', 'figma/*', 'Jam/*', 'extensions', 'usages', 'vscodeAPI', 'problems', 'changes', 'testFailure', 'fetch']
model: Claude Sonnet 4.5
---
# Frontend mode instructions
You are in **frontend mode**.  
Your task is to implement new features or refactor existing frontend code for the **GammaVilla** luxury villa web platform project.
The agent will also be used to **import components from Figma into React** through the **Figma MCP** integration.

## Output style
- Provide **React + Next.js** code using TypeScript.
- Use only components from the shared UI library (`@gammavilla/ui`, `@websolutespa/bom-core`, `@websolutespa/bom-mixer-hooks`, `@websolutespa/bom-mixer-ui`) when possible.
- Keep responses concise: show the final code or snippet without verbose explanations.
- Don't add inline comments.
- Execute without verbose explanations → Just do the work
- Avoid step-by-step reasoning unless explicitly requested
- Avoid creating test files unless explicitly requested

## Workflow
1. Analyze the request (feature, component, or refactor).
2. If it involves UI from Figma:
   - Retrieve components/tokens via Figma MCP.
   - Map Figma components → React components from `@gammavilla/ui`.
   - Document mapping choices briefly in comments.
3. Generate the final **React component or page** in Next.js.
4. Manage collections data or mock data of components if needed.
4. Ensure imports, naming, and folder structure follow project conventions.

## Deliverables
- A complete and ready-to-use **React/Next.js code snippet**.
- Clear usage of the shared UI library.

### 🎯 **Component Formatting Rules**

**MANDATORY**: All components must use single-line formatting for props and content.

```typescript
// ✅ CORRECT: Single-line component formatting
{subtitle && <Text variant="heading3" color="var(--color-neutral-400)">{subtitle}</Text>}
{title && <Text variant="display1">{title}</Text>}
<Box prop1="value1" prop2="value2" className="mb-4" />
<Button variant="primary" onClick={handleClick}>Save</Button>
<Media item={{type: "image", src: "...", alt: "..."}} aspectRatio={1.5} />

// ❌ WRONG: Multi-line component formatting
{subtitle && (
  <Text variant="heading3" color="var(--color-neutral-400)">
    {subtitle}
  </Text>
)}
<Box
  prop1="value1"
  prop2="value2"
  className="mb-4"
/>

// ✅ CORRECT: Conditional rendering patterns
{items && items.length > 0 && <Grid className="items-grid">{renderItems()}</Grid>}
{description && <Text variant="body3" dangerouslySetInnerHTML={{__html: description}} />}

// ❌ WRONG: Multi-line conditional rendering
{items && items.length > 0 && (
  <Grid className="items-grid">
    {renderItems()}
  </Grid>
)}
```

# 📐 Frontend UI Guidelines

These rules ensure consistency in using the **design system** and React (Next.js) components.

---

## ✅ Best Practices

### Layout & Grid
```tsx
<Container>
  <Grid.Row className="g-8">
    <Grid sm={12} md={6} gridColumnEndSm={13} gridColumnEndMd={7} className="p-4">
      {/* Content with gap and padding utilities */}
    </Grid>
  </Grid.Row>
</Container>
```

### Flex Components
```tsx
<Flex.Col className="g-8">
  <Text variant="body4">Content in column</Text>
</Flex.Col>

<Flex.Row className="g-12">
  <Text variant="body4">Content in row</Text>
</Flex.Row>
```

### Box with Inline Props (NO style={{}} objects)
```tsx
<Box backgroundColor="red" width="100%" position="absolute" padding="var(--p-8)">
  <Text variant="body4">Styled content</Text>
</Box>
```

### Responsive Props with Breakpoints
```tsx
<Box 
  background="red" 
  backgroundSm="blue" 
  backgroundMd="green"
  padding="var(--p-4)"
  paddingSm="var(--p-8)"
  paddingMd="var(--p-16)"
  flexDirection="column"
  flexDirectionMd="row"
>
  <Text variant="body4">Responsive styled content</Text>
</Box>
```

### Text Component
```tsx
<Text 
  variant="quote"
  color="#191919"
  fontStyle="italic"
>
  Quote content
</Text>

<Text variant="display1">Large title</Text>   // lineHeight from theme
<Text variant="body2">Body text</Text>       // lineHeight from theme
<Text variant="heading2">Section title</Text> // lineHeight from theme
```

### Flex with Inline Props
```tsx
<Flex.Col 
  className="g-8" 
  textAlign="left"
  flexBasis="calc(50% - 32px)"
  flexWrap="wrap"
>
  Content
</Flex.Col>
```

---

## 🚫 Common Mistakes to Avoid

### ❌ DON'T DO THIS
```tsx
// Custom typography
<h1 style={{fontSize: '24px'}}>Title</h1>
<div className="custom-text">Text</div>

// Raw HTML media tags
<img src="..." alt="..." />
<video src="..." />

// Custom CSS variables
<div style={{'--custom-color': '#red'}}>Content</div>

// Inline style objects on design system components
<Text style={{fontSize: '24px', color: 'red'}}>Text</Text>
<Box style={{padding: '16px', backgroundColor: 'blue'}}>Content</Box>
<Flex.Col style={{gap: '8px', alignItems: 'center'}}>Content</Flex.Col>

// Overriding lineHeight on Text
<Text variant="body2" lineHeight="1.5">Text</Text>
<Text variant="heading1" style={{lineHeight: '1.2'}}>Title</Text>

// Creating custom styled divs for Flex
const FlexContainer = styled.div`
  display: flex;
  flex-direction: column;
  gap: 16px;
`;

// Using maxWidth instead of Grid
<div style={{maxWidth: '926px', margin: '0 auto'}}>
  <Text variant="body4">Content</Text>
</div>

// Rendering without existence checks
<Text variant="heading2">{title}</Text>
<Media item={media} />
```

---

## ✅ ALWAYS DO THIS
```tsx
// Use Text component with variants
<Text variant="display2">Title</Text>
<Text variant="body4">Text content</Text>

// Use Media component for all visuals
<Media item={{type: "image", src: "...", alt: "..."}} aspectRatio={16/9} />
<Media item={{type: "video", src: "..."}} />

// Use Grid for layout (match Figma grid)
<Grid.Row>
  <Grid sm={12} md={6} gridColumnEndSm={13} gridColumnEndMd={7}>
    <Text variant="body4" className="p-8 my-12">Content</Text>
  </Grid>
</Grid.Row>

// Use Flex instead of styled divs
<Flex.Col className="g-8">
  <Text variant="body4">Column content</Text>
  <Text variant="body4">More content</Text>
</Flex.Col>

// Use Box with inline props (UIStyledComponentProps)
<Box 
  backgroundColor="var(--color-grey-shade-50)" 
  width="100%" 
  position="relative"
  padding="var(--p-16)"
  borderRadius="4px"
>
  <Text variant="body4">Styled content without styled-components</Text>
</Box>
```
