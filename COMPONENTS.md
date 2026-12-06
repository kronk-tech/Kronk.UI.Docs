# Component reference

Generated from JSDoc in `packages/core/src/components` and `packages/core/src/composites`. Run `npm run docs:components` to update.

## Building a page with an AI agent

Use this file as the API and composition reference when asking an agent to build a Kronk UI page. Start from the closest example below, preserve its element nesting, and replace the sample content with the requested interface.

Kronk UI uses native Custom Elements and light DOM; it does not require a component framework. In a standalone HTML page, load the built styles and script:

```html
<link rel="stylesheet" href="packages/core/dist/ui.css">
<script src="packages/core/dist/ui.js" defer></script>
```

- Use `<ui-shell>` for an application frame; its direct children are layout regions such as `<ui-topbar>`, `<ui-sidebar>`, and `<ui-main>`.
- Use `<ui-container>` to constrain page width, `<ui-stack>` for vertical flow, `<ui-cluster>` for wrapping rows, and `<ui-grid>` for columns.
- Use `<ui-card>` and its header, body, and footer elements to group related content; use `<ui-field>` around form controls for hints and validation.
- Use semantic HTML for page headings, forms, lists, and content. Compose Kronk elements directly; do not invent component tags or attributes.
- Each element below lists its supported attributes and modifiers. Boolean attributes are enabled by presence (for example, `collapsed`); use only documented names and values.
- The Methods section lists only methods explicitly documented as public APIs; methods used only for lifecycle or internal rendering are intentionally omitted.
- Treat examples as valid composition patterns, not just isolated syntax. Check the relevant element entries before choosing attributes or nesting.

## `<ui-accordion>`

Groups disclosure items and optionally limits the group to one open item.

**Attributes**

- `multiple: Allow more than one item to stay open.`

**Examples**

```html
<ui-accordion><ui-accordion-item heading="First section">First content</ui-accordion-item><ui-accordion-item heading="Second section">Second content</ui-accordion-item></ui-accordion>
```

```html
<ui-accordion multiple><ui-accordion-item heading="Profile" open>Profile settings</ui-accordion-item><ui-accordion-item heading="Security">Security settings</ui-accordion-item></ui-accordion>
```

## `<ui-accordion-item>`

Native disclosure item for use inside an accordion.

**Attributes**

- `heading: Disclosure summary.`
- `subheading: Supporting summary text.`
- `open: Start expanded and reflect the current state.`
- `disabled: Prevent the user from toggling the item.`

**Examples**

```html
<ui-accordion-item heading="Shipping">Orders ship within two business days.</ui-accordion-item>
```

```html
<ui-accordion-item heading="Returns" subheading="30-day return window" open>Return unused items within 30 days.</ui-accordion-item>
```

## `<ui-alert>`

Inline status message with optional heading.

**Attributes**

- `variant: Alert color variant.`
- `heading: Optional alert title.`

**Modifiers**

- `variant: info, success, warning, danger`

**Examples**

```html
<ui-alert>Changes saved.</ui-alert>
```

```html
<ui-alert variant="warning" heading="Attention">Check your input.</ui-alert>
```

## `<ui-avatar>`

Displays an image, initials, or a fallback user icon.

**Attributes**

- `src: Image URL.`
- `name: Name used for alt text and initials.`
- `size: Avatar size modifier.`

**Modifiers**

- `size: sm, lg`

**Examples**

```html
<ui-avatar name="Ada Lovelace"></ui-avatar>
```

```html
<ui-avatar src="/ada.jpg" name="Ada Lovelace" size="lg"></ui-avatar>
```

## `<ui-avatar-group>`

Groups avatars and exposes a shared accessible label.

**Attributes**

- `label: Accessible name for the avatar group.`

**Examples**

```html
<ui-avatar-group label="Project team"><ui-avatar name="Ada Lovelace"></ui-avatar><ui-avatar name="Grace Hopper"></ui-avatar><ui-avatar name="Alan Turing"></ui-avatar></ui-avatar-group>
```

```html
<ui-avatar-group label="Reviewers"><ui-avatar name="Katherine Johnson" size="sm"></ui-avatar><ui-avatar name="Margaret Hamilton" size="sm"></ui-avatar></ui-avatar-group>
```

## `<ui-badge>`

Displays a small status label.

**Attributes**

- `variant: Color variant.`
- `outline: Use the outlined style.`

**Modifiers**

- `variant: primary, success, warning, danger, info`
- `outline: boolean`

**Examples**

```html
<ui-badge>New</ui-badge>
```

```html
<ui-badge variant="success" outline>Complete</ui-badge>
```

## `<ui-breadcrumbs>`

Wraps slotted items in an accessible breadcrumb navigation.

**Examples**

```html
<ui-breadcrumbs><a href="/">Home</a><a href="/projects">Projects</a><span>Current</span></ui-breadcrumbs>
```

```html
<ui-breadcrumbs><a href="/">Home</a><span>Settings</span></ui-breadcrumbs>
```

## `<ui-button>`

Styled button or link.

**Attributes**

- `type: Native button type (button, submit, reset).`
- `href: Render as a link when provided.`
- `variant: Visual style.`
- `icon-only: Apply icon-only styling.`
- `primary: Apply primary styling.`
- `disabled: Disable the control.`

**Modifiers**

- `variant: primary, secondary, danger, ghost`
- `primary: boolean`
- `icon-only: boolean`

**Examples**

```html
<ui-button>Save</ui-button>
```

```html
<ui-button primary type="submit">Submit</ui-button>
```

## `<ui-card>`

Surface container for content and optional card sections.

**Attributes**

- `size: Card size.`
- `flat: Remove the shadow.`
- `ghost: Use a transparent surface.`
- `primary: Use the primary accent.`
- `dashed: Use a dashed border.`

**Modifiers**

- `size: sm, lg`
- `flat: boolean`
- `ghost: boolean`
- `primary: boolean`
- `dashed: boolean`

**Examples**

```html
<ui-card><ui-card-body>Content</ui-card-body></ui-card>
```

```html
<ui-card dashed size="lg"><ui-card-header>Title</ui-card-header><ui-card-body>Content</ui-card-body></ui-card>
```

## `<ui-card-body>`

Body section for a card.

**Examples**

```html
<ui-card><ui-card-body>Main content</ui-card-body></ui-card>
```

