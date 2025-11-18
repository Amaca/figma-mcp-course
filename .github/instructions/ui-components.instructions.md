---
applyTo: "**/*.ts,**/*.tsx"
---

# UI Base Components – Detailed Usage Guide

This document provides a detailed reference for the most commonly used base UI components in the design system. Each section describes the available props and variants, with practical usage notes.

---

## Table of Contents

- [Grid](#grid)
- [Flex](#flex)
- [Text](#text)
- [Media](#media)
- [Button](#button)
- [Link](#link)
- [Container](#container)
- [Spacing Guidelines](#spacing-guidelines)
- [Styling Guidelines](#styling-guidelines)

---

## Grid

**Description:**  
A responsive grid layout component for arranging children in columns and rows.

**Import:**
```js
import { Grid } from '@websolutespa/bom-mixer-ui';
```

**Props (Grid):**

| Prop | Type | Description |
|------|------|-------------|
| xs, sm, md, lg, xl | number | Number of columns to span at each breakpoint |
| className | string | Custom class |
| ... | | All `UIStyledComponentProps` for responsive styles |

**Props (Grid.Row):**

| Prop | Type | Description |
|------|------|-------------|
| columns | string | Number of columns for the row (default: 12) |
| size | string | Column size (default: 1fr) |
| columnGap | string | Gap between columns (px/rem/etc) |
| rowGap | string | Gap between rows (px/rem/etc) |
| variant | string | Theme grid variant (default: 'default') |

**Usage Example:**
```jsx
<Grid.Row columns="12" columnGap="24px" rowGap="16px">
  <Grid xs={6}>Left</Grid>
  <Grid xs={6}>Right</Grid>
</Grid.Row>
```

**Notes:**  
Use the `xs`...`xl` props for responsive layouts. You can nest `Grid` components inside a `Grid.Row`.

## Grid System Guidelines (Figma MCP Components)
- ✅ **Always check Figma grid composition** before implementing layout
- ✅ Use `<Grid.Row>` as wrapper container (creates display: grid)
- ✅ Use `<Grid>` as individual grid elements inside the row
- ✅ Configure responsive widths: `sm={x}`, `md={x}`, `lg={x}`, `xl={x}` **only when needed**
- ✅ **Mobile-first approach**: Grid defaults to 12 columns below the smallest defined breakpoint, so often only `sm={}` is needed
- ✅ Set container end points: `gridColumnEndSm={y+1}`, `gridColumnEndMd={y+1}`, etc. (ALWAYS +1 from desired position) **only when needed**
- ✅ Follow mobile-first responsive design principles
- ✅ **Prefer Grid system over maxWidth**: Use Grid columns for content width instead of setting maxWidth on containers
- ❌ Never use custom CSS Grid or Flexbox outside the design system
- ❌ Avoid maxWidth when Grid columns can achieve the same layout
- ❌ **Don't define unnecessary responsive props**: If content should span 12 columns on mobile, you don't need to set `xs={12}` since it's the default

**CRITICAL GRID RULE**: `gridColumnEnd*` values must always be +1 from the desired end position:
- Want to end at column 12? Use `gridColumnEndSm={13}`
- Want to end at column 6? Use `gridColumnEndMd={7}`  
- Want to end at column 8? Use `gridColumnEndLg={9}`

### Grid Layout Mapping (Figma MCP Components)
```typescript
// Always check Figma grid composition and configure with Grid components
// Grid.Row = wrapper container (display: grid)
// Grid = individual grid element inside the container

<Grid.Row>
  <Grid sm={12} md={6} gridColumnEndSm={13} gridColumnEndMd={7}>
    {/* Content spans 12 cols on mobile, 6 cols on desktop */}
    {/* Ends at column 12 on mobile (+1 = 13), column 6 on desktop (+1 = 7) */}
  </Grid>
  <Grid sm={12} md={6} gridColumnEndSm={13} gridColumnEndMd={13}>
    {/* Content spans 12 cols on mobile, 6 cols on desktop */}
    {/* Ends at column 12 on both mobile and desktop (+1 = 13) */}
  </Grid>
</Grid.Row>

// SIMPLIFIED EXAMPLES (mobile-first defaults):
<Grid.Row>
  <Grid sm={6}>
    {/* Mobile: 12 cols (default), sm and up: 6 cols */}
  </Grid>
  <Grid md={4}>
    {/* Mobile & sm: 12 cols (default), md and up: 4 cols */}
  </Grid>
  <Grid sm={12} md={8} lg={6}>
    {/* Only define breakpoints where layout changes */}
  </Grid>
</Grid.Row>

// CRITICAL: gridColumnEnd values must be +1 from desired end position
// If you want element to end at column 12 → use gridColumnEndSm={13}
// If you want element to end at column 6 → use gridColumnEndMd={7}
// This applies to ALL breakpoints: gridColumnEndSm, gridColumnEndMd, gridColumnEndLg, gridColumnEndXl

// Responsive grid width properties:
// sm={x}, md={x}, lg={x}, xl={x} = define grid element width (only when needed)
// gridColumnEndSm={y+1}, gridColumnEndMd={y+1}, etc. = define where container ends (ALWAYS +1, only when needed)
// DEFAULT BEHAVIOR: Elements below the smallest defined breakpoint automatically span 12 columns
```

---

## Flex

**Description:**  
A group of flexible box layout components for arranging children in rows or columns.

**Import:**
```js
import { Flex } from '@websolutespa/bom-mixer-ui';
```

**Main Components:**
- `Flex`: A flex container (`display: flex; align-items: center`)
- `Flex.Row`: Horizontal flex row
- `Flex.Col`: Vertical flex column
- `Flex.Flow`: Responsive flex with wrapping and column count
- `Flex.Responsive`: Adapts direction based on screen size

**Common Props:**
All support `UIStyledComponentProps` for spacing, alignment, etc.

**Usage Example:**
```jsx
<Flex.Row justifyContent="space-between">
  <Flex>Left</Flex>
  <Flex>Center</Flex>
  <Flex>Right</Flex>
</Flex.Row>
```

**Notes:**  
Use `Flex.Row` for horizontal layouts, `Flex.Col` for vertical, and `Flex.Flow` for responsive flows (e.g., masonry/grid-like).

---

## Text

**Description:**  
Component for rendering styled text with semantic and accessible tags.

**Import:**
```js
import { Text } from '@websolutespa/bom-mixer-ui';
```

**Props:**

| Prop | Type | Description |
|------|------|-------------|
| as | string | HTML tag (e.g. 'p', 'h1') |
| variant | string | Typography variant from `theme.json` font tokens. Available variants are defined in the theme configuration and include display, heading, and paragraph variants with numeric suffixes (e.g., 'display10', 'display20', 'heading10', 'paragraph20'). Always reference `theme.json` for the complete list of available variants. |
| gradient | boolean | If true, applies a gradient effect to text |
| ... | | All `UIStyledComponentProps` for responsive styles |

**Usage Example:**
```jsx
<Text as="h2" variant="display20">Section Title</Text>
<Text variant="paragraph20" gradient>
  Colored text with gradient
</Text>
```

**Variants:**  
Each variant maps to a different typography style (size, weight, line height).

---

## Media

**Description:**  
A flexible media component for displaying images, videos, or icons responsively.

**Import:**
```js
import { Media } from '@websolutespa/bom-mixer-ui';
```

**Props:**

| Prop | Type | Description |
|------|------|-------------|
| item | IMedia | Media object or array (image/video) to display |
| size | string/number/object | Size variant or numeric size |
| circle | boolean | Circular crop (avatar style) |
| rounded | boolean | Rounded corners |
| overlay | boolean/number | Show overlay layer (opacity: number) |
| eager | boolean | Load media eagerly |
| alt | string | Alt text for images |
| title | string | Title attribute |
| informative | boolean | For informative images |
| onLoaded | function | Callback when media loads |
| canLoad | boolean | If false, media is not loaded |
| ... | | All `UIStyledComponentProps` for responsive styles |

**Usage Example:**
```jsx
<Media item={mediaObject} alt="Company logo" circle overlay={0.5} />
```

**Notes:**  
Pass a single object or array to `item`. Overlay can be used for darkening backgrounds.

---

## Button

**Description:**  
A fully styled, accessible button component, supporting many variants.

**Import:**
```js
import { Button } from '@websolutespa/bom-mixer-ui';
```

**Props:**

| Prop | Type | Description |
|------|------|-------------|
| size | string | Size variant (e.g. 'sm', 'md', 'lg', etc.) |
| variant | string | Visual style: 'default', 'primary', 'secondary', 'outline', 'ghost', 'link', 'underline', 'nav', 'circle', 'toggle' |
| onClick | function | Click handler |
| disabled | boolean | Disabled state |
| ... | | All standard button props and `UIStyledComponentProps` |

**Variants:**  
- `primary`: Filled button
- `secondary`: Muted background
- `outline`: Transparent with border
- `ghost`: Transparent
- `link`: Styled as link
- `underline`: Underlined text
- `nav`: For navigation
- `circle`: Circular icon button
- `toggle`: Toggle state

**Usage Example:**
```jsx
<Button variant="primary" size="md" onClick={doSomething}>Save</Button>
<Button variant="ghost" disabled>Disabled</Button>
```

**Notes:**  
Use `variant` and `size` for visual control. Fully accessible.

### Button with Navigation (Recommended Pattern)

For buttons that navigate to other pages, always wrap with `Link` component and use `IMenuHref` type for navigation data:

```tsx
import { IMenuHref } from '@websolutespa/bom-mixer-models';

// Navigation data type
const nav: IMenuHref = {
  type: "link",
  href: "/content/interactive-experience", 
  title: "Discover our platform"
};

// Implementation
<Link href={nav.href || '/'}>
  <Button as="a">
    <Text variant="body3" color="var(--color-neutral-600)">
      {nav.title}
    </Text>
  </Button>
</Link>
```

**Key Points:**
- Always use `IMenuHref` type for navigation objects
- Wrap `Button` with `Link` component for navigation
- Use `as="a"` prop on Button for semantic HTML
- Provide fallback href (`'/'`) for safety
- Use `Text` component inside Button for typography control

---

## Link

**Description:**  
A wrapper around Next.js Link, with extra props for compatibility and accessibility.

**Import:**
```js
import { Link } from '@websolutespa/bom-mixer-ui';
```

**Props:**

| Prop | Type | Description |
|------|------|-------------|
| href | string or UrlObject | Destination URL |
| passHref | boolean | Pass href to child |
| legacyBehavior | boolean | Use legacy Next.js Link behavior |
| prefetch | boolean | Prefetch the page in background |
| children | ReactNode | Link contents |
| ... | | All anchor (`<a>`) props |

**Usuage Example:**
```typescript
// IMenuHref interface
const nav = {
  type: "link",
  href: "/content/interactive-experience",
  title: "Discover our platform"
};

// Component implementation
<Link href={nav.href || '/'}>
  <Button as="a" className="button-a11y">
    <Text>{nav.title}</Text>
  </Button>
</Link>
```

**Notes:**  
If `href` is missing, nothing is rendered. Behaves like Next.js Link with enhancements.
Nav type is usually `IMenuHref`

---

## Container

**Description:**  
Centers and constrains content to max-width breakpoints.

**Import:**
```js
import { Container } from '@websolutespa/bom-mixer-ui';
```

**Props:**

| Prop | Type | Description |
|------|------|-------------|
| variant | string | Container variant (default: 'default', also: 'fluid') |
| ... | | All `UIStyledComponentProps` for responsive styles |

**Usage Example:**
```jsx
<Container>
  <Text>Centered content</Text>
</Container>
<Container variant="fluid">
  <Text>Full width content</Text>
</Container>
```

**Notes:**  
`Container.Fluid` is available for full-width layout.

## Spacing Guidelines
```typescript
// Option 1: CSS Variables in styled-components (for complex components)
const StyledComponent = styled.div`
  padding: var(--p-8);    /* 8px padding all sides */
  margin: var(--m-16);    /* 16px margin all sides */
  gap: var(--g-12);       /* 12px gap */
`;

// Option 2: Utility Classes (preferred for quick styling)
<Grid.Row className="g-8">              {/* gap: 8px */}
  <Grid className="p-4 mx-8 my-12">     {/* padding: 4px, margin-x: 8px, margin-y: 12px */}
    <Text className="mb-6">Content</Text> {/* margin-bottom: 6px */}
  </Grid>
</Grid.Row>

// Option 3: Inline CSS props (UIStyledComponentProps components)
<Box padding="var(--p-8)" margin="var(--m-16)" gap="var(--g-12)">
  <Text variant="body4">Content</Text>
</Box>

<Flex.Col className="g-8" padding="var(--p-12)">
  <Text variant="body4">Content with flex and padding</Text>
</Flex.Col>

// Option 4: Responsive CSS props (inline media queries)
<Box 
  padding="var(--p-4)"
  paddingSm="var(--p-8)" 
  paddingMd="var(--p-16)"
  margin="var(--m-8)"
  marginMd="var(--m-16)"
  backgroundColor="var(--color-grey-shade-50)"
  backgroundColorMd="var(--color-grey-shade-100)"
>
  <Text variant="body4">Responsive content without styled-components</Text>
</Box>

<Flex.Row 
  flexDirection="column"
  flexDirectionMd="row"
  gap="var(--g-4)"
  gapMd="var(--g-8)"
  justifyContent="center"
  justifyContentMd="space-between"
>
  <Text variant="body4">Responsive flex layout</Text>
</Flex.Row>

// Available utility patterns:
// p-* = padding all sides       | px-* = padding horizontal    | py-* = padding vertical
// m-* = margin all sides        | mx-* = margin horizontal     | my-* = margin vertical  
// g-* = gap                     | mt-*, mb-*, ml-*, mr-* = individual margin directions

// Responsive breakpoint suffixes for inline props:
// Sm, Md, Lg, Xl (e.g., paddingSm, backgroundMd, flexDirectionLg, etc.)
// All CSS properties in camelCase can use breakpoint suffixes

## Styling Guidelines
- ✅ Use styled-components for layout and behavior only
- ✅ Use Text components for ALL typography (never custom fonts/sizes)
- ✅ **Use `<Flex.Col>` and `<Flex.Row>` instead of styled divs** for flex layouts
- ✅ **Use inline CSS props** on `UIStyledComponentProps` components (Box, Flex, etc.)
- ✅ **Use responsive props** with breakpoint suffixes: `backgroundSm="blue"`, `paddingMd="16px"`, etc.
- ✅ Follow design system color variables from `global.vars.ts`
- ✅ Always reference CSS variables with `var(--variable-name)` syntax
- ✅ **Media queries**: Use `mediaUp(props, 'breakpoint', css`styles`)` and `mediaDown(props, 'breakpoint', css`styles`)`
- ✅ Implement hover states and transitions consistently
- ✅ Support responsive breakpoints from theme system
- ✅ **Always check props existence**: Add conditional rendering for `title`, `abstract`, `description`, `media`, `nav`, `items` etc.
- ✅ **HTML content rendering**: Use `dangerouslySetInnerHTML` for rich text content with HTML tags
- ❌ Never use inline styles for typography or colors
- ❌ Never create custom CSS variables outside theme system
- ❌ Never use standard CSS media queries (`@media`) in styled-components
- ❌ Don't create styled divs when `Flex.Col/Row` or `Box` can be used

---

## General Notes

- Prefer these base components for consistency, maintainability, and theme support.
- All components accept responsive props (`padding`, `margin`, etc.) and custom className.
- Always validate props existence before rendering (check `title`, `description`, `media`, `nav`, `items`).
- Use luxury villa color scheme: black text on white backgrounds with grey accents.
- Refer to component source and Storybook for advanced usage and more examples.

## GammaVilla Luxury Villa Patterns

### Villa Card Component Example
```jsx
<Container>
  <Grid.Row>
    <Grid sm={12} md={6} gridColumnEndMd={7}>
      <Media 
        item={{type: "image", src: "/villa-hero.jpg", alt: "Luxury villa with pool"}} 
        aspectRatio={16/9} 
      />
    </Grid>
    <Grid sm={12} md={6}>
      <Flex.Col className="g-8" padding="var(--p-16)">
        <Text variant="display2" color="var(--color-primary-950)">Villa Serenity</Text>
        <Text variant="body4" color="var(--color-grey-shade-800)">Stunning oceanfront villa with private pool and panoramic views</Text>
        <Link href="/villa/serenity">
          <Button as="a" backgroundColor="var(--color-primary-950)" color="var(--color-primary-50)">
            <Text variant="cta3" textTransform="uppercase">View Details</Text>
          </Button>
        </Link>
      </Flex.Col>
    </Grid>
  </Grid.Row>
</Container>
```

### Villa Features List Pattern
```jsx
<Flex.Col className="g-12">
  {features && features.map((feature, index) => (
    <Flex.Row key={index} alignItems="center" className="g-8">
      <Media item={{type: "image", src: feature.icon, alt: ""}} width="24px" height="24px" />
      <Text variant="body4">{feature.title}</Text>
    </Flex.Row>
  ))}
</Flex.Col>
```