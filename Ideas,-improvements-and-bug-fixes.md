## Bug fixes
- [ ] optimise HTML indentation issues in `MarkdownParser`
- [ ] improve the generated table of contents to handle with duplicate headings
  - the table of content's anchors will not match the auto-generated IDs on duplicate headings
  - the table of contents achors will increment, e.g. `#heading`, `#heading-1`, `#heading-2`
  - the auto-generated heading IDs will **not** increment, e.g. `id="heading"`, `id="heading"`, `id="heading"`


## Extensibility
- [ ] make it possible to extend Handlebars
  - e.g. registering custom helpers


## Features
- [ ] support inline shortcodes wrapping across lines
  - examples include:

    ```
    {{<shortcode key="value"
                 key="value"/>}}
    ```

    ```
    ...this will include using {{<shortcode key="value"
    key="value"/>}} to ensure that...
    ```
- [ ] support dynamic menu creation
  - i.e. specify a section as part of a menu via front-matter
- [ ] support menus having active states


## Quality-of-life
- [ ] add a file watcher to rebuild when content changes
- [ ] add a HTTP server to quickly preview content (benefits if done in tandem with file watcher)
  - [ ] add hot reloading


## Tests
- [ ] write tests for `utils/getPageTitle`