## `<ui-card-footer>`

Footer section for a card.

**Examples**

```html
<ui-card><ui-card-footer>Actions</ui-card-footer></ui-card>
```

## `<ui-card-header>`

Header section for a card.

**Examples**

```html
<ui-card><ui-card-header>Account</ui-card-header></ui-card>
```

## `<ui-checkbox>`

Labeled checkbox backed by a native form control.

**Attributes**

- `name: Form field name.`
- `value: Submitted value when checked.`
- `label: Visible label.`
- `aria-label: Accessible label when no visible label is provided.`
- `checked: Initial and current checked state.`
- `required: Mark the checkbox as required.`
- `disabled: Disable the checkbox.`

**Methods**

- `checkValidity()` — Return whether the underlying checkbox satisfies its constraints.
- `reportValidity()` — Check constraints and display the browser's validation message when invalid.
- `setCustomValidity(message)` — Set a custom validation message on the underlying checkbox.
- `focus(options)` — Focus the underlying checkbox.
- `reset()` — Restore the checked and value state captured when the element initialized.

**Examples**

```html
<ui-checkbox label="Subscribe to updates" name="subscribe"></ui-checkbox>
```

```html
<ui-checkbox label="Accept the terms" name="terms" value="accepted" required></ui-checkbox>
```

## `<ui-checkbox-group>`

Groups related checkboxes under a shared legend and form name.

**Attributes**

- `label: Accessible group legend.`
- `name: Name applied to checkbox values in this group.`
- `disabled: Disable all choices in the group.`

**Examples**

```html
<ui-checkbox-group label="Topics" name="topics"><ui-checkbox label="Design" value="design"></ui-checkbox><ui-checkbox label="Engineering" value="engineering" checked></ui-checkbox></ui-checkbox-group>
```

```html
<ui-checkbox-group label="Notifications" name="notifications"><ui-checkbox label="Product updates" value="product"></ui-checkbox><ui-checkbox label="Release notes" value="releases"></ui-checkbox></ui-checkbox-group>
```

## `<ui-chip>`

Compact label for a category, filter, or status, optionally dismissible.

**Attributes**

- `variant: Color treatment.`
- `dismissible: Show a button that removes the chip.`
- `disabled: Disable chip dismissal.`
- `aria-label: Accessible name for a dismissible chip.`

**Modifiers**

- `variant: primary, success, warning, danger, info`
- `dismissible: boolean`
- `disabled: boolean`

**Examples**

```html
<ui-chip>Design</ui-chip>
```

```html
<ui-chip variant="success">Published</ui-chip>
```

```html
<ui-chip variant="primary" dismissible aria-label="Remove Design filter">Design</ui-chip>
```

## `<ui-chip-group>`

Wraps related chips with an optional accessible group label.

**Attributes**

- `label: Accessible name for the chip group.`

**Examples**

```html
<ui-chip-group label="Applied filters"><ui-chip variant="primary">Design</ui-chip><ui-chip variant="info">Assigned to me</ui-chip></ui-chip-group>
```

```html
<ui-chip-group label="Statuses"><ui-chip variant="success">Published</ui-chip><ui-chip variant="warning">Review</ui-chip><ui-chip variant="danger">Blocked</ui-chip></ui-chip-group>
```

## `<ui-cluster>`

Arranges wrapping content in a cluster.

**Attributes**

- `gap: Spacing preset.`
- `between: Distribute items using space-between.`
- `horizontal: Lay out content horizontally.`
- `end: Align content to the end.`
- `nowrap: Prevent wrapping.`

**Modifiers**

- `gap: xs, sm, lg`
- `between: boolean`
- `horizontal: boolean`
- `end: boolean`
- `nowrap: boolean`

**Examples**

```html
<ui-cluster><ui-badge>One</ui-badge><ui-badge>Two</ui-badge></ui-cluster>
```

```html
<ui-cluster between><span>Start</span><span>End</span></ui-cluster>
```

## `<ui-confirm-modal>`

Confirmation dialog with built-in cancel and confirm actions. `show()` and
`confirm()` resolve to `true` when confirmed and `false` when cancelled or
dismissed. Inherits the heading, size, and dismissal options from `ui-modal`.

**Attributes**

- `confirm-label: Text shown on the confirm action.`
- `cancel-label: Text shown on the cancel action.`
- `confirm-variant: Button variant for the confirm action.`

**Methods**

- `show()` — Open the dialog and return a promise resolved with the confirmation result.
- `confirm()` — Open the dialog and return a promise resolving to true when confirmed, otherwise false.
- `close(result, reason)` — Close the dialog, resolving its show promise with the result.
- `hide(result, reason)` — Close the dialog; alias for close().
- `toggle()` — Open or close the dialog.

**Examples**

```html
<ui-confirm-modal id="delete-confirm" heading="Delete project?" confirm-label="Delete" confirm-variant="danger">This action cannot be undone.</ui-confirm-modal>
```

```html
<ui-button id="delete-project">Delete</ui-button><ui-confirm-modal id="delete-confirm" heading="Delete item?">Continue?</ui-confirm-modal><script>deleteProject.addEventListener("click", async () => { if (await deleteConfirm.confirm()) deleteProject.textContent = "Confirmed" })</script>
```

## `<ui-container>`

Centers content in a width-constrained container.

**Attributes**

- `size: Maximum width preset.`

**Modifiers**

- `size: sm, md, lg, xl, full`

**Examples**

```html
<ui-container><p>Page content</p></ui-container>
```

```html
<ui-container size="sm"><p>Narrow content</p></ui-container>
```

## `<ui-data-grid>`

Displays records in the existing responsive grid and card components. Load
records with `load(items)`, append incoming records with `push(...items)`,
or set `items`; `renderItem` is also configurable as a JavaScript property.

**Attributes**

- `cols: Number of grid columns.`
- `empty-text: Message shown when there are no records.`

**Modifiers**

- `cols: 2, 3, 4, 6, 12`

**Methods**

- `load(items)` — Replace all records and emit ui-data-load.
- `push(...items)` — Append records, emit ui-data-update, and return the new item count.

**Examples**

```html
<ui-data-grid id="products" cols="3"></ui-data-grid><script>products.load([{name: "Notebook", description: "Hardcover, 160 pages", category: "Stationery"}, {name: "Pen set", description: "Fine-tip, assorted colors", category: "Writing"}])</script>
```

