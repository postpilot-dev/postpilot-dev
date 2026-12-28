---
title: 'Changelog'
description: 'Stay updated with the latest features, improvements, and fixes for our PostPilot. Check out our changelog for version updates and enhancements!'
---
# Change log

Stay updated with the latest features, improvements, and fixes for our PostPilot. Check out our changelog for version updates and enhancements!

## 1.7.3 - Unreleased

### Features

- **Workspace Color Schemes:** Choose from 12 color schemes in Settings → Appearance to change action buttons, selections, and Inspector controls in both light and dark mode.
  - Sky is the default. Sapphire pairs blue actions with a muted teal Inspector.
  - The Cool light palette is now called Tinted. Its sidebar and panels follow your color scheme.

### Enhancements

- **Database Grid Scrolling:** Table Explorer and Database Client use less processing time when you scroll through large results.

- **Database Tree Ordering:** The sidebar sorts databases, schemas, tables, and collections by name.
  - Natural sorting: `table2` comes before `table10`.
  - PostgreSQL lists `public` first, followed by user schemas and then system schemas.
  - MySQL lists `information_schema`, `mysql`, `performance_schema`, and `sys` after user databases.

- **JSON Viewer Minimap:** Use the minimap to spot changes in Compare mode.
  - Toggle Minimap in JSON Viewer settings to show or hide it in raw data, JSON preview, and Compare mode.

- **Palette Previews:** Compare all four light palettes and three dark palettes side by side in Settings → Appearance.

- **Inspector Keyboard Controls:** Focus PATH and press Enter or Space to paste a query from the clipboard. Focus rings show which control is active.

- **Native Window Controls:** The license screen and workspace now use your system’s window controls on macOS and Linux.
  - On macOS, the red, yellow, and green buttons appear in the upper-left corner.
  - On Linux, your desktop environment controls the title bar and button layout.
  - macOS may still ask you to approve PostPilot in System Settings → Privacy & Security on first launch.

- **Table Explorer Tabs:** Double-click a table or MongoDB collection in the schema tree to keep its tab open while you preview others.

## 1.7.2 - 2026-12-23

### Features

- **Workspace Color Palettes:** Choose separate palettes for light and dark mode in Settings → Appearance.
  - Light mode offers Cool, Neutral, Warm, and White.
  - Dark mode offers Slate, Charcoal, and Warm.
  - Switching modes restores the palette you last chose for that mode.

### Enhancements

- **Collections Sidebar:** Click a collection or folder row to expand or collapse it.
  - Collection, folder, and kit rows share the same height, and kit icons align with sibling folder icons.
  - Open **Collection Settings** from the collection’s **…** menu.

- **Table Explorer Connection Use:** Opening or refreshing a MySQL or PostgreSQL table uses one database connection to load rows and edit metadata. Load More reuses the metadata already loaded.

- **Virtualized Tables** make large database results and table previews open and scroll more smoothly, and draft edits stay open when their rows scroll out of view.

