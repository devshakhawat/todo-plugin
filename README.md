# WordPress Todo Plugin — Development Plan

A custom WordPress plugin featuring an interactive front-end Todo List block (Task 1) and a full-featured admin dashboard (Task 2), built entirely with WordPress-native tools.

---

## Table of Contents

- [Plugin Structure](#plugin-structure)
- [Task 1 — Front-End: Interactive Todo List (WordPress Block)](#task-1--front-end-interactive-todo-list-wordpress-block)
  - [Overview](#1-overview)
  - [Architecture & Structure](#2-architecture--structure)
  - [Data Handling Approach](#3-data-handling-approach)
  - [Interactivity & State Management](#4-interactivity--state-management)
  - [WordPress-Native Tools Usage](#5-wordpress-native-tools-usage)
  - [No Page Reload Behaviour](#6-no-page-reload-behaviour)
  - [Security & Permissions](#7-security--permissions)
  - [Summary](#8-summary)
- [Task 2 — Back-End: Todo Manager in WordPress Admin](#task-2--back-end-todo-manager-in-wordpress-admin)
  - [Overview](#1-overview-1)
  - [Architecture & Structure](#2-architecture--structure-1)
  - [Data Handling Approach](#3-data-handling-approach-1)
  - [Interactivity & State Management](#4-interactivity--state-management-1)
  - [WordPress-Native Tools Usage](#5-wordpress-native-tools-usage-1)
  - [Synchronisation with Task 1](#6-synchronisation-with-task-1)
  - [Security & Permissions](#7-security--permissions-1)
  - [Summary](#8-summary-1)

---

## Plugin Structure

Both Task 1 and Task 2 are part of the **same WordPress plugin** and share a single unified file structure. There is one plugin entry point, one Custom Post Type, and one REST endpoint — used by both the front-end block and the admin dashboard.

```
todo-plugin/
├── todo-plugin.php                     ← plugin entry point
│                                          registers CPT, block, admin page,
│                                          and enqueues all scripts
│
├── block.json                          ← block metadata
│                                          declares viewScriptModule + render
│
├── render.php                          ← server-side block HTML
│                                          with data-wp-* directives
│
└── src/
    ├── block/                          ← Task 1: front-end block
    │   ├── index.js                    ← block registration
    │   ├── edit.js                     ← editor static preview
    │   ├── save.js                     ← returns null (server-side rendered)
    │   ├── view.js                     ← Interactivity API store + actions
    │   └── style.scss                  ← block styles
    │
    ├── admin/                          ← Task 2: admin dashboard
    │   ├── dashboard.js                ← React app entry point
    │   ├── store/
    │   │   ├── index.js                ← registers @wordpress/data store
    │   │   ├── actions.js              ← addTodo, editTodo, deleteTodo, toggleTodo
    │   │   ├── selectors.js            ← getTodos, getCompletedTodos, getPendingTodos
    │   │   └── reducer.js              ← manages todos, loading, error, filter state
    │   └── components/
    │       ├── TodoList.js             ← renders the todo table
    │       ├── TodoForm.js             ← modal form for adding a todo
    │       ├── EditModal.js            ← modal form for editing a todo
    │       └── Toolbar.js              ← filters + Add Todo button
    │
    └── shared/
        └── style.scss                  ← common styles for block and admin
```

> **Note:** `@wordpress/scripts` compiles both `block/` and `admin/` into a `/build` output directory from a single `package.json` and `webpack.config.js`.

---

## Task 1 — Front-End: Interactive Todo List (WordPress Block)

### 1. Overview

The goal is to build a custom Gutenberg block that allows users to:

- Add new todos
- Mark todos as complete or incomplete
- Delete todos
- Perform all interactions without page reload
- Persist todos across page refresh

This is implemented using WordPress's modern JavaScript ecosystem. The block uses the **WordPress Interactivity API** for public front-end reactivity, a **Custom Post Type** as the native data layer, and `@wordpress/api-fetch` exclusively for all HTTP communication.

---

### 2. Architecture & Structure

#### Block Type

- Custom Gutenberg block defined via `block.json`
- Server-side rendered via `render.php`
- Front-end interactivity handled by `view.js` using the WordPress Interactivity API

#### Rendering Strategy

| Context | Approach |
|---|---|
| Block editor (`edit.js`) | Static preview with a placeholder notice |
| Public front end | `render.php` outputs HTML with `data-wp-*` directives; `view.js` hydrates it |

> `edit.js` is the editor experience only. All live public interactivity lives exclusively in `view.js` and `render.php`.

---

### 3. Data Handling Approach

#### Data Layer

All todos are stored using a **Custom Post Type (CPT)** named `todo_item`, registered in PHP with `show_in_rest: true`. This gives a fully functional REST endpoint, authentication, capability checks, and pagination — all provided by WordPress core with no manual SQL or raw route registration.

#### Data Model

Each todo maps to a CPT post with the following field mappings:

```
post_title        →  todo text content
post_status       →  publish (default)
_todo_complete    →  custom meta field (boolean) for completion status
post_date         →  created timestamp
post_modified     →  updated timestamp
```

#### REST Endpoint (auto-generated by WordPress)

```
GET    /wp-json/wp/v2/todo_items           ←  fetch all todos
POST   /wp-json/wp/v2/todo_items           ←  create a todo
PUT    /wp-json/wp/v2/todo_items/{id}      ←  update a todo
DELETE /wp-json/wp/v2/todo_items/{id}      ←  delete a todo
```

#### Persistence Flow

1. **On page load** → `callbacks.loadTodos` fires via `data-wp-init`, fetches all todos from the REST endpoint
2. **On user interaction** → local state updates instantly (optimistic UI), then syncs to the backend via `@wordpress/api-fetch`
3. **On page refresh** → todos are re-fetched from the database, always reflecting the true persisted state

---

### 4. Interactivity & State Management

#### Tool: WordPress Interactivity API

The Interactivity API is WordPress's native solution (introduced in WP 6.5) for reactive front-end UI outside the editor. It uses a `store()` function in `view.js` paired with `data-wp-*` HTML directives in `render.php` — no custom framework required.

#### Store Definition (`view.js`)

```js
store('todo-block', {
  state: {
    todos: [],          // array of { id, title, complete }
    newTodoText: '',    // controlled input value
    isLoading: false,   // loading indicator flag
    error: null,        // error message if API call fails
  },
  actions: {
    updateInput,        // syncs text input to state
    addTodo,            // POST new todo, update state
    toggleComplete,     // PUT updated status, update state
    removeTodo,         // DELETE todo, update state
  },
  callbacks: {
    loadTodos,          // fires on init, GETs all todos from REST
  }
})
```

#### HTML Directives (`render.php`)

```
data-wp-interactive="todo-block"               ←  declares store scope
data-wp-init="callbacks.loadTodos"             ←  fetches todos on mount
data-wp-bind--value="state.newTodoText"        ←  binds input to state
data-wp-on--input="actions.updateInput"        ←  updates state on keypress
data-wp-on--click="actions.addTodo"            ←  triggers add action
data-wp-each="state.todos"                     ←  loops over todo items
data-wp-class--complete="context.todo.complete"←  toggles CSS class
data-wp-on--click="actions.toggleComplete"     ←  marks done/undone
data-wp-on--click="actions.removeTodo"         ←  removes a todo
```

#### Interaction Flow

**Add Todo**

1. User types in the input field → `actions.updateInput` keeps `state.newTodoText` in sync
2. User clicks Add → `actions.addTodo` fires
3. New item appended to `state.todos` immediately (optimistic update)
4. `@wordpress/api-fetch` POSTs to `/wp-json/wp/v2/todo_items` in the background
5. On failure → item is rolled back from state and an error is shown

**Toggle Complete**

1. User clicks the checkbox → `actions.toggleComplete` fires
2. The `complete` flag on the item flips in state immediately
3. `@wordpress/api-fetch` PUTs the updated `_todo_complete` meta to the REST endpoint
4. On failure → state is rolled back to the previous value

**Delete Todo**

1. User clicks Remove → `actions.removeTodo` fires
2. Item is spliced from `state.todos` immediately
3. `@wordpress/api-fetch` DELETEs the CPT post
4. On failure → item is restored to state and an error is shown

---

### 5. WordPress-Native Tools Usage

Every part of the implementation uses WordPress-native tools exclusively. No raw `fetch()` calls anywhere.

| Requirement | Tool Used |
|---|---|
| Block registration | `register_block_type()` + `block.json` |
| Front-end reactivity | WordPress Interactivity API (`store`, `data-wp-*`) |
| Server-side rendering | `render.php` declared in `block.json` |
| HTTP communication | `@wordpress/api-fetch` — exclusively |
| Authentication | `wp_localize_script()` + `apiFetch.createNonceMiddleware()` |
| Data persistence | Custom Post Type with `show_in_rest: true` |
| Asset compilation | `@wordpress/scripts` (webpack) |
| Editor UI | `@wordpress/components` for the static editor placeholder |

---

### 6. No Page Reload Behaviour

- All interactions are handled through the Interactivity API's reactive state — no navigation or form submission ever occurs
- UI updates are **optimistic**: the interface reflects the change instantly before the API call completes
- If an API call fails, state is **rolled back** and a visible error notice is shown to the user
- Backend communication happens fully asynchronously via `@wordpress/api-fetch`

---

### 7. Security & Permissions

- All REST API write operations require the user to be **logged in**
- The CPT's `capability_type` enforces `edit_posts` for write access — WordPress handles this natively
- Every request made by `@wordpress/api-fetch` includes a **nonce**, verified automatically by the WordPress REST API
- Guest (logged-out) users can **view** todos but cannot add, toggle, or delete — controlled via an `is_user_logged_in()` flag passed through `wp_localize_script()`

---

### 8. Summary

| Concern | Solution |
|---|---|
| Block structure | `block.json` + `render.php` + `view.js` |
| Public interactivity | WordPress Interactivity API |
| State management | `store()` with state, actions, and callbacks |
| Data persistence | Custom Post Type (`todo_item`) via REST |
| HTTP layer | `@wordpress/api-fetch` exclusively |
| Auth & security | Nonce middleware + capability checks |
| Optimistic UI | Instant state update, rollback on failure |
| No page reload | All updates handled in reactive state |

---

## Task 2 — Back-End: Todo Manager in WordPress Admin

### 1. Overview

The goal is to build a custom WordPress admin dashboard where administrators can:

- View all todos created through the front-end block
- Add new todos
- Edit existing todos
- Delete todos
- Toggle todo completion status
- Perform all actions without page reload or refresh

This interface connects to the **same Custom Post Type (`todo_item`)** used in Task 1, ensuring any change made in the admin is immediately reflected on the front end, and vice versa.

---

### 2. Architecture & Structure

#### Admin Page Registration

A dedicated admin menu page is registered in PHP using `add_menu_page()`, hooked into `admin_menu`. The PHP callback renders a minimal HTML shell — a single mount point div. All UI is rendered by an enqueued JavaScript module compiled via `@wordpress/scripts`.

```php
add_menu_page(
  'Todo Manager',           // page title
  'Todos',                  // menu label
  'manage_options',         // capability required
  'todo-manager',           // menu slug
  'render_todo_admin_page', // PHP callback
  'dashicons-checklist',    // icon
  30                        // menu position
);
```

The PHP callback outputs only:

```php
<div id="todo-admin-root"></div>
```

Everything inside that div is owned by React via `@wordpress/element`.

#### Rendering Strategy

| Layer | Approach |
|---|---|
| PHP | Registers admin page, enqueues scripts, passes nonce via `wp_localize_script()` |
| `dashboard.js` | Mounts the React application into `#todo-admin-root` |
| Components | Built entirely with `@wordpress/components` and `@wordpress/element` |
| State | Managed via a custom `@wordpress/data` store |
| HTTP | All requests via `@wordpress/api-fetch` exclusively |

---

### 3. Data Handling Approach

#### Shared Data Layer

The admin interface connects to the **same Custom Post Type (`todo_item`)** registered in Task 1 with `show_in_rest: true`. There is no separate database table, no duplicated data, and no custom SQL. WordPress generates the full REST API automatically from the CPT registration.

Because both Task 1 and Task 2 read from and write to the same CPT, synchronisation is guaranteed at the database level — they share one single source of truth.

#### Data Model

```
post_title        →  todo text content
post_status       →  publish (default)
_todo_complete    →  custom meta field (boolean) for completion status
post_date         →  created timestamp
post_modified     →  last updated timestamp
```

#### REST Endpoints (auto-generated by WordPress core)

```
GET    /wp-json/wp/v2/todo_items               ←  load all todos
POST   /wp-json/wp/v2/todo_items               ←  create a new todo
PUT    /wp-json/wp/v2/todo_items/{id}          ←  update title or status
DELETE /wp-json/wp/v2/todo_items/{id}?force=true  ←  permanently delete
```

#### Script Enqueuing & Nonce Setup

The nonce is passed from PHP to JavaScript via `wp_localize_script()` so that `@wordpress/api-fetch` can authenticate every request automatically:

```php
wp_localize_script('todo-admin-js', 'todoAdminData', [
  'nonce'   => wp_create_nonce('wp_rest'),
  'restUrl' => get_rest_url(null, 'wp/v2/todo_items'),
]);
```

In `dashboard.js`, the nonce middleware is applied once at app startup:

```js
apiFetch.use(apiFetch.createNonceMiddleware(todoAdminData.nonce));
```

From this point, every `apiFetch` call in the entire admin app is automatically authenticated — no manual header management anywhere.

#### Data Flow

1. **On admin page load** → `fetchTodos` is dispatched → `GET /todo_items?per_page=100&status=any`
2. **On user action** → local store state updates instantly (optimistic UI) → `apiFetch` syncs to backend
3. **On API failure** → state is rolled back → error notice is displayed to the admin
4. **On next page load** → fresh fetch from database ensures state always reflects true persisted data

---

### 4. Interactivity & State Management

#### Tool: `@wordpress/data`

All state for the admin dashboard is managed through a **custom store registered with `@wordpress/data`** — WordPress's native Redux-style state management layer, the same system used internally by the block editor.

#### Store Definition

**State shape:**

```js
{
  todos: [],       // array of { id, title, complete }
  loading: false,  // true while any API call is in progress
  error: null,     // string message if an API call fails
  filter: 'all',   // 'all' | 'completed' | 'pending'
}
```

**Actions (`actions.js`):**

```js
fetchTodos()          // GET all todos from REST, populate store
addTodo(title)        // POST new todo, optimistic add to store
editTodo(id, title)   // PUT updated title, optimistic update in store
deleteTodo(id)        // DELETE todo, optimistic remove from store
toggleTodo(id)        // PUT toggled _todo_complete, optimistic update
setFilter(filter)     // update active filter in store (no API call)
```

**Selectors (`selectors.js`):**

```js
getTodos()            // returns full todos array
getCompletedTodos()   // returns todos where complete === true
getPendingTodos()     // returns todos where complete === false
getLoadingState()     // returns loading boolean
getError()            // returns current error message or null
getFilter()           // returns active filter value
```

#### Component Wiring

Every component reads state and triggers actions through WordPress-native hooks — no component manages its own local state for todo data:

```js
// Reading state
const todos = useSelect(select => select('todo-manager').getTodos());

// Triggering actions
const { addTodo, deleteTodo } = useDispatch('todo-manager');
```

#### Interaction Flow

**Add Todo**

1. Admin clicks Add Todo → `TodoForm.js` modal opens with a `TextControl` input
2. Admin types title and clicks Save
3. `addTodo(title)` is dispatched → item appended to store immediately (optimistic)
4. `@wordpress/api-fetch` POSTs to `/wp-json/wp/v2/todo_items`
5. On failure → item removed from store, error `Notice` displayed

**Edit Todo**

1. Admin clicks Edit on any row → `EditModal.js` opens pre-filled with existing title
2. Admin modifies title and clicks Save
3. `editTodo(id, title)` is dispatched → store updates the item immediately (optimistic)
4. `@wordpress/api-fetch` PUTs to `/wp-json/wp/v2/todo_items/{id}`
5. On failure → previous title restored in store, error `Notice` displayed

**Toggle Status**

1. Admin clicks checkbox on any row → `toggleTodo(id)` is dispatched
2. `complete` flag flips in store immediately (optimistic)
3. `@wordpress/api-fetch` PUTs updated `_todo_complete` meta
4. On failure → flag reverts, error `Notice` displayed

**Delete Todo**

1. Admin clicks Delete → confirmation dialog appears (`@wordpress/components` `ConfirmDialog`)
2. On confirm → `deleteTodo(id)` is dispatched → item removed from store immediately (optimistic)
3. `@wordpress/api-fetch` DELETEs `/wp-json/wp/v2/todo_items/{id}?force=true`
4. On failure → item restored to store, error `Notice` displayed

**Filter Todos**

1. Admin clicks All / Completed / Pending in the `Toolbar.js`
2. `setFilter(filter)` is dispatched — no API call made
3. The active selector (`getTodos`, `getCompletedTodos`, or `getPendingTodos`) returns the correct subset

---

### 5. WordPress-Native Tools Usage

Every part of the implementation uses WordPress-native tools exclusively. No raw `fetch()` calls, no `$wpdb` queries, no manually registered REST routes anywhere.

| Requirement | Tool Used |
|---|---|
| Admin page registration | `add_menu_page()` hooked to `admin_menu` |
| Script enqueuing | `wp_enqueue_script()` + `wp_localize_script()` |
| React rendering | `@wordpress/element` (`createElement`, `render`) |
| UI components | `@wordpress/components` (`TextControl`, `Button`, `Modal`, `Notice`, `Spinner`, `CheckboxControl`, `ConfirmDialog`) |
| State management | `@wordpress/data` custom registered store |
| HTTP communication | `@wordpress/api-fetch` with nonce middleware — exclusively |
| Authentication | `wp_create_nonce('wp_rest')` + `apiFetch.createNonceMiddleware()` |
| Data persistence | Custom Post Type (`todo_item`) with `show_in_rest: true` |
| Asset compilation | `@wordpress/scripts` (webpack) |

---

### 6. Synchronisation with Task 1

Because both the front-end block (Task 1) and the admin dashboard (Task 2) use the same Custom Post Type, the same REST endpoints, and the same nonce-authenticated `@wordpress/api-fetch` layer, synchronisation is guaranteed at the **database level** — there is no mirroring, no webhooks, and no manual sync logic required.

| Scenario | Result |
|---|---|
| Admin adds a todo | New CPT post created → visible on front end on next page load |
| Admin deletes a todo | CPT post deleted → gone from front end on next page load |
| Admin edits a todo | CPT post updated → reflected on front end on next page load |
| Front-end user adds a todo | New CPT post created → visible in admin on next fetch |
| Front-end user completes a todo | `_todo_complete` meta updated → reflected in admin on next fetch |

> **Optional live sync:** For real-time same-session sync (admin and front end open simultaneously in separate tabs), a polling mechanism can be added — `setInterval(() => dispatch('todo-manager').fetchTodos(), 15000)` — refreshing the store every 15 seconds with no additional infrastructure.

---

### 7. Security & Permissions

| Concern | Implementation |
|---|---|
| Admin page access | Restricted to `manage_options` capability via `add_menu_page()` |
| REST write access | Enforced by CPT `capability_type` — requires `edit_posts` minimum |
| Request authentication | Every `apiFetch` call carries a nonce verified by WordPress REST API |
| Input sanitisation | Handled natively by the CPT REST controller — no manual sanitisation needed |
| Nonce wiring | `wp_create_nonce('wp_rest')` in PHP → `createNonceMiddleware()` in JS |

---

### 8. Summary

| Concern | Solution |
|---|---|
| Admin page | `add_menu_page()` + React mounted into PHP shell |
| Component architecture | `Toolbar`, `TodoList`, `TodoForm`, `EditModal` |
| State management | `@wordpress/data` custom store with actions and selectors |
| HTTP layer | `@wordpress/api-fetch` with nonce middleware — exclusively |
| Data persistence | Shared CPT (`todo_item`) — same as Task 1 |
| Sync with Task 1 | Single source of truth — same database, same REST endpoint |
| No page reload | All updates handled through store dispatch and optimistic UI |
| Security | Capability checks + nonce on every request |
| Live sync (optional) | 15-second polling via `setInterval` + `fetchTodos` |

---

## Key Architectural Decisions

| Decision | Rationale |
|---|---|
| Custom Post Type over custom DB table | CPT provides a free REST API, nonce auth, capability checks, and pagination — no raw SQL needed |
| Interactivity API for Task 1 front end | WordPress-native reactive UI for public pages — does not require React or the block editor to be loaded |
| `@wordpress/data` for Task 2 admin | Native Redux-style store with `useSelect`/`useDispatch` — the same system WordPress core uses internally |
| Single plugin, shared CPT | One source of truth guarantees sync between front end and admin without any extra sync logic |
| `@wordpress/api-fetch` exclusively | Handles nonce, authentication, and REST root URL automatically — no raw `fetch()` anywhere |
| Optimistic UI throughout | Instant feedback on every interaction; state rolls back cleanly if the API call fails |
