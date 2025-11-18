---
description: Figma MCP Integration Guidelines for React/Next.js development in GammaVilla luxury villa platform.
---

# 🎨 Figma Integration (MCP Protocol)


# 🧩 Component Patterns

### Standard Pattern
```ts
// Imports
import { Container, Flex, Text } from '@websolutespa/bom-mixer-ui';
import { getClassNames } from '@websolutespa/bom-core';

// Types
export type ComponentProps = UIComponentProps<{ title?: string }>;

// Implementation
export const Component: React.FC<ComponentProps> = ({ title }) => {
  return (
    <Container>
      <Flex.Col>
        {title && <Text variant="body1">{title}</Text>}
      </Flex.Col>
    </Container>
  );
};
```

### Animation Pattern
```tsx
<AnimatePresence mode="wait">
  <motion.div
    key={uniqueKey}
    initial={{ opacity: 0 }}
    animate={{ opacity: 1 }}
    exit={{ opacity: 0 }}
    transition={{ duration: 0.5 }}
  >
    {content}
  </motion.div>
</AnimatePresence>
```

---

# 📦 Export Rules
- ❌ No `index.ts` in component folders  
- ✅ Update **main** index files only:
  - `components/index.ts`
  - `sections/index.ts`
  - `lazy/index.ts`

---

# 🎨 Design Tokens & Theme
- **Theme config**: `src/mixer/packages/ui/src/theme/theme.json`
- **CSS Variables**: `src/mixer/packages/ui/src/theme/global.vars.ts`

## Font Size → Variant Mapping (Reference Example)

**CRITICAL**: This table is for reference only. **Always check `theme.json`** for the actual typography variants available in the project and match Figma values accordingly.

### Mapping Process:
1. **Extract font size from Figma** (e.g., 96px, 72px, 32px, etc.)
2. **Compare with `theme.json` typography variants** to find the best match
3. **For range values** (e.g., 64–96px): Match with the **upper bound** value from Figma
   - Example: Figma shows 96px → Match with `display1` (64–96px range) because 96px is the upper limit
   - Example: Figma shows 72px → Match with `display3` (48–72px range) because 72px is the upper limit
4. **Choose the closest available variant** from `theme.json` font tokens

| Figma px | Variant Example |
|----------|-----------------|
| 64–96px  | display1 |
| 56–90px  | display2 |
| 48–72px  | display3 |
| 40–48px  | heading1 |
| 32–40px  | heading2 |
| 30–32px  | heading3 |
| 20–24px  | body1 |
| 20px     | body2 |
| 18px     | body3 |
| 16px     | body4 |

---

# 🎨 Color Mapping: Figma → Theme CSS Variables

**CRITICAL**: Always use theme CSS variables instead of hardcoded hex values. Map Figma color values to the appropriate theme variables.

## Mapping Process:
1. **Extract hex colors from Figma** using MCP tools (`get_variable_defs`, `get_code`)
2. **Match with `theme.json` color palette** to find the closest semantic token
3. **Use CSS variables** format: `var(--color-{semantic}-{shade})`

## Common Figma → Theme Mappings:

| Figma Hex | Figma Variable | Theme CSS Variable | Usage |
|-----------|----------------|-------------------|-------|
| `#191919` | color-neutral-900 | `var(--color-neutral-900)` | Primary text, headings |
| `#484848` | color-neutral-600 | `var(--color-neutral-600)` | Secondary text, abstracts |
| `#8A8A8A` | color-neutral-400 | `var(--color-neutral-400)` | Muted text, placeholders |
| `#FFFFFF` | color-neutral-100 | `var(--color-neutral-100)` | White backgrounds, button text |
| `#F4F5F6` | color-neutral-200 | `var(--color-neutral-200)` | Light backgrounds |
| `#E52217` | color-primary | `var(--color-primary-20)` | Primary buttons, CTAs |
| `#FFDAD8` | color-primary-200 | `var(--color-primary-200)` | Light backgrounds, cards |
| `#FFE1E0` | color-primary-100 | `var(--color-primary-100)` | Subtle backgrounds |

## Implementation Examples:
```tsx
// ✅ CORRECT: Use theme CSS variables
<Text variant="heading3" color="var(--color-neutral-900)">{title}</Text>
<Text variant="body2" color="var(--color-neutral-600)">{abstract}</Text>
<Flex.Col backgroundColor="var(--color-primary-200)">Content</Flex.Col>
<Button backgroundColor="var(--color-primary-20)" color="var(--color-neutral-100)">Action</Button>

// ❌ WRONG: Hardcoded hex values
<Text variant="heading3" color="#191919">{title}</Text>
<Text variant="body2" color="#484848">{abstract}</Text>
<Flex.Col backgroundColor="#ffdad8">Content</Flex.Col>
```

**Note**: Always reference `theme.json` for the complete color palette and available shades (100-900, plus special tokens like `primary-20`).

---

# 📐 Media Mapping
```ts
const aspectRatio = 1556 / 1037; // from Figma container
const media = {
  type: "image", // or "video"
  src: "path/to/image.jpg",
  alt: "Description"
};
<Media item={media} aspectRatio={aspectRatio} />
```

**CRITICAL**: Always use the `Media` component for images, videos, and visual content. The `item` prop expects an object with `type`, `src`, and `alt` properties.

---

# 🖼 Icon Workflow (Automated)
1. Export SVG via Figma MCP → `src/mixer/packages/icons/svg/`
2. Auto-generated React component → `src/mixer/packages/icons/src/icons/IconName.tsx`
3. Import from `@gammavilla/icons`

❌ Do not handcraft icon components.

---

# ✅ Mandatory Workflow Summary
1. **Read instruction files**: Always read `ui-components.instructions.md` and `theme.instructions.md` before creating components
2. Always import from Figma MCP first
3. Extract layout, spacing, colors, typography
4. Map typography to theme variants following `ui-components.instructions.md` guidelines
5. Use aspect ratios for media
6. Follow export rules (no nested indexes)
7. Use design system tokens for styling as specified in `theme.instructions.md` so extracting spacing, colors, typography on `theme.json`
8. Use correct data strategy (JSON / hardcoded / selected)
9. Apply Grid system and component formatting rules from `ui-components.instructions.md`
