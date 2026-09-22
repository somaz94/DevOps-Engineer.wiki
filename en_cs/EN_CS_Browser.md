# Q1: How Web Browsers Work

**Question**: Explain the entire process from a user entering a URL to the browser rendering the page, covering the Construction and Operation phases.

<br/>

## Key Terms

| Term | Description |
|------|-------------|
| **DOM** | Document Object Model — tree structure built by parsing HTML |
| **CSSOM** | CSS Object Model — tree structure built by parsing CSS |
| **Render Tree** | Combined DOM + CSSOM used for rendering |
| **AST** | Abstract Syntax Tree — parsed representation of JavaScript code |
| **Construction** | Phase of parsing HTML/CSS/JS and building the Render Tree |
| **Operation** | Phase of Layout, Painting, and Composition |
| **CRP** | Critical Rendering Path — steps to convert HTML/CSS/JS into pixels |

<br/>

## Overall Flow

```
User enters URL
    ↓
DNS Resolution (domain → IP)
    ↓
TCP 3-Way Handshake + TLS Handshake (HTTPS)
    ↓
HTTP Request / Response
    ↓
[Construction Phase]
    Parse HTML → DOM Tree
    Parse CSS  → CSSOM Tree
    Execute JS → AST / may modify DOM & CSSOM
    DOM + CSSOM → Render Tree
    ↓
[Operation Phase]
    Layout    → Calculate position & size of each element
    Paint     → Convert to pixels (rasterize)
    Composite → Merge layers → Final screen output
```

<br/>

## Construction Phase

### HTML Parsing → DOM Tree

The browser converts HTML in order: Bytes → Characters → Tokens → Nodes → DOM.

**Parser Blocking:**
- `<link rel="stylesheet">` → DOM parsing continues, but rendering and subsequent script execution are blocked until the CSSOM is ready (Render Blocking)
- `<script>` → fully stops DOM construction until script executes (Parser Blocking)
- Fix: `<script defer>` (runs after DOM) / `<script async>` (downloads asynchronously)

### CSS Parsing → CSSOM Tree

- Applies cascading rules (inheritance, specificity)
- Computes final values (e.g., `16px`)
- Blocks rendering until complete (Render Blocking Resource)

### JavaScript Execution

- Source → Tokenization → AST → Bytecode → Optimized compilation
- Can modify DOM/CSSOM → triggers Render Tree rebuild

### Render Tree

- Combines DOM + CSSOM
- Includes only visible elements (excludes `<head>`, `display:none`)
- Does not contain geometry info (calculated in Layout phase)

<br/>

## Operation Phase

### Layout (Reflow)

Calculates the exact position and size of each Render Tree node.

- Computes Position, Dimensions, Overflow, Font Metrics, etc.
- Repeated DOM Read → Write causes Layout Thrashing → use batch processing

### Paint

Converts Layout output into actual pixels (rasterization).

- Layers: Background, Content, Effects, Composite
- `transform` and `opacity` are GPU-accelerated → separate layer, faster

### Composite

GPU merges multiple Paint layers into the final frame.

- Compositor Thread runs independently of the main thread
- Handles scroll and transform animations at 60fps

<br/>

## Critical Rendering Path Optimization

| Bottleneck | Cause | Solution |
|------------|-------|----------|
| CSS Render Blocking | `<link>` tag | Conditional loading with `media`, inline critical CSS |
| JS Parser Blocking | `<script>` tag | Use `defer` / `async` |
| Layout Thrashing | Repeated Read-Write | Batch reads, then batch writes |
| Excessive Reflow | Frequent DOM changes | Use DocumentFragment |

<br/>

## Reference

- [← Back to EN_CS_Knowledge](EN_CS_Knowledge)