```html
<ui-data-grid id="products" cols="2"></ui-data-grid><script>products.items = [{name: "Notebook", category: "Stationery"}, {name: "Pen set", category: "Writing"}]; products.renderItem = product => Object.assign(document.createElement("ui-badge"), {textContent: product.category})</script>
```

## `<ui-data-list>`

Renders records as reusable list items. Load records with `load(items)`,
append incoming records with `push(...items)`, or set `items`; optionally
customize rendering with the `renderItem` property.
The renderer may return content or a complete `<ui-list-item>`.

**Attributes**

- `empty-text: Message shown when there are no records.`

**Methods**

- `load(items)` — Replace all records and emit ui-data-load.
- `push(...items)` — Append records, emit ui-data-update, and return the new item count.

**Examples**

```html
<ui-data-list id="people"></ui-data-list><script>people.load([{name: "Ada", description: "Engineer"}])</script>
```

```html
<ui-data-list id="people"></ui-data-list><script>people.items = [{name: "Ada Lovelace", role: "Engineer"}, {name: "Grace Hopper", role: "Admiral"}]; people.renderItem = person => Object.assign(document.createElement("ui-badge"), {textContent: person.role})</script>
```

## `<ui-data-table>`

Displays in-memory records with searching, sorting, and pagination.
Call `load(items)` or assign the `items` property with an array; use
`push(...items)` to append incoming records. Set `columns` as a JavaScript
property to configure `{ key, label, sortable }` columns. Emits
`ui-data-load` when records are loaded and `ui-data-update` when records
are appended.

**Attributes**

- `page-size: Number of records shown per page.`

**Methods**

- `load(items)` — Replace all records and emit ui-data-load.
- `push(...items)` — Append records, emit ui-data-update, and return the new item count.

**Examples**

```html
<ui-data-table id="users" page-size="20"></ui-data-table><script>users.load([{name: "Ada Lovelace", email: "ada@example.com"}, {name: "Grace Hopper", email: "grace@example.com"}])</script>
```

```html
<ui-data-table id="users"></ui-data-table><script>users.columns = [{key: "name", label: "Name"}, {key: "email", label: "Email"}]; users.load([{name: "Ada Lovelace", email: "ada@example.com"}, {name: "Grace Hopper", email: "grace@example.com"}])</script>
```

## `<ui-details>`

Disclosure panel backed by native details behavior.

**Attributes**

- `open: Start expanded; reflects the expanded state.`
- `heading: Summary heading.`
- `subheading: Secondary summary text.`
- `group: Close other open details with the same group.`

**Methods**

- `toggle()` — Toggle the expanded state.

**Examples**

```html
<ui-details heading="More information">Additional content</ui-details>
```

```html
<ui-details heading="Advanced" subheading="Optional settings" open>Settings</ui-details>
```

## `<ui-divider>`

Configurable horizontal rule or vertical separator with optional label.

**Attributes**

- `orientation: Separator direction (horizontal or vertical).`
- `label: Optional text displayed in the separator and used as its accessible name.`
- `aria-label: Accessible name when the divider has no visible label.`
- `label-position: Position the label at the start, center, or end.`
- `variant: Border color treatment.`
- `weight: Rule thickness.`
- `pattern: Rule pattern (solid, dashed, or dotted).`
- `spacing: Space around the divider.`
- `inset: Inset the divider from its container edge.`
- `decorative: Hide the divider from assistive technology.`

**Modifiers**

- `orientation: horizontal, vertical`
- `label-position: start, center, end`
- `variant: muted, default, strong, primary`
- `weight: thin, regular, thick`
- `spacing: none, sm, md, lg`
- `inset: boolean`
- `decorative: boolean`

**Examples**

```html
<ui-divider></ui-divider>
```

```html
<ui-divider label="Section" label-position="start" variant="strong" weight="thick" spacing="lg" inset></ui-divider>
```

```html
<ui-divider orientation="vertical" label="or" variant="primary" label-position="center"></ui-divider>
```

```html
<ui-divider orientation="vertical" weight="thick" spacing="sm" decorative></ui-divider>
```

## `<ui-empty-state>`

Placeholder for an empty view, with optional action content.

**Attributes**

- `heading: Empty state title.`
- `description: Supporting explanation.`
- `icon: Font Awesome icon name.`

**Examples**

```html
<ui-empty-state heading="No projects" description="Create one to get started."></ui-empty-state>
```

```html
<ui-empty-state heading="No results" icon="magnifying-glass"><ui-button slot="action">Clear filters</ui-button></ui-empty-state>
```

## `<ui-field>`

Adds a shared label, hint, and validation message to one or more form controls.

**Attributes**

- `hint: Additional help text.`
- `error: Validation message and invalid state.`
- `required: Mark the field control as required.`
- `disabled: Disable the field control.`

**Examples**

```html
<ui-field hint="We will never share your address."><ui-input label="email" name="email" type="email"></ui-input></ui-field>
```

```html
<ui-field error="Enter at least 3 characters."><ui-input label="Display name" name="display-name"></ui-input></ui-field>
```

```html
<ui-container size="sm">
  <ui-card>
    <ui-card-header><h1>Account settings</h1><p>Update your profile details.</p></ui-card-header>
    <ui-card-body>
      <form>
        <ui-stack>
          <ui-field hint="Use an address you can access.">
            <ui-input label="Email" name="email" type="email" autocomplete="email" required></ui-input>
          </ui-field>
          <ui-field>
            <ui-input label="Display name" name="display-name" autocomplete="name" required></ui-input>
          </ui-field>
          <ui-cluster end>
            <ui-button type="submit">Save changes</ui-button>
          </ui-cluster>
        </ui-stack>
      </form>
    </ui-card-body>
  </ui-card>
</ui-container>
```

## `<ui-grid>`

Displays children in a column grid.

**Attributes**

- `cols: Number of grid columns.`
- `gap: Spacing preset.`

**Modifiers**

- `cols: 2, 3, 4, 6, 12`
- `gap: sm, lg`

**Examples**

```html
<ui-grid cols="2"><div>One</div><div>Two</div></ui-grid>
```

```html
<ui-grid cols="3" gap="lg"><div>A</div><div>B</div><div>C</div></ui-grid>
```

