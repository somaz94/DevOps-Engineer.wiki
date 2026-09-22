# Q1: How Web Browsers Work (Rendering Pipeline)

**Question**: Explain the entire process from a user accessing a website to the browser drawing the screen, divided into the Construction and Operation phases.

<br/>

## Key Terms

| Term | Description |
|------|-------------|
| **DOM** | Tree structure built by parsing HTML |
| **CSSOM** | Tree structure built by parsing CSS |
| **Render Tree** | Rendering tree that combines DOM + CSSOM |
| **AST** | Abstract Syntax Tree built by parsing JavaScript code |
| **Construction** | Phase of parsing HTML/CSS/JS and building the Render Tree |
| **Operation** | Rendering phase that performs Layout, Painting, and Composition |
| **CRP** | Critical Rendering Path — the sequence of steps a browser takes to convert HTML/CSS/JS into pixels |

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
    Execute JS → Build AST / may modify DOM & CSSOM
    DOM + CSSOM → Render Tree
    ↓
[Operation Phase]
    Layout   → Calculate position & size of each element
    Paint    → Convert to pixels (rasterization)
    Composite → Merge layers → Final screen output
```

<br/>

## Construction Phase

### HTML Parsing → DOM Tree

The browser converts HTML in the order Bytes → Characters → Tokens → Nodes → DOM.

**Watch out for parser blocking:**
- On `<link rel="stylesheet">` → DOM parsing continues, but rendering and subsequent script execution are blocked until the CSSOM is complete (Render Blocking)
- On `<script>` → DOM construction stops completely until the script finishes executing (Parser Blocking)
- Fix: `<script defer>` (runs after the DOM is complete) / `<script async>` (downloads asynchronously)

### CSS Parsing → CSSOM Tree

- Applies cascading rules (inheritance, specificity)
- Calculates Computed Values (actual pixel values such as 16px)
- Blocks rendering until the CSSOM is complete (Render Blocking Resource)

### JavaScript Execution

- Source → Tokenization → AST → Bytecode (V8 Ignition) → Optimized compilation (TurboFan)
- Can modify DOM/CSSOM → requires rebuilding the Render Tree

### Render Tree Construction

- Combines DOM + CSSOM
- Includes only visual elements (excludes `<head>`, `display:none`)
- Contains no position or size information (calculated in the Layout phase)

<br/>

## Operation Phase

### Layout (Reflow)

Calculates the exact on-screen position and size of each Render Tree node.

- Calculates Position, Dimensions, Overflow, Font Metrics, etc.
- Repeated DOM Read → Write → Read causes Layout Thrashing → fix by grouping reads and writes and processing them in batches

### Paint

Converts the Layout result into actual pixels (rasterization).

- Draws in the order Background, Content, Effects, Composite Layer
- `transform` and `opacity` are handled on the GPU → split into a separate layer, so they are fast

### Composite

The GPU merges multiple Paint layers and outputs the final frame.

- The Compositor Thread runs independently of the main thread
- Handles scrolling and transform animations at 60fps

<br/>

## Critical Rendering Path Optimization

| Bottleneck | Cause | Solution |
|------------|-------|----------|
| CSS Render Blocking | `<link>` tag | Conditional loading with the `media` attribute, inline Critical CSS |
| JS Parser Blocking | `<script>` tag | Use the `defer` / `async` attributes |
| Layout Thrashing | Repeated Read-Write | Perform all reads first, then process writes in a batch |
| Unnecessary Reflow | Frequent DOM manipulation | Use DocumentFragment |

<br/>

→ [Back to List](EN_CS_Knowledge)
