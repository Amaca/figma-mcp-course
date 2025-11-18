# Store Collections Instructions

This GammaVilla luxury villa platform uses JSON files in `src/mixer/web/store` as structured collections to generate routing and pages for the application. These files provide content data and schemas that are consumed by page components for the villa booking platform.

## Main JSON Collections

- **staticpage.json**: Main page content and component schemas for villa platform pages
- **label.json**: UI text and internationalization labels, accessible via the `useLabel()` hook
- **menu.json**: Navigation structure for villa platform, accessible via the `useLayout()` hook
- **locale.json**: Locale definitions for multi-language support

## Content Structure

- **staticpage.json**: Contains page definitions with component-based structure
- **Component schemas**: Reusable blocks like HeroIntro, CarouselMedia, Map, PickColor, LaunchSquare, PlusList
- **Navigation Interface**: Uses `IMenuHref` with `{type: "link", href: string, title: string}` pattern

## Example: GammaVilla Page Structure

Pages in staticpage.json use component-based architecture with reusable schemas:

```json
[
  {
    "id": 1,
    "title": "Luxury Villa Experience",
    "abstract": "Premium villa booking platform",
    "components": [
      {
        "schema": "hero-intro",
        "colorScheme": "light",
        "title": "Discover Your Perfect Villa",
        "description": "Luxury accommodations in stunning locations",
        "media": {
          "src": "/images/villa-hero.jpg",
          "type": "image",
          "alt": "Luxury villa with pool"
        },
        "nav": {
          "type": "link",
          "href": "/villas",
          "title": "Browse Villas"
        }
      }
    ]
  }
]
```

### Components Array

Inside the `components` array you find the list of components to render for the page. Each object has a `schema` property that references the component type.  
Every schema corresponds to a React component configured in `src/mixer/packages/ui/src/lazy` and exported in its `index.ts`.  
This allows dynamic rendering of page sections based on the JSON configuration.

To render these components, use the `<LazyLoader />` component from `@websolutespa/bom-mixer-ui`, which cycles through the array and loads the correct lazy component for each schema.

## Usage

- Place all mock collection JSON files in `src/mixer/web/store`.
- Reference these files in page templates under `/src/mixer/seb/src/pages/[market]/[locale]/**`.
- Use the routing convention (`_index.json`, `_detail.json`) for collections to enable both listing and detail pages.
- Use hooks (`useLabel()`, `useLayout()`) to access label and menu data in components.
- Use the `schema` property in the `components` array to dynamically render the corresponding UI component via `<LazyLoader />`\n\n## Content Validation Guidelines\n\n- **Props existence**: Always check `title`, `abstract`, `description`, `media`, `nav`, `items` before rendering\n- **Conditional containers**: Only show wrapper elements when content exists\n- **Array validation**: Use `items && items.length > 0` for array props\n- **HTML content**: Use `dangerouslySetInnerHTML` for rich text with HTML formatting\n\n## Media Management\n\n- **Interface**: Uses `IMedia` from `@websolutespa/bom-core`\n- **Format**: `{type: \"image\"|\"video\", src: string, alt?: string}`\n- **Aspect ratios**: Calculate from Figma dimensions (width/height)\n- **Component**: Always use `<Media>` component, never raw `<img>` or `<video>` tags