```html
<ui-grid cols="3" gap="lg">
  <ui-card><ui-card-body><ui-stat label="Active users" value="1,284" change="+12% this month" trend="up"></ui-stat></ui-card-body></ui-card>
  <ui-card><ui-card-body><ui-stat label="Projects" value="24"></ui-stat></ui-card-body></ui-card>
  <ui-card><ui-card-body><ui-stat label="Availability" value="99.9%"></ui-stat></ui-card-body></ui-card>
</ui-grid>
```

## `<ui-grid-col>`

Grid item that can span multiple columns.

**Attributes**

- `span: Number of grid columns to span.`

**Modifiers**

- `span: 2, 3, 4, 6, 12`

**Examples**

```html
<ui-grid cols="2"><ui-grid-col span="2">Full width</ui-grid-col></ui-grid>
```

```html
<ui-grid cols="3"><ui-grid-col span="2">Wide</ui-grid-col><ui-grid-col>Narrow</ui-grid-col></ui-grid>
```

## `<ui-header>`

Renders slotted content as a semantic heading.

**Attributes**

- `level: Heading level from 1 to 6.`
- `size: Visual size modifier.`
- `muted: Use muted text color.`

**Examples**

```html
<ui-header level="1">Page title</ui-header>
```

```html
<ui-header level="3" size="xl" muted>Section title</ui-header>
```

## `<ui-icon>`

Displays a Font Awesome icon.

**Attributes**

- `name: Icon name without its prefix.`
- `icon-style: Icon style such as solid or regular.`
- `label: Accessible name; omit for decorative icons.`

**Examples**

```html
<ui-icon name="check" label="Completed"></ui-icon>
```

```html
<ui-icon name="star" icon-style="regular"></ui-icon>
```

## `<ui-input>`

Labeled native input with form integration.

**Attributes**

- `type: Native input type.`
- `value: Current value.`
- `checked: Checked state for checkbox and radio inputs.`
- `placeholder: Placeholder text.`
- `name: Form field name.`
- `label: Visible label.`
- `required: Mark the field as required.`
- `readonly: Make the field read-only.`
- `disabled: Disable the field.`
- `primary: Emphasize the label.`
- `min: Minimum numeric or date value.`
- `max: Maximum numeric or date value.`
- `step: Step interval for numeric inputs.`
- `pattern: Regular expression constraint.`
- `minlength: Minimum text length.`
- `maxlength: Maximum text length.`
- `autocomplete: Browser autocomplete hint.`
- `inputmode: Virtual keyboard hint.`
- `accept: Accepted file types.`
- `multiple: Allow multiple selected files.`
- `list: ID of a datalist.`
- `size: Native input display size.`
- `src: Image URL for image-type inputs.`
- `alt: Alternative text for image-type inputs.`

**Methods**

- `checkValidity()` — Return whether the underlying input satisfies its constraints.
- `reportValidity()` — Check constraints and display the browser's validation message when invalid.
- `setCustomValidity(message)` — Set a custom validation message on the underlying input.
- `focus(options)` — Focus the underlying input.
- `select()` — Select the input text when supported by its type.
- `reset()` — Restore the value captured when the element initialized.

**Examples**

```html
<ui-input label="Email" type="email" name="email"></ui-input>
```

```html
<ui-input label="Remember me" type="checkbox" checked></ui-input>
```

## `<ui-kbd>`

Formats a keyboard shortcut as key labels.

**Attributes**

- `keys: Shortcut notation such as mod+k.`

**Examples**

```html
<ui-kbd keys="mod+k"></ui-kbd>
```

```html
<ui-kbd keys="shift+/"></ui-kbd>
```

## `<ui-list-item>`

Reusable list entry with leading, content, trailing, and actions regions.
Put child elements in a region with `slot="leading"`, `slot="content"`,
`slot="trailing"`, or `slot="actions"`.

**Attributes**

- `selected: Mark the entry as selected.`

**Modifiers**

- `selected: boolean`

**Examples**

```html
<ui-list-item><ui-avatar slot="leading" name="Ada"></ui-avatar><span slot="content">Ada Lovelace</span><ui-button slot="actions">Open</ui-button></ui-list-item>
```

```html
<ui-list-item selected><span slot="content">Current record</span><span slot="trailing">Today</span></ui-list-item>
```

## `<ui-main>`

Main page area within an application shell.

**Examples**

```html
<ui-shell><ui-main><h1>Dashboard</h1></ui-main></ui-shell>
```

```html
<ui-main><ui-container><p>Page content</p></ui-container></ui-main>
```

## `<ui-master-slave>`

Displays selectable records in a master panel and a callback-rendered slave
panel. Load options with `load(items)` and set the `onSelect` callback,
which receives the selected item, slave view element, and item index.
@method load(items): Replace all options, clear the selection, and return this element.
@method select(index): Select an option by its zero-based index and return the selected item.

**Examples**

```html
<ui-master-slave id="editor"></ui-master-slave><script>editor.load([{name: "Alpha", description: "First item"}, {name: "Beta", description: "Second item"}]); editor.onSelect = (record, view) => { view.textContent = record.description }</script>
```

```html
<ui-master-slave id="editor"></ui-master-slave><script>editor.renderItem = record => record.name; editor.load([{name: "Alpha", description: "First item"}, {name: "Beta", description: "Second item"}]); editor.onSelect = (record, view) => { view.textContent = record.description }</script>
```

## `<ui-meter>`

Shows a scalar measurement on a native meter scale.

**Attributes**

- `label: Accessible name and optional visible label.`
- `value: Current measured value.`
- `min: Minimum scale value.`
- `max: Maximum scale value.`
- `low: Threshold for a low range.`
- `high: Threshold for a high range.`
- `optimum: Preferred value on the scale.`
- `show-value: Display the current value beside the meter.`

**Examples**

```html
<ui-meter label="Disk usage" value="68" max="100"></ui-meter>
```

```html
<ui-meter label="Battery" value="18" max="100" low="20" high="80" optimum="100" show-value></ui-meter>
```

## `<ui-modal>`

Dialog overlay with promise-based show and close methods.

**Attributes**

- `open: Open or close the dialog.`
- `heading: Dialog heading.`
- `size: Dialog size.`
- `dismissible: Allow Escape and backdrop dismissal.`
- `modal: Use modal dialog presentation unless set to false.`