- **Desktop Download Verification:** You can verify Windows, macOS, and Linux downloads with Minisign. The Windows installer ships without an Authenticode signature, so SmartScreen may show a warning. [Verify your download](https://github.com/postpilot-dev/postpilot-dev#verify-your-download).

### Fixes

- **Table Explorer Inline Editing:** Fixed an issue that could disable editing in MySQL and PostgreSQL tables with a usable key. If the app cannot verify edit metadata, rows still load in read-only mode.

- **Sequence Flow database steps** show the result grid as read-only. Edit those rows from the Database Client kit or Table Explorer.

## 1.7.1 - 2026-12-13

### Features

- **Prepared Database Query Variables:** MySQL and PostgreSQL database kits bind `{{variable}}` values as parameters.
  - A bound value cannot change the SQL.
  - A variable used as a table, column, or sort name is inserted as text. The editor marks it amber, and Run stays available.
  - Sent Query shows the template, the executed SQL, and the bound parameters.

- **Sequence Flow database steps** now support inline editing on desktop for single-table MySQL and PostgreSQL results with a usable primary or unique key.
  - Preview the SQL before applying staged edits.
  - Apply updates the rows shown in the step result.

### Enhancements

- **Collection Import Menu:** Postman and OpenAPI imports now open from one Import menu in the collections sidebar.

### Fixes

- **Database command results** now show success and the affected-row count after successful commands such as `CREATE DATABASE`, `CREATE SCHEMA`, and `UPDATE`.

## 1.7.0 - 2026-11-24

### Features

- **Desktop Database Table Editing:** Edit cells in MySQL and PostgreSQL Table Explorer results and direct, single-table query results with a usable primary or unique key. Stage changes across rows, preview the SQL, then save or discard them together. Read-only results explain why editing is unavailable.

### Enhancements

- **Database Table Paging:** Choose how many rows to load at a time in Table Explorer, then load more rows beside the page controls. Table Explorer and database query results now keep row counts and page controls together above the table.

- **Pending Work Review:** Closing tabs, switching workspaces, or quitting the desktop app now gives you a chance to apply or discard staged database changes and save unsaved kits before leaving. Temporary tabs with pending work stay open when you open another tab.

- **Database Result Row Numbers:** Table Explorer and database query results now show each loaded row's position in a read-only `#` column.

- **Precise Database Values:** Large integers, decimals, and floating-point values retain their original precision in MySQL and PostgreSQL results. JSON values distinguish a JSON `null` from a SQL `NULL` when editing.

- **Result Table Scrolling:** Database results and table previews scroll vertically and horizontally in one view, so the horizontal scrollbar and column header stay in view. The database `#` column stays pinned when you scroll sideways.

### Fixes

- **Table Explorer Filter Typing:** Typing in the Table Explorer filter on a large result no longer lags. Column suggestions stay aligned with the text cursor.

## 1.6.11 - 2026-09-26

### Enhancements

- **Environment Variable Tab Restore:** Open Environment Variable tabs now reopen with the rest of your workspace after restarting the desktop app or switching workspaces.

## 1.6.10 - 2026-09-10

### Fixes

- **Flow Step Query Preview:** Editing a JSONPath query after running an HTTP flow step now immediately shows the updated result, without changing the saved request.

## 1.6.9 - 2026-09-09

### Enhancements

- **DB Table Preview — Column Autocomplete:** The table preview filter bar now suggests column names (SQL) or field names (MongoDB) as you type. Tab or Enter inserts the highlighted name; with the list closed, Enter applies the filter.

## 1.6.8 - 2026-09-06

### Enhancements

- **Copy Resolved API URLs:** HTTP requests can now copy a browser-ready URL directly from the URL field, with environment variables and enabled query parameters applied—no request needs to be sent first.

- **JSON Viewer — Readable, Copyable Results:** Nested JSON results now follow your chosen indentation setting, preserve JSON escaping, and wrap long values when word wrap is enabled. Array indexes remain visible for navigation without being included when copying JSON.

- **Clearer Required Fields:** Save and import dialogs now mark required fields and keep actions disabled until required details are provided.

- **HTTP Response Tab Indicators:** Response tabs now show a body indicator and the number of returned headers for faster inspection.

- **In-App Update Actions:** Available desktop updates now show a header indicator and persistent notifications with direct download and install-and-restart actions.

## 1.6.7 - 2026-09-02

### Enhancements

- **First-Run Workspace Setup:** New desktop users can now choose to create a workspace or open an existing one. The setup flow explains that workspaces are local folders suitable for backup or Git, and previews the new folder path before creation.

- **License and Trial Guidance:** The welcome screen now explains the free trial and device privacy more clearly, confirms a successful trial with its expiry date, and gives actionable recovery options for license, network, rate-limit, and update problems.

- **Desktop Dialog Behavior:** Dialogs now leave the native window controls available while preventing changes to workspace controls in the header.

### Fixes

- **Close Confirmation Layering:** The close-confirmation dialog now remains visible and usable when another workspace dialog is already open.

## 1.6.6 - 2026-08-24

### Enhancements

- **Resizable Panel Handles:** Thin, icon, and hidden split separators now provide a larger, reliably mouseable drag area without adding extra space between panels.

### Fixes

- **HTTP Client — Custom Desktop Methods:** Desktop requests now support valid custom HTTP methods such as `PROPFIND`. Invalid method names show a clear request-configuration error instead of being reported as unsupported.

- **HTTP Client — Bodies on Any Method:** Request bodies now reach the server for `DELETE`, `OPTIONS`, and custom methods, including raw, URL-encoded, multipart, and binary bodies where supported.

- **HTTP Client — Empty Request Values:** Enabled headers, query parameters, and form fields now preserve intentional empty values, such as `?flag=`.

- **cURL Import Warnings:** cURL imports now present unsupported options as a clear, persistent warning list so you can review them before dismissing the notification.

## 1.6.5 - 2026-08-21

### Fixes

- **HTTP Client — Repeated Headers and Query Parameters:** Multiple response headers with the same name, such as `Set-Cookie`, are now all shown instead of only the last one. Desktop requests also preserve repeated request headers and query parameters such as `?name=a&name=b`.

## 1.6.4 - 2026-08-18

### Enhancements

- **WebSocket Message Composer:** Your current Text or JSON message is saved with the WebSocket kit. JSON messages also support `//` and `/* ... */` comments while composing; comments are removed automatically before sending, and the editor highlights JSON syntax issues as you type.

## 1.6.3 - 2026-08-14

### Features

- **WebSocket Client:** Create desktop WebSocket kits, connect to `ws://` or `wss://` endpoints, send text or JSON messages, and monitor sent, received, connected, closed, and error events in a live message log.

### Enhancements

- **Message and Result View Modes:** Use consistent segmented controls to switch WebSocket and SSE messages between Raw and Pretty formatting, message input between Text and JSON, and database results between Table and JSON views.

- **JSON Source Search — Clearer Matches:** Search results now highlight matching keys and values in the Data Inspector color, show more useful context for long values, and use a consistent **Go to location** action to jump to the source.

### Fixes

- **JSON Source Search — Large Object Values:** Search results now truncate large nested object and array values, keeping the JSON viewer responsive while still allowing users to load more or navigate to the full value.

## 1.6.2 - 2026-08-10

### Features

- **OpenAPI/Postman Import — Paste & Drag-and-Drop:** The import dialog now shows an always-visible, editable Monaco editor for the spec/collection content. Load content by choosing a file, pasting from the clipboard, dragging & dropping a file onto the editor, or typing/editing directly — no file path required.

- **DB Table Preview — Row Filter:** Enter a `WHERE` condition (SQL) or filter JSON (MongoDB) in the table preview's filter bar to narrow rows without opening a full query tab.

### Enhancements

- **DB Client — Cell Content Viewer:** Hover a cell and click the expand icon to open its full content (click/double-click stay free for native text selection). The panel shows the column name, highlights the selected cell, has a copy button, closes on Escape, and toggles JSON cells between Raw and Pretty formatting.

- **DB Table Preview — Cell Content Viewer:** Applies the same cell content viewer improvement.

- **DB Client — Column Type in Table Header:** Table view column headers now show the SQL column type (e.g. `varchar`, `int4`, `json`) beneath the column name, both in the query Table view and the schema tree's table preview.

- **JSON Source Search — Performance:** Search input is now debounced, and long matched values are shown as a truncated preview ("Load more" / "Go to location") instead of being rendered in full, fixing UI freezes on large JSON/XML data.

### Fixes

- **Collection Search — False Positive Matches:** Search no longer matches requests/folders whose name just happens to contain the query's letters in order somewhere across unrelated words (e.g. "person" no longer matches "post terminal soon"). Fuzzy matching (for abbreviations like "guid" → "Get User By Id") now requires letters to align at word or camelCase boundaries.

- **Flow — HTTP Step Response Search:** The search bar in an HTTP step's result preview is no longer disabled.

- **Workspace File Corruption on Concurrent Writes:** Fixed a race condition where two rapid operations writing to the same workspace file at once (e.g. metadata, environment, or license files) could corrupt it. Writes are now atomic, so the file is always left in a valid state — though if two writes race, the later one still wins and the earlier change can be lost (writes aren't yet queued/serialized).

- **DB Client — Table Scroll Position Reset:** Opening the Cell Content viewer no longer resets the table's scroll position.

## 1.6.1 - 2026-08-06

### Features

- **DB Client — Connection via Environment Variable:** A DB Client kit's connection, database, and schema can now be bound to an environment variable instead of a fixed selection. Create a `Database Connection Reference` variable from the Environment tab (connection picker + database/schema fields) or inline from the connection dropdown in the DB Client toolbar, then bind the kit to it — switching environments automatically re-points the kit at that environment's connection. Also supported in Sequence Flow DB steps.

### Enhancements

- **DB Client — App Name (PostgreSQL, MongoDB):** Connections now identify themselves as `PostPilot` in server-side monitoring tools (e.g. `pg_stat_activity` for PostgreSQL, `currentOp` for MongoDB).

### Fixes

- **Flow — DB Client Result Mode:** Table/JSON view switch in the flow step result panel now works.

- **Flow — DB Step JSON View:** JSON mode and queries now show result data in the DB step result panel.

- **DB Sidebar — Active Item Scroll:** Switching to a DB client tab now scrolls the database sidebar to and highlights the matching connection, database, or schema node.

## 1.6.0 - 2026-07-01

### Features

- **HTTP Client — SSE Support (Desktop):** Requests returning `Content-Type: text/event-stream` are automatically detected and switch the response panel to a live event log showing each event's type, data, and relative timestamp as it arrives. A connection status indicator tracks the stream lifecycle (Connecting → Connected → Closed / Error), and the Cancel button becomes **Close** while a stream is active — clicking it stops the stream but keeps events visible.

### Enhancements

- **DB Client — SQL Autocomplete:** Column name suggestions now appear after `AND` and `OR` keywords, covering multi-condition `WHERE`/`HAVING` clauses.

- **DB Client — Schema View Table Order:** Tables and collections are now sorted alphabetically (A–Z) in the schema tree.

- **Destructive Actions — Error Color:** Discard, Discard all, and Close anyway buttons in unsaved-tab dialogs now appear in red to distinguish them from safe actions.

### Fixes

- **DB Client — Large Result Sets No Longer Crash:** Queries returning thousands of rows (e.g. `SELECT * FROM big_table`) no longer freeze or crash the app. Results are now paginated at 500 rows per page with first/prev/next/last controls and a "Rows X–Y of N" counter.

- **HTTP Client — Sent Request Curl Body Type:** Generating a curl command for a raw body (JSON, XML, etc.) without an explicit Content-Type header now auto-includes the correct `Content-Type`, so re-importing that curl restores the original body type instead of defaulting to form-data.

## 1.5.10 - 2026-06-25

### Enhancements

- **Sequence Flow — Broken Reference Warning:** Detects steps referencing a non-existing kit and shows a warning tooltip.

### Fixes

- **Sequence Flow — Runner Exception Handling:** Fix unexpected errors during step execution crashing the runner.

- **Sequence Flow — Restore Tab on Reopen:** Fix Sequence Flow kits not restoring when the app reopens.

- **Sequence Flow — Step Query Results:** Fix query results showing "No result" when clicking a completed step to inspect its output.

- **OpenAPI Import — JSON Request Body:** Fix request body examples defined as YAML block scalars (e.g. in the Elasticsearch spec) being imported as an escaped string instead of valid JSON.

## 1.5.9 - 2026-06-15

### Features

- **New Connection — SQLite File Picker:** Added a browse button to select the SQLite database file.

- **New Connection — SQLite Auto-name:** Entering a file path auto-fills the connection name with a shortened path.

### Enhancements

- **Database connection icon:** Use icon for connection items instead of text type name.

- **New Connection — Auto-fill Defaults:** Selecting a database type auto-fills host (`localhost`) and port (MySQL: 3306, PostgreSQL: 5432, MongoDB: 27017).

- **HTTP Client — Select/Deselect All:** Checkbox in the enabled column header toggles all (headers, params, form-data, url-encoded); indeterminate when mixed.

- **Tab Appearance:** Active and hovered tabs now use distinct colors for clearer visual feedback.

- **Sidebar Context Menu:** Right-clicking a collection, folder, or kit in the sidebar opens a context menu with the same actions as the `⋯` button (add request/query, rename, delete, etc.).

### Fixes

- **New Connection — Stale Validation Errors:** Switching database type now clears all field validation errors.

- **HTTP Client — Cancel Request:** Cancel button now aborts the in-flight request.

- **Popover & Dropdown Overflow:** Popovers (sent request/query history, workspace switcher, MongoDB query guide) and the environment selector dropdown now cap their height to the available viewport and scroll internally.

## 1.5.8 - 2026-06-09

### Enhancements

- **Basic Auth — Variable Support in Password Field:** The password field in Basic Auth now uses the variable input, supporting `{{variableName}}` syntax. Click the eye icon to reveal the value and see variable highlights.

- **Variable Support in Key Fields:** Headers, query params, form-data, and url-encoded body key fields now accept `{{variableName}}` syntax — same as value fields. Variables are resolved at send time.

- **Tab Context Menu:** Added "Close to the Right" option; reordered items to: Close, Close Others, Close to the Right, Close All, Rename.

- **Database Client — Row Effects:** Non-SELECT queries now display the number of affected rows in the result.

- **Drag Auto-Scroll:** Dragging a tab or query item near the edge of the list now auto-scrolls the container with a wider trigger zone, making it easier to reorder items in long lists.

- **JSON Body Validation:** Shows inline syntax errors in the JSON request body editor. Comments (`//` and `/* */`) are still allowed.

- **Save Kit — Editable Name:** The name field is now shown when saving a new kit, allowing you to rename it before saving.

- **Save Kit — Scrollable Collection List:** The collection/folder list in the save dialog now scrolls when long.

- **Sidebar Sync on Tab Close:** Closing a tab syncs the sidebar selection to the newly active tab.

- **Collection Search Bar:** The search bar is now sticky at the top of the sidebar.

## 1.5.7 - 2026-06-02

### Features

- **OpenAPI Import — Richer JSON Body Examples:** Importing an OpenAPI spec now generates realistic JSON request bodies by recursively traversing `$ref` schemas, array items, and nested objects. Previously, nested objects resolved to `{}` and arrays to `[]`; now they expand with typed placeholders, enum defaults, and example values from the spec.

- **OpenAPI Import — XML Body Generation:** Operations with `application/xml` or `text/xml` request bodies now import a properly structured XML body, respecting `xml.name` for element names and `xml.wrapped` for array wrapping. Previously the importer incorrectly stored JSON in the XML body field.

- **OpenAPI Import — Multi-Content-Type:** Importing an operation that offers multiple body types (e.g. JSON + form-data, or XML + url-encoded) now populates all applicable body fields simultaneously. Previously only the first matching content type was imported and the others were discarded.

## 1.5.6 - 2026-05-30

### Features

- **Extract to Variable:** Right-click any JSON key in a data viewer (Raw Query, HTTP response, DB result) to extract that value into a variable. Creates a new query with the full JSONPath set; variable name is prefilled from the last path segment.

- **Collection Search:** A search bar in the Collections sidebar filters kits, folders, and collections as you type. HTTP kits match on method and name (e.g. "get user" matches a GET kit named "user"). Matching ancestors auto-expand; drag reorder is disabled while a search is active.

### Enhancements

- **Flow Kit — Eager Tree Preload:** Opening a Sequence Flow tab now silently preloads all unloaded collections and folders in the background. Selecting a collection or folder checkbox in the kit picker immediately propagates to all its child kits, without needing to manually expand each node first.

- **Responsive Header:** Labels in the header (workspace name, app name, command palette text, trial status) collapse progressively as the window narrows. Window controls are always visible.

### Fixes

- **HTTP Response Viewer:** Array index decorations now appear in the response panel, and query results no longer reset when you click into and out of the response body.

## 1.5.5 - 2026-05-26

### Features

- **Command Palette:** Press `F1` to open a searchable list of commands (tab management, font scale, settings). Includes a "New Kit" group to open a new API Request, Data Query, DB Query (desktop only), or Flow (desktop only) tab directly from the keyboard.

### Enhancements

- **Tab List Scroll Scaling:** Mouse wheel and the left/right scroll buttons in the tab bar now scale their scroll distance with the app font size, keeping the number of tabs traversed per scroll consistent at any text scale.

## 1.5.4 - 2026-05-24

### Features

- **Automatic Updates:** The desktop app now checks for new versions automatically on launch and prompts you to install updates, so you always stay on the latest release without manually downloading anything.

- **Close Confirmation Dialog:** When closing the app, a confirmation dialog now appears showing any tabs with unsaved changes. You can save them all in one click, discard and close, or cancel. If everything is saved, the dialog offers a "Don't ask again" option to skip it in the future — and you can re-enable it anytime from Settings.

### Enhancements

- **Sidebar Sync:** The sidebar now stays in sync with the active tab — switching tabs automatically highlights the matching sidebar item, expands any collapsed collections or folders containing it, and scrolls it into view.

- **Variable Popup Scaling:** The variable preview and suggestion popups now scale correctly when you change the app font size, keeping them properly sized and positioned at any text scale.

- **Keyboard Tab Switching:** Press `Ctrl+Tab` to switch to the next open tab, or `Ctrl+Shift+Tab` to switch to the previous one. Tabs wrap around at either end.

### Fixes

- **Tab List Auto-Scroll:** The tab bar now reliably scrolls to the active tab in all cases — clicking a non-active tab, opening a tab from the sidebar or add button, and re-clicking an already-active tab that has been scrolled out of view.

- **Keyboard Shortcut Bleed:** Fixed an issue where keyboard shortcuts (Ctrl+Enter, Ctrl+S, Ctrl+W) could still trigger background actions while a dialog was open.

## 1.5.3 - 2026-05-13

### Enhancements

- **Tab Closing Shortcut:** Added the Ctrl+W (Cmd+W on Mac) shortcut to instantly close the current tab.

- **Sequence Flow Creation:** Added options to create a new sequence flow directly from the collection context menu, folder context menu, and the main dashboard view.

- **Smart Column Widths:** Table columns now auto-size based on header name and sample row content, and scale with the app's font size setting for a better fit at any zoom level.

### Fixes

- **Sequence Flow Deletion:** Fixed an issue where deleting a sequence flow did not immediately update the sidebar and cache.

## 1.5.2 - 2026-05-12

### Enhancements

- **Sequence Flow Kits in Web:** Added support for saving and managing Sequence Flow kits in the web version of the application.

### Fixes

- **Compare Mode Diff:** Fixed an issue in Compare Mode where the diff would incorrectly retain an "empty" state instead of showing the true difference between consecutive requests.

- **Sequence Flow Kit Saving:** Fixed a bug where newly created collections were unable to save sequence flow kits.

- **Tab List Scrolling:** Fixed an issue where the right-scroll button would incorrectly persist even when the tab list was fully scrolled to the end.

- **Kit Ordering:** Fixed an issue where the custom display order of folders and kits within a collection was not correctly loaded and restored when opening the app.

## 1.5.1 - 2026-05-03

### Features

- **Sequence Flow Kit:** A new kit type that lets you chain multiple kits into a sequence and run them in order. Each step's result is shown in a dedicated results panel, making it easy to test multi-step workflows end to end. Flow kits appear in the side menu and can be saved and re-opened across sessions.

- **Resolved Request Inspection:** You can now view the exact cURL command or SQL query that was executed, with all variables fully resolved, directly from the new Sent Request and Sent Query popovers in the response viewer.

### Enhancements

- **Multi-line MongoDB Queries:** The editor autocomplete and backend execution now fully support formatting MongoDB queries across multiple lines, making it easier to read and chain methods like `.limit()` and `.skip()`.

- **HTTP Kit Icon:** The HTTP kit no longer defaults its icon to the GET method, giving you a neutral starting point when creating a new request.

### Fixes

- **Table View Query:** Fixed an issue where table view could not load data, as a side effect of the multi-database connection feature.

- **Collection Tab Save:** Fixed an issue where saving and closing a Collection tab would mistakenly prompt to save a new kit instead of saving the collection authentication settings.

## 1.5.0 - 2026-05-02

### Features

- **MongoDB Autocomplete:** Get instant suggestions for collection names and database methods as you type in the query editor.

- **MongoDB Write Operations:** Full support for document modifications including `insertOne`, `insertMany`, `updateOne`, `updateMany`, `deleteOne`, and `deleteMany`.

- **MongoDB Method Chaining:** Support for chaining methods like `.limit()`, `.sort()`, `.skip()`, `.hint()`, and `.maxTimeMS()` directly on your queries for advanced data manipulation.

- **MongoDB Query Warnings:** A new warning system that detects redundant or inefficient query parameters, helping you optimize your MongoDB queries.

- **Destructive Operation Safety:** To prevent accidental data loss, the "Run" button dynamically turns red when a delete operation is detected in your MongoDB query.

### Enhancements

- **MongoDB Query Guide:** The interactive query guide has been updated with detailed examples for write operations, chained methods, and advanced query options.

### Fixes

- **Shortcut Interference:** Fixed a bug where the `Ctrl+Enter` shortcut would only trigger for the most recently opened tab, failing to execute in previously opened but currently active tabs.

## 1.4.9 - 2026-04-30

### Features

- **SSL Certificate Settings:** Added a new setting to accept invalid or self-signed SSL certificates — essential for connecting to internal development or testing servers (Desktop only).

- **Kit Reordering:** Drag and drop to reorder kits within a folder or collection — order is saved and restored across sessions. All kit types (raw query, HTTP client, database client) appear in a single unified list and can be freely moved between folders and collections.

- **Compare Mode:** Instantly compare two versions of your JSON data side by side in the data viewer — available across raw query, HTTP client, and database client kits.

- **Database Search:** Easily find the database you need with a new search bar built directly into the database connection and schema selection menus.

### Enhancements

- **JSON Word Wrap & Configuration:** Long string values and keys in the JSON viewer now wrap automatically to prevent horizontal scrolling. You can also independently toggle word wrap for the Data viewer and Query results directly from their respective settings menus.

- **Database Connection Validation:** The Run button now verifies that you've selected a connection, database, and schema before executing a query, instantly highlighting any missing fields.

- **Faster Tab Navigation:** Scrolling through the tab bar is now faster when you have many tabs open.

- **HTTP Client Tab Badges:** Visual badges and status indicators on the HTTP Client tabs now show the number of active headers, parameters, and settings at a glance, plus status dots for Body and Auth configurations.

### Fixes

- **Schema Selection:** Fixed a bug where PostgreSQL queries would ignore the user-selected schema and fall back to the connection's default path instead.

- **Dropdown Height Limits:** Dropdown menus for database selection now have a maximum height, preventing them from extending off-screen.

## 1.4.8 - 2026-04-20

### Features

- **Multi-Database Support per Connection:** A single database connection can now span multiple databases on the same server. Browse and query all accessible databases without creating a separate connection entry for each one.

- **Tab Management:** A new dropdown menu on the tab bar lets you manage your open tabs. Closing tabs with unsaved changes now shows a confirmation dialog to prevent accidental data loss.

- **Ctrl+Enter Shortcut:** Press Ctrl+Enter to quickly execute HTTP requests, database queries without reaching for the mouse.

- **Auto-Detect Source Type on Paste:** Pasting content into the Data viewer automatically detects and selects the correct source type (XML, JSON, etc.).

- **Create Collection While Saving a Kit:** When saving a kit, you can now create a new collection directly from the save popup without leaving the flow.

### Enhancements

- **Copy Button in Preview:** The copy button is now embedded inside the Monaco editor preview, making it easier to copy content without reaching outside the panel. A tooltip label is also added for clarity.

### Fixes

- **HTTP Request Timeout Unsaved:** Fixed an issue where kits created before the timeout feature was added were incorrectly marked as unsaved due to a default timeout value of -1.

## 1.4.7 - 2026-04-17

### Features

- **Response Headers Tab:** Added Headers tab to The HTTP response panel.

- **Drag-to-Reorder Collections:** Drag and drop collections in the sidebar to arrange them in any order. The order is saved automatically and restored on every app restart.

- **Tab State Persistence:** Open tabs and the active tab are saved automatically and fully restored when you reopen the app or reload the workspace.

- **Request Timeout:** Set a custom timeout per HTTP request or configure a global default in Settings. Requests that exceed the limit are automatically cancelled.

### Enhancements

- **Preview Type Selector:** Choose how to view response results directly inside the result panel — switch between available preview formats without leaving the current tab.

### Fixes

- **SQL Autocomplete Dropdown Hidden:** Fixed an issue where the table and column suggestion dropdown from the SQL editor was clipped and not fully visible.

- **File Drop on Read-Only JSON Viewer:** Fixed an issue where files could be dragged and dropped onto a JSON Viewer that is not in edit mode.

- **Workspace Creation After Delete:** Fixed an issue where deleting the active workspace left the app in a broken state, making it impossible to add or create a new workspace.

## 1.4.6 - 2026-04-10

### Features

- **Table View:** Click any table or collection in the database sidebar to open a data preview. Loads 200 rows by default, with "Load More" to fetch the next page. Click a cell to inspect its full value in a side panel.

- **SQL Query Autocomplete:** The SQL editor now suggests keywords, table names, and column names as you type. Suggestions are schema-aware — tables come from your loaded schema tree, and column names are fetched on demand. Typing `alias.` resolves the alias to its table and suggests matching columns.

### Enhancements

- **Collapsible Query Panel for Raw Data Kit:** The query section in the raw data query kit is now always visible alongside the result — collapse it to a thin strip when you need more space.

## 1.4.5 - 2026-04-05

### Features

- **Font Size Scaling:** The editor, sidebar, and all panels now scale uniformly when you change the font size in Settings — no more mismatched text sizes across the UI.

### Fixes

- **Auth Type Field:** Fixed a bug where a deprecated `authType` field was incorrectly re-initialized on load, which could reset authentication settings.

- **Variable Extraction:** Fixed a race condition where running a kit with multiple extraction queries could corrupt the environment variable storage. All queries now complete first, then variables are saved in a single write.

## 1.4.4 - 2026-03-31

### Features

- **Binary Response Preview:** When an API returns binary data (`application/octet-stream`), auto-detects the content type and displays it correctly: PDF, image, or hex dump.

- **Hex Dump Viewer:** Renders binary data as offset, hex bytes, and ASCII columns — first 4 KB shown with "Load more" for larger payloads.

- **Ctrl+S to Save Collection:** Press Ctrl+S to save the current collection without reaching for the toolbar.

## 1.4.3 - 2026-03-30

### Features

- **Data Preview in JSON Source:** You can now preview JSON data directly in the source panel — switch between Raw and Preview modes using the new toggle in the toolbar. Supports table, pdf and image.

### Enhancements

- **Reorganized JSON Source Toolbar:** Toolbar controls are now grouped into logical sections — input, source type, preview, format, search and settings.

### Fixes

- **Database Connection:** URL-encoded username and password to prevent authentication errors when credentials contain special characters.

## 1.4.2 - 2026-03-28

### Features

- **Draggable Table Rows:** Reorder query parameters and headers by dragging rows up or down — no more cutting and pasting to rearrange.

- **Quick Variable Creation:** Referencing an undefined variable in your request now offers to create it on the spot, so you no longer need to open the environment editor first.

- **Postman Collection Import:** Import a Postman Collection v2.1 JSON file into PostPilot Desktop. Folder structure, requests, headers, query params, body, and auth are preserved automatically.

- **Environment Link Button:** A new link button in the environment bar lets you jump directly to the environment editor from the request view.

- **Expand Query Section on Icon Click:** Clicking the header, query, or variable icon now expands the query section automatically, saving an extra click.

### Enhancements

- **Always-Visible New Row:** An empty row is always present at the bottom of headers, query parameters, and body fields — just start typing to add a new entry without clicking an "Add" button first.

- **Smoother Tab Scrolling:** The tab bar scrolls by 30 % per click and snaps to the active tab, making it easier to navigate long tab lists.

- **Bento Layout for DB and HTTP Results:** The database client and HTTP client result panels now use the same bento-grid layout introduced in 1.4.0 for a consistent look.

### Fixes

- **Query Panel State Preserved:** Hiding and re-showing the query panel no longer resets its contents.

## 1.4.1 - 2026-03-27

### Features

- **Settings Tab:** A new Settings tab lets you configure the application to your liking. Adjust the base font size to suit your display and reading preferences.

- **Font Size Keyboard Shortcuts:** Use `Cmd +` / `Cmd -` (or `Ctrl +` / `Ctrl -` on Windows/Linux) to increase or decrease the font size without leaving the keyboard.

- **JSON Comments in Request Body:** You can now write comments (`//` and `/* */`) inside JSON request bodies. Comments are stripped automatically before the request is sent, so your JSON stays valid without cluttering the editor.

### Enhancements

- **Query Panel Always Visible:** The query section in the API client and database client is now always shown alongside the response — review query definitions and planned variable extraction before sending a request. The panel can be collapsed to a thin strip when you need more space.

- **Tab Flash on Re-click:** Clicking an already-active tab now briefly highlights it, confirming your click was registered without switching context.

## 1.4.0 - 2026-03-24

### Features

- **Refreshed Interface:** Redesigned with a bento-grid layout and sky-blue accent palette — distinct zones for header, sidebar, and content panels make the workspace easier to orient at a glance, while keeping the same information density you rely on.

### Enhancements

- **Active Environment Persisted:** The selected environment is now saved and restored automatically, so you pick up right where you left off when reopening a workspace.

- **OpenAPI Import Settings Remembered:** Folder strategy and request naming are now saved as preferences for the next time you import.

- **Query Kit Input Persisted:** The input text of a query kit is now saved and restored when you reopen it.

## 1.3.10 - 2026-03-19

### Enhancements

- **OpenAPI Import — Smarter Auth Handling:** Collection auth is set to the most-used scheme in the spec; individual requests only override when their auth differs or is explicitly public.

- **OpenAPI Import — Broader `$ref` Support:** Headers and query parameters defined as `$ref` components are now correctly resolved during import.

- **Enable/Disable Query Parameters:** Toggle individual query parameters on or off without removing them, making it easier to test different combinations.

- **Variable Preview Always Editable:** Variable previews can now be edited at any time without opening the environment editor.

## 1.3.9 - 2026-03-15

### Features

- **Variable Highlight in Request Body:** The code editor for request bodies now supports variable highlighting, autocomplete, and preview. Type `{{` to see suggestions, and click any variable to view or edit its value.

- **Multiple Request Body Types:** Choose from form-data, URL-encoded, raw (JSON, XML, Text), or binary body types. cURL import and OpenAPI import now detect and set the correct body type automatically.

- **Cancel In-Flight Requests:** Stop a running HTTP request at any time by clicking the cancel button.

- **Auth Inheritance:** Requests can now inherit authentication from the collection level.

### Enhancements

- **Improved Network Error Diagnostics:** Specific error types (Connection Refused, DNS Error, Timeout, TLS Error) when API requests fail, with runtime details and OS-level codes.

## 1.3.8 - 2026-02-17

### Features

- **Quick Save Shortcut:** Press Ctrl+S (Cmd+S on Mac) to instantly save your current tab.

- **Database Schema Persistence:** Database schemas now reload automatically when reopening a saved database client kit, so you don't have to reconnect each time.

### Enhancements

- **Refreshed UI & Accessibility:** Updated color palette with improved contrast and better keyboard navigation throughout the app.

- **Empty Query Results Display:** Table view now displays properly even when your query returns zero results, making it clear the query executed successfully.

- **Duplicate Variable Detection:** Get instant feedback when creating a variable name that already exists, preventing accidental overwrites.

### Fixes

- **Environment Variable Editing:** Fixed an issue where environment variables wouldn't update correctly after editing.

- **Example Loading:** Fixed example data not loading properly on first use.

## 1.3.7 - 2026-02-04

### Features

- **OpenAPI Import — Naming Strategy:** Choose naming for imported requests: *By Summary* (summary/operationId) or *By URI* (e.g. `/users/{id}`).

- **Tab Rename from Context Menu:** Right-click any tab to rename it.

### Enhancements

- **HTTP Method Icon in Tab:** Tabs now show the HTTP method icon (GET, POST, etc.).

- **Save Database Query Result View Type:** Your view type (Table/JSON) is saved into workspace.

### Fixes

- **Variable Value Input Height:** Fixed text area height limit for long values.

## 1.3.6 - 2026-02-04

### Features

- **Data Preview for Query Results:** Visualize query results directly as images, PDFs, or tables without leaving the inspector. Supports Base64 and byte array formats, auto-detects the preview type, and lets you toggle between raw and rendered views on the fly.

## 1.3.5 - 2026-01-30

### Enhancements

- **Enhanced JSON Path Navigation:** Click on any value in the JSON tree to automatically navigate to its path in the breadcrumb, with a copy button to quickly copy the current path.

### Fixes

- **Linux Compatibility:** Fixed compilation errors on Linux systems. 

## 1.3.4 - 2026-01-27

### Features

- **Enhanced Database Query Results:** View your query results in a cleaner, more organized table with adjustable column widths to fit your data perfectly.

### Enhancements

- **Better Data Editing Experience:** Improved tables for environment variables, query parameters, and headers with easier editing and cleaner layouts that adapt to your screen size.

- **Multi-line Variable Support:** Environment variable values now support multiple lines of text for better handling of long values like API keys or JSON configurations.

- **Compare API Responses:** Previous responses are now preserved when executing new requests, allowing you to use compare mode for analyzing changes in your JSON path queries.

## 1.3.3 - 2026-01-12

### Improvements

- **Database Connection Editing:** Leaving the password field empty will preserve the existing password; enter a new value only to update it.

## 1.3.2 - 2026-01-12

### Features

- **Deleted Workspace Detection:** Automatically detects when a workspace folder has been moved or deleted, showing workspace status indicators and a warning dialog to switch to another workspace (Desktop version only).

### Improvements

- **Inline Workspace Rename:** Edit workspace names directly in the workspace switcher menu.

## 1.3.1 - 2025-12-22

### Features

- **cURL Import:** Paste cURL commands directly into the HTTP Client URL input to automatically create a request with all headers, query parameters, and authentication from the cURL command.

- **OpenAPI Spec Import:** Import OpenAPI 3.0 specification files to automatically generate HTTP request collections from your API definitions (Desktop version only).

- **Custom HTTP Methods:** Added support for custom HTTP methods beyond the standard GET, POST, PUT, DELETE, allowing you to use any HTTP method your API requires.

## 1.3.0 - 2025-11-21

### Added

- **Variable Highlighting:** Variables using `{{variableName}}` syntax are now color-coded inline—blue for valid variables, red for invalid ones.

- **Variable Autocomplete:** Type `{{` to see instant suggestions of available environment variables. Navigate with arrow keys and insert with Enter or Tab.

- **Variable Preview & Edit:** Click any highlighted variable to quickly view or edit its value directly in a popup.

## 1.2.9 - 2025-11-01

### Added

- **File-Based Environment Storage:** Environment variables are now stored as files in your workspace, ensuring persistence across sessions and better integration with file-based workspaces.

- **Real-Time Search:** Search functionality now provides instant results with a limit of 200 items for better performance.

- **Navigate to Path in Search Result:** Added a "Go to" button in search results to quickly jump to the matching location in the raw JSON view.

### Enhancements

- **Resizable Sidebar:** The sidebar menu can now be resized by dragging the separator, allowing you to customize the workspace layout to your preference.

### Fixes

- **Search UI:** Fixed layout shift (CLS) issues when hiding the search bar.

## 1.2.8 - 2025-10-26

### Added

- **File-Based Workspaces:** Your workspaces are now saved as files on your computer, making it easy to backup, share, and manage your work across different locations.

- **Persistent Database Connections:** Save your database connections with secure password storage in your system keychain. Each workspace maintains its own set of connections.

- **Nested Folders:** Organize your kits with multi-level folders and drag-and-drop support for better project organization.

- **Enhanced Data Type Support:** View UUID and TIMESTAMPZ data types in database query results.

### Enhancements

- **Improved Database & HTTP Clients:** Better layout and navigation for query results, with cleaner interface and easier switching between table, JSON, and cell views.

- **Faster Workspace Loading:** Collections now load instantly with details fetched only when needed, significantly improving startup performance.

### Fixes

- **UI Layout:** Resolved overflow issues in the code editor and request/response panels.

## 1.2.6 - 2025-08-22

### Added

- **Query Tags & Filtering:** Introduced query tagging system with filter functionality to organize and search queries by tags.

- **Desktop Application:** Added new desktop application with enhanced performance and native OS integration.

- **License Management:** Implemented trial license support and license key validation system for the desktop application.

- **Kit Duplication:** Added ability to duplicate kits for easier workflow management.

- **Drag and Drop Support:** Implemented drag and drop functionality for kit organization within collections and folders.

### Enhancements

- **Lightweight JSON Viewer:** Improved JSON viewer with configurable indentation, better organization of brackets and toggle buttons, and enhanced performance for small query results.

- **Workspace Experience:** Enhanced tab management with temporary tab preview, smooth transition effects, and improved workspace navigation.

## 1.2.5 - 2025-07-25

### Fixed

- **Environment Variables Tab:** Corrected the display of environment variables in the tab and ensured proper synchronization with changes from variable extraction.

## 1.2.4 - 2025-07-23

### Added

- **Add Collection:** Added the ability to create new collections.

### Enhancements

- **Collection Improvement:** Enhanced the experience for adding and renaming items, added a tree line to reflect the tree layout.

- **Tab Title:** Improved the user experience for renaming tab titles.

## 1.2.3 - 2025-07-14

### Added

- **Settings:** Added settings configuration for data and query components.

### Enhancements

- **Tab Bar:** Improved tab title sizing and scroll experience.

- **Tooltips:** Added tooltips for buttons to improve user experience.

## 1.2.2 - 2025-06-17

### Features

- **Environment Variables**: Introduced a sub-menu for managing environments and a dedicated tab for editing variables.

- **Extract to Variable**: Added a button to extract query results into a variable.

- **Variable Substitution**: Automatically replaces `{{variable}}` placeholders with environment variable values in API requests and database queries.

## 1.2.1 - 2025-06-08

### Features

- **Database Query Result Table Viewer:** Introduced a table view for displaying query results.

- **Database Query Result JSON Viewer:** Added a JSON viewer to display results in JSON format, with support for sub-queries using JSONPath.

## 1.2.0 - 2025-05-18

### Features

- **Database Connection Management:** Introduced a sub-menu for managing database connections.

- **Database Query Client:** Added a dedicated tab for executing database queries.

## 1.1.1 - 2025-03-23

### Features

- **Save API Request:** Added support for saving and reopening API requests.

- **Save As:** Enabled cloning of the current query kit/API client kit.

### Enhancements

- **Tab Scrolling:** Enabled vertical scrolling of the tabs list without requiring the Shift key.

- **Resizable Request-Response Zone:** Allowed dynamic resizing of the request-response area.

- **Query Result Height:** Adjusted the query result height to fit the content.

## 1.1.0 - 2025-03-02

### Features

- **API Client:** Introduced a tab to send HTTP requests directly.

- **Compare mode:** Added a mode to compare old and new query results.

### Enhancements

- **JSON All-in-One Mode:** Added an all-in-one mode for the JSON viewer, allowing users to view, edit, and extract JSON paths within a single editor.

- **Tabs List Scroll:** Enabled horizontal scrolling for the tabs list to improve navigation.

## 1.0.3 - 2024-12-29

### Features

- **Dark mode**: Introduced dark mode to improve usability in low-light environments.

## 1.0.2 - 2024-12-12

### Features

- **Complex query:** Add support for JSONPath syntax, including wildcard queries.

- **Drag-and-Drop Queries**

- **Drop file:** Added the ability to drop a file into the JSON zone to load it.

- **Load file:** Added file loading functionality.

### Enhancements

- **XML plural keys:** Improved detection of plural keys for better mapping to arrays.

## 1.0.1 - 2024-11-25

### Features

- **Converters:** Added a Base64 decoder and an XML converter.

- **Search by case:** Added a button to toggle between case-sensitive and case-insensitive search.

### Enhancements

- **Tab Context Menu:** Added the ability to close multiple tabs via the context menu.

- **Move Tabs:** Added the ability to rearrange tabs by dragging them.

- **Folder Context Menu:** Added options to rename and delete folders.

- **Search Value Compacting:** Long search values are now truncated with a "Load more" option for expanded viewing.

- **Copy Feedback:** Added a visual effect when copying JSON keys, search results, or query results.

### Fixes

- **Light mode:** Enforce light mode since we do not yet support dark mode.

- **Workspace Typo:** Oh well, we launched the first version with it. Or… not entirely. Let’s just say "workpsace" has its quirks.

## 1.0.0 - 2024-11-16

### Features
- **Parse JSON Structure:** Includes syntax highlighting and basic validation.

- **View JSON in Tree Mode:** Provides a clear, hierarchical view of JSON structures.

- **Extract JSON Path:** In Tree mode, you can click on any key to copy its JSON path.

- **Multiple Queries:** Query multiple JSON paths simultaneously — no need to search one by one.

- **Search:** Search JSON data by key or value, with results displayed as key-value pairs.

- **Workspace:** Supports multiple working tabs. Manage query sets in the workspace so they can be saved and reopened as needed, using the browser's local storage.