**Methods**

- `show()` — Open the dialog and return a promise resolved with the close result.
- `close(result, reason)` — Close the dialog, resolving its show promise with the result.
- `hide(result, reason)` — Close the dialog; alias for close().
- `toggle()` — Open or close the dialog.

**Examples**

```html
<ui-modal id="confirm" heading="Confirm">Continue?</ui-modal>
```

```html
<ui-modal id="info" heading="Information" size="sm"><p>Details</p></ui-modal>
```

## `<ui-nav>`

Navigation list container.

**Examples**

```html
<ui-nav><ui-nav-item href="/">Home</ui-nav-item></ui-nav>
```

```html
<ui-nav><ui-nav-section>Projects</ui-nav-section><ui-nav-item href="/projects">All projects</ui-nav-item></ui-nav>
```

## `<ui-nav-item>`

Navigation link with optional icon and active matching.

**Attributes**

- `href: Link target.`
- `icon: Font Awesome icon name shown beside the link label; the label fades and the icon centers when the parent shell is collapsed.`
- `match: Set to exact or prefix to match the current path.`

**Examples**

```html
<ui-nav><ui-nav-item href="/" icon="house">Home</ui-nav-item></ui-nav>
```

```html
<ui-shell collapsed><ui-sidebar><ui-sidebar-body><ui-nav><ui-nav-item href="/projects" icon="folder">Projects</ui-nav-item></ui-nav></ui-sidebar-body></ui-sidebar><ui-main>Content</ui-main></ui-shell>
```

## `<ui-nav-section>`

Label for a group of navigation items.

**Examples**

```html
<ui-nav><ui-nav-section>Workspace</ui-nav-section><ui-nav-item href="/">Home</ui-nav-item></ui-nav>
```

```html
<ui-nav><ui-nav-section>Settings</ui-nav-section><ui-nav-item href="/settings">Preferences</ui-nav-item></ui-nav>
```

## `<ui-navbar-link>`

Styled link for use in a navigation bar.

**Attributes**

- `href: Link target.`
- `data-icon: Icon name.`

**Examples**

```html
<ui-navbar-link href="/">Home</ui-navbar-link>
```

```html
<ui-navbar-link href="/settings" data-icon="gear">Settings</ui-navbar-link>
```

## `<ui-option>`

Declares an option for a select component.

**Attributes**

- `value: Submitted option value; defaults to its text.`
- `disabled: Prevent selecting this option.`
- `selected: Mark this option as initially selected.`

**Examples**

```html
<ui-select label="Color"><ui-option value="blue">Blue</ui-option></ui-select>
```

```html
<ui-select label="Color"><ui-option value="gray" disabled>Gray</ui-option></ui-select>
```

## `<ui-option-group>`

Groups options under a visible label.

**Attributes**

- `label: Group heading.`

**Examples**

```html
<ui-select label="Letters"><ui-option-group label="A"><ui-option value="a">Alpha</ui-option></ui-option-group></ui-select>
```

```html
<ui-select label="Numbers"><ui-option-group label="Digits"><ui-option value="1">One</ui-option></ui-option-group></ui-select>
```

## `<ui-option-meta>`

Adds secondary text to an option; it is excluded from filtering and selected labels.

**Examples**

```html
<ui-option value="nl">Netherlands<ui-option-meta>EU</ui-option-meta></ui-option>
```

```html
<ui-option value="us">United States<ui-option-meta>North America</ui-option-meta></ui-option>
```

## `<ui-pagination>`

Renders page controls for a paginated view.

**Attributes**

- `page: Current page (one-based).`
- `pages: Total number of pages.`

**Examples**

```html
<ui-pagination page="3" pages="12"></ui-pagination>
```

```html
<ui-pagination pages="3"></ui-pagination>
```

## `<ui-progress>`

Shows determinate or indeterminate progress.

**Attributes**

- `value: Current progress value.`
- `max: Maximum progress value.`
- `indeterminate: Show progress without a known value.`
- `size: Progress bar size.`

**Modifiers**

- `indeterminate: boolean`
- `size: sm, lg`

**Examples**

```html
<ui-progress value="40"></ui-progress>
```

```html
<ui-progress indeterminate></ui-progress>
```

## `<ui-radio>`

Labeled radio button that participates in native same-name radio groups.

**Attributes**

- `name: Radio group name.`
- `value: Submitted value when selected.`
- `label: Visible label.`
- `aria-label: Accessible label when no visible label is provided.`
- `checked: Initial and current selected state.`
- `required: Require a selection in the radio group.`
- `disabled: Disable the radio button.`

**Methods**

- `checkValidity()` — Return whether the underlying radio satisfies its constraints.
- `reportValidity()` — Check constraints and display the browser's validation message when invalid.
- `setCustomValidity(message)` — Set a custom validation message on the underlying radio.
- `focus(options)` — Focus the underlying radio.
- `reset()` — Restore the checked and value state captured when the element initialized.

**Examples**

```html
<ui-radio label="Email" name="contact" value="email"></ui-radio>
```

```html
<ui-radio label="Phone" name="contact" value="phone" checked></ui-radio>
```

## `<ui-radio-group>`

Groups mutually exclusive radio choices under a shared legend and name.

**Attributes**

- `label: Accessible group legend.`
- `name: Shared radio group name.`
- `required: Require a choice in the group.`
- `disabled: Disable all choices in the group.`

**Examples**

```html
<ui-radio-group label="Contact preference" name="contact" required><ui-radio label="Email" value="email"></ui-radio><ui-radio label="Phone" value="phone"></ui-radio></ui-radio-group>
```

```html
<ui-radio-group label="Plan" name="plan"><ui-radio label="Monthly" value="monthly" checked></ui-radio><ui-radio label="Annual" value="annual"></ui-radio></ui-radio-group>
```

## `<ui-rating>`

Selects a numeric rating using an accessible native radio group.

**Attributes**

- `label: Accessible rating group label.`
- `name: Form field name.`
- `value: Selected rating.`
- `max: Number of rating choices, from 1 to 10.`
- `required: Require a rating.`
- `disabled: Disable rating changes.`

**Methods**

- `checkValidity()` — Return whether the rating satisfies its constraints.
- `reportValidity()` — Check constraints and display the browser's validation message when invalid.
- `setCustomValidity(message)` — Set a custom validation message on the rating control.
- `focus(options)` — Focus the underlying rating control.
- `reset()` — Restore the value captured when the element initialized.

**Examples**

```html
<ui-rating label="Product rating" name="rating"></ui-rating>
```

```html
<ui-rating label="Accessibility" name="accessibility" value="4" max="5" required></ui-rating>
```

## `<ui-select>`

Searchable (combobox), native, or inline select.
Value is order-independent with respect to `options`.

Combobox mode renders: label > p + div.ui-select-search > input + hidden input + div[popover].ui-select__options
The list is a manual popover (top layer), so it is never clipped by modals/overflow containers.

**Attributes**

- `mode: Select mode: combobox (default), native, or inline.`
- `value: Selected option value.`
- `name: Form field name.`
- `label: Visible label.`
- `placeholder: Input or native select placeholder.`
- `empty-text: Text shown when there are no matching options.`
- `inline: Keep the option list visible.`
- `numbered: Show option numbering.`
- `hotkeys: Enable digit-key option selection.`
- `filter-text: Current search query.`
- `multiple: Reserved; multiple selection is not supported.`
- `required: Require a selected option.`
- `readonly: Prevent editing the selection.`
- `disabled: Disable the control.`
- `primary: Emphasize the label.`

**Methods**

- `checkValidity()` — Return whether the underlying select control satisfies its constraints.
- `reportValidity()` — Check constraints and display the browser's validation message when invalid.
- `setCustomValidity(message)` — Set a custom validation message on the underlying control.
- `focus(options)` — Focus the underlying select control.
- `reset()` — Restore the value captured when the element initialized.
- `addOption(option, index)` — Insert an option at the given index.
- `addOptions(options)` — Append options from an array.
- `removeOption(value)` — Remove the option with the matching value.
- `updateOption(value, patch)` — Update the matching option with the supplied fields.
- `clearOptions()` — Remove all configured options.
- `getOption(value)` — Return the configured option with the matching value, if any.
- `clear()` — Clear the current selection and search query.

**Examples**

```html
<ui-select label="Country" name="country"><ui-option value="nl">Netherlands</ui-option><ui-option value="be">Belgium</ui-option></ui-select>
```

```html
<ui-select label="Status" mode="native" value="open"><ui-option value="open">Open</ui-option><ui-option value="closed">Closed</ui-option></ui-select>
```

## `<ui-shell>`

Application layout with top bar, sidebar, and page content.

**Attributes**

- `collapsed: Collapse the sidebar.`
- `persist: Remember the collapsed state in local storage.`

**Modifiers**

- `collapsed: boolean`

**Methods**

- `toggle()` — Toggle the sidebar's collapsed state.
- `openSidebar()` — Expand the sidebar.
- `closeSidebar()` — Collapse the sidebar.

**Examples**

```html
<ui-shell><ui-topbar>App</ui-topbar><ui-sidebar>Menu</ui-sidebar><ui-main>Content</ui-main></ui-shell>
```

```html
<ui-shell collapsed><ui-sidebar>Menu</ui-sidebar><ui-main>Content</ui-main></ui-shell>
```

```html
<ui-shell>
  <ui-topbar>
    <ui-topbar-left><strong>Northstar</strong></ui-topbar-left>
    <ui-topbar-middle><ui-input type="search" label="Search" placeholder="Search projects"></ui-input></ui-topbar-middle>
    <ui-topbar-right><ui-button>New project</ui-button></ui-topbar-right>
  </ui-topbar>
  <ui-sidebar>
    <ui-sidebar-header><ui-icon name="layer-group"></ui-icon><span class="ui-sidebar__brand-name">Northstar</span></ui-sidebar-header>
    <ui-sidebar-body>
      <ui-nav>
        <ui-nav-section>Workspace</ui-nav-section>
        <ui-nav-item href="/overview" icon="house" match="exact">Overview</ui-nav-item>
        <ui-nav-item href="/projects" icon="folder" match="prefix">Projects</ui-nav-item>
        <ui-nav-item href="/settings" icon="gear">Settings</ui-nav-item>
      </ui-nav>
    </ui-sidebar-body>
  </ui-sidebar>
  <ui-main>
    <ui-container>
      <ui-stack gap="lg">
        <header><h1>Overview</h1><p>Your workspace at a glance.</p></header>
        <ui-stat-group label="Workspace metrics" cols="3">
          <ui-stat label="Active users" value="1,284" change="+12%" trend="up"></ui-stat>
          <ui-stat label="Open projects" value="24"></ui-stat>
          <ui-stat label="Availability" value="99.9%"></ui-stat>
        </ui-stat-group>
        <ui-card><ui-card-header>Recent activity</ui-card-header><ui-card-body><p>Activity content goes here.</p></ui-card-body></ui-card>
      </ui-stack>
    </ui-container>
  </ui-main>
</ui-shell>
```

## `<ui-sidebar>`

Sidebar container in an application shell.

**Examples**

```html
<ui-shell><ui-sidebar>Navigation</ui-sidebar></ui-shell>
```

```html
<ui-sidebar><ui-sidebar-header>Menu</ui-sidebar-header><ui-sidebar-body>Links</ui-sidebar-body></ui-sidebar>
```

## `<ui-sidebar-body>`

Main content section of a sidebar.

**Examples**

```html
<ui-sidebar><ui-sidebar-body><ui-nav>Links</ui-nav></ui-sidebar-body></ui-sidebar>
```

```html
<ui-sidebar><ui-sidebar-body>Scrollable navigation</ui-sidebar-body></ui-sidebar>
```

## `<ui-sidebar-footer>`

Footer section of a sidebar.

**Examples**

```html
<ui-sidebar><ui-sidebar-footer>Account</ui-sidebar-footer></ui-sidebar>
```

```html
<ui-sidebar><ui-sidebar-footer><ui-button>Sign out</ui-button></ui-sidebar-footer></ui-sidebar>
```

## `<ui-sidebar-header>`

Header section of a sidebar.

**Examples**

```html
<ui-sidebar><ui-sidebar-header>Navigation</ui-sidebar-header></ui-sidebar>
```

```html
<ui-sidebar><ui-sidebar-header>Workspace</ui-sidebar-header></ui-sidebar>
```

## `<ui-skeleton>`

Displays a loading placeholder.

**Attributes**

- `width: Placeholder width.`
- `height: Placeholder height.`
- `circle: Render a circular placeholder.`

**Modifiers**

- `circle: boolean`

**Examples**

```html
<ui-skeleton width="12rem"></ui-skeleton>
```

```html
<ui-skeleton circle width="3rem" height="3rem"></ui-skeleton>
```

## `<ui-spinner>`

Indicates that an operation is loading.

**Attributes**

- `size: Spinner size.`
- `inverse: Use a light spinner on dark surfaces.`

**Modifiers**

- `size: sm, md, lg`
- `inverse: boolean`

**Examples**

```html
<ui-spinner></ui-spinner>
```

```html
<ui-spinner size="lg" inverse></ui-spinner>
```

## `<ui-split-pane>`

Provides two resizable content panes.

**Attributes**

- `value: Initial split percentage for the first pane.`
- `vertical: Stack panes vertically.`

**Modifiers**

- `vertical: boolean`

**Methods**

- `get()` — Return the current split percentage.
- `set(percent, emit)` — Set the first pane percentage, clamped from 10 to 90; pass true to emit ui-resize.
- `reset()` — Restore the initial split percentage and emit ui-resize.

**Examples**

```html
<ui-split-pane><div>Left</div><div>Right</div></ui-split-pane>
```

```html
<ui-split-pane vertical value="30"><div>Top</div><div>Bottom</div></ui-split-pane>
```

## `<ui-stack>`

Arranges children vertically with a configurable gap.

**Attributes**

- `gap: Spacing preset.`

**Modifiers**

- `gap: xs, sm, lg, xl`

**Examples**

```html
<ui-stack><p>First</p><p>Second</p></ui-stack>
```

```html
<ui-stack gap="lg"><p>Separated</p><p>Items</p></ui-stack>
```

## `<ui-stat>`

Presents a labeled metric with optional units, a trend, and supporting text.

**Attributes**

- `label: Metric name.`
- `value: Main metric value.`
- `prefix: Text displayed before the value.`
- `suffix: Text displayed after the value.`
- `change: Supporting change text.`
- `trend: Direction used to color the change text (up, down, neutral).`
- `detail: Secondary context shown below the metric.`
- `size: Metric value size.`

**Modifiers**

- `size: sm, lg`
- `trend: up, down, neutral`

**Examples**

```html
<ui-stat label="Active users" value="1,284" change="+12% this month" trend="up"></ui-stat>
```

```html
<ui-stat label="Open issues" value="24" change="3 fewer this week" trend="down"></ui-stat>
```

```html
<ui-stat label="Monthly revenue" prefix="$" value="48,250" suffix="USD" detail="Compared with last month" size="lg"></ui-stat>
```

## `<ui-stat-group>`

Lays out related statistics as a responsive, labeled group.

**Attributes**

- `label: Accessible name and optional visible heading.`
- `description: Supporting text below the group label.`
- `cols: Preferred number of columns from 1 to 4.`
- `bordered: Give each metric its own border.`

**Modifiers**

- `cols: 1, 2, 3, 4`
- `bordered: boolean`

**Examples**

```html
<ui-stat-group label="Workspace overview" cols="3"><ui-stat label="Active users" value="128"></ui-stat><ui-stat label="Projects" value="24"></ui-stat><ui-stat label="Availability" value="99.9%"></ui-stat></ui-stat-group>
```

```html
<ui-stat-group label="Quarterly results" description="Compared with the previous quarter" cols="2" bordered><ui-stat label="Revenue" prefix="$" value="48,250" trend="up" change="+12%"></ui-stat><ui-stat label="Expenses" prefix="$" value="21,600" trend="down" change="−4%"></ui-stat></ui-stat-group>
```

## `<ui-stat-sparkline>`

Renders a compact accessible trend line from numeric values.

**Attributes**

- `label: Accessible description of the trend.`
- `values: Comma-separated numeric values.`
- `variant: Line color treatment.`
- `fill: Fill the area below the line.`

**Modifiers**

- `variant: primary, success, warning, danger`
- `fill: boolean`

**Examples**

```html
<ui-stat-sparkline label="Weekly visitors" values="12,18,14,24,22,31,38"></ui-stat-sparkline>
```

```html
<ui-stat-sparkline label="Weekly signups" values="42,38,34,29,25,20,16" variant="danger" fill></ui-stat-sparkline>
```

## `<ui-switch>`

Toggle switch backed by a native checkbox.

**Attributes**

- `checked: Initial and current checked state.`
- `name: Form field name.`
- `value: Submitted value when switched on.`
- `label: Visible label.`
- `required: Mark the field as required.`
- `readonly: Make the field read-only.`
- `disabled: Disable the switch.`
- `primary: Emphasize the label.`

**Methods**

- `checkValidity()` — Return whether the underlying checkbox satisfies its constraints.
- `reportValidity()` — Check constraints and display the browser's validation message when invalid.
- `setCustomValidity(message)` — Set a custom validation message on the underlying checkbox.
- `focus(options)` — Focus the underlying checkbox.
- `toggle()` — Toggle the checked state.
- `reset()` — Restore the checked state captured when the element initialized.

**Examples**

```html
<ui-switch label="Notifications" name="notifications"></ui-switch>
```

```html
<ui-switch label="Enabled" checked value="yes"></ui-switch>
```

## `<ui-tab>`

Tab trigger used inside ui-tabs.

**Attributes**

- `value: Value matched to a tab panel.`
- `disabled: Prevent selecting this tab.`

**Examples**

```html
<ui-tabs><ui-tab value="overview">Overview</ui-tab><ui-tab-panel value="overview">Overview content</ui-tab-panel></ui-tabs>
```

```html
<ui-tabs><ui-tab value="settings" disabled>Settings</ui-tab></ui-tabs>
```

## `<ui-tab-panel>`

Content panel matched to a ui-tab by value.

**Attributes**

- `value: Value of its matching ui-tab.`

**Examples**

```html
<ui-tabs><ui-tab value="one">One</ui-tab><ui-tab-panel value="one">First panel</ui-tab-panel></ui-tabs>
```

```html
<ui-tabs><ui-tab value="two">Two</ui-tab><ui-tab-panel value="two"><p>Rich content</p></ui-tab-panel></ui-tabs>
```

## `<ui-table>`

Adds visual styling to a native table.

**Attributes**

- `striped: Add alternating row backgrounds.`
- `bordered: Add cell borders.`
- `size: Table size.`

**Modifiers**

- `striped: boolean`
- `bordered: boolean`
- `size: sm`

**Examples**

```html
<ui-table striped><table><tr><th>Name</th><th>Age</th></tr><tr><td>Ada</td><td>30</td></tr></table></ui-table>
```

```html
<ui-table bordered size="sm"><table><tr><td>Compact</td></tr></table></ui-table>
```

## `<ui-table-wrapper>`

Enables horizontal scrolling around a table.

**Examples**

```html
<ui-table-wrapper><ui-table><table><tr><td>Wide table</td></tr></table></ui-table></ui-table-wrapper>
```

```html
<ui-table-wrapper><table><tr><td>Scrollable content</td></tr></table></ui-table-wrapper>
```

## `<ui-tabs>`

Coordinates tab selection, keyboard navigation, and matching panels.

**Attributes**

- `value: Currently selected tab value.`

**Methods**

- `select(value, options)` — Select an enabled tab by value; set options.emit to true to emit ui-change.

**Examples**

```html
<ui-tabs value="overview"><ui-tab value="overview">Overview</ui-tab><ui-tab value="history">History</ui-tab><ui-tab-panel value="overview">Overview</ui-tab-panel><ui-tab-panel value="history">History</ui-tab-panel></ui-tabs>
```

```html
<ui-tabs><ui-tab value="one">One</ui-tab><ui-tab-panel value="one">First panel</ui-tab-panel></ui-tabs>
```

## `<ui-textarea>`

Labeled multi-line text input with optional auto-sizing.

**Attributes**

- `name: Form field name.`
- `value: Current text.`
- `label: Visible label.`
- `rows: Visible row count.`
- `placeholder: Placeholder text.`
- `maxlength: Maximum character count.`
- `autosize: Grow to fit content.`
- `required: Mark the field as required.`
- `readonly: Make the field read-only.`
- `disabled: Disable the field.`
- `primary: Emphasize the label.`

**Methods**

- `checkValidity()` — Return whether the underlying textarea satisfies its constraints.
- `reportValidity()` — Check constraints and display the browser's validation message when invalid.
- `setCustomValidity(message)` — Set a custom validation message on the underlying textarea.
- `focus(options)` — Focus the underlying textarea.
- `select()` — Select the textarea's text.
- `reset()` — Restore the value captured when the element initialized.

**Examples**

```html
<ui-textarea label="Notes" name="notes" rows="4"></ui-textarea>
```

```html
<ui-textarea label="Details" autosize placeholder="Add details"></ui-textarea>
```

## `<ui-theme-toggle>`

Cycles between light, dark, and system themes.

**Examples**

```html
<ui-theme-toggle></ui-theme-toggle>
```

```html
<ui-cluster><span>Theme</span><ui-theme-toggle></ui-theme-toggle></ui-cluster>
```

## `<ui-timeline>`

Displays records as a chronological activity history. Records use `date`,
`title`, and `description` by default; load with `load(items)`, append
incoming records with `push(...items)`, or assign `items`. `renderItem` can
customize content.

**Attributes**

- `date-key: Record property containing the event date.`
- `empty-text: Message shown when there are no events.`
- `newest-first: Show the newest event first.`
- `horizontal: Lay out events from left to right.`

**Modifiers**

- `newest-first: boolean`
- `horizontal: boolean`

**Methods**

- `load(items)` — Replace all records and emit ui-data-load.
- `push(...items)` — Append records, emit ui-data-update, and return the new item count.

**Examples**

```html
<ui-timeline id="activity"></ui-timeline><script>activity.load([{date: "2025-01-01", title: "Created"}])</script>
```

```html
<ui-timeline id="activity" newest-first></ui-timeline><script>activity.items = [{date: "2025-01-03", title: "Released", description: "Version 2.0 shipped"}, {date: "2025-01-01", title: "Created", description: "Project started"}]; activity.renderItem = event => event.description</script>
```

## `<ui-toast-region>`

Region that displays and manages toast notifications.

**Attributes**

- `limit: Maximum number of visible toasts.`
- `placement: Screen corner for the toast region.`

**Methods**

- `showToast(message, options)` — Display a notification using optional type, duration, and action settings; return its id and dismiss function.

**Examples**

```html
<ui-toast-region></ui-toast-region>
```

```html
<ui-toast-region limit="2" placement="top-end"></ui-toast-region>
```

## `<ui-tooltip>`

Shows accessible tooltip content for an anchor element.

**Attributes**

- `for: ID of the anchor element.`
- `delay: Delay before showing, in milliseconds.`

**Examples**

```html
<ui-button id="help">Help</ui-button><ui-tooltip for="help">More information</ui-tooltip>
```

```html
<ui-button id="instant">Focus me</ui-button><ui-tooltip for="instant" delay="0">Instant help</ui-tooltip>
```

## `<ui-topbar>`

Top row container in an application shell.

**Examples**

```html
<ui-shell><ui-topbar>Application name</ui-topbar></ui-shell>
```

```html
<ui-topbar><ui-topbar-left>Brand</ui-topbar-left><ui-topbar-right>Actions</ui-topbar-right></ui-topbar>
```

## `<ui-topbar-left>`

Left section of a top bar.

**Examples**

```html
<ui-topbar><ui-topbar-left>Brand</ui-topbar-left></ui-topbar>
```

```html
<ui-topbar><ui-topbar-left>Home</ui-topbar-left></ui-topbar>
```

## `<ui-topbar-middle>`

Middle section of a top bar.

**Examples**

```html
<ui-topbar><ui-topbar-middle>Workspace</ui-topbar-middle></ui-topbar>
```

```html
<ui-topbar><ui-topbar-middle>Search</ui-topbar-middle></ui-topbar>
```

## `<ui-topbar-right>`

Right section of a top bar.

**Examples**

```html
<ui-topbar><ui-topbar-right>Account</ui-topbar-right></ui-topbar>
```

```html
<ui-topbar><ui-topbar-right><ui-button>Sign in</ui-button></ui-topbar-right></ui-topbar>
```
