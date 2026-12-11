---
keywords: documentation
layout: page
tags: [Rails, Funicular]
title: "Funicular on Rails: Components & State"
sidebar: picoruby_sidebar
permalink: funicular-on-rails-components
folder: funicular
---

Components are the building blocks of a Funicular UI. If you have used React, the model will feel familiar: a component is a class with a `render` method, some local **state**, and **props** passed in from its parent. This page walks through building components from scratch, then serves as a reference for the component API.

Everything here lives under `app/funicular/components/` and is compiled into `app.mrb` --- see [Setup](/funicular-on-rails) if you have not wired that up yet.

## Tutorial: a counter, then a list

### A component with state

A component inherits from `Funicular::Component`, defines its initial state in `initialize_state`, and describes its UI in `render`. Inside `render`, HTML tags, child components, forms, styles, resources, and route helpers are all ordinary method calls on the component itself --- no receiver needed:

```ruby
# app/funicular/components/counter_component.rb
class CounterComponent < Funicular::Component
  def initialize_state
    { count: 0 }
  end

  def increment
    patch(count: state[:count] + 1)
  end

  def render
    div do
      p { "Current count: #{state[:count]}" }
      button(onclick: :increment) { "Increment" }
    end
  end
end
```

- `render` takes no arguments (as of Funicular 0.4.0). `self` inside `render` is the component, so you can call your own helper methods, read `@ivars`, and use tags side by side.
- `state` is read-only. Read values explicitly with `state[:count]` or `state.fetch(:count)`.
- `patch(...)` does a **shallow merge** into state and triggers a re-render. Assigning to state directly raises an error --- always go through `patch`.
- An event handler is wired by passing a **Symbol** naming a method (`onclick: :increment`). The method receives the DOM event object.

### Props and child-to-parent callbacks

Split UI into smaller components and pass data down as **props**. Props are immutable inside the child. To let a child talk back to its parent, pass a callback as a prop:

```ruby
# app/funicular/components/todo_item_component.rb
class TodoItemComponent < Funicular::Component
  def handle_delete
    props[:on_delete].call(props[:todo][:id])
  end

  def render
    li do
      span { props[:todo][:text] }
      button(onclick: :handle_delete) { "Delete" }
    end
  end
end

# app/funicular/components/todo_list_component.rb
class TodoListComponent < Funicular::Component
  def initialize_state
    { todos: [{ id: 1, text: "Learn Funicular" }] }
  end

  def handle_delete(id)
    patch(todos: state[:todos].reject { |t| t[:id] == id })
  end

  def render
    ul do
      state[:todos].each do |todo|
        component(TodoItemComponent, todo: todo, on_delete: method(:handle_delete))
      end
    end
  end
end
```

Embed a child with `component(ChildClass, name: value, ...)`. Each keyword is one prop. Here the parent owns the list state and passes `method(:handle_delete)` down; the child invokes it with `props[:on_delete].call(...)`. This "state lives in the parent, children report up" pattern is how siblings coordinate too: lift the shared state to the nearest common parent.

Two keywords are not ordinary props: `key:` and `preserve:`. See [Child components](#child-components) for them, and for the reason to pass `method(:handle_delete)` and not a lambda.

## Reference

### The tag DSL

Common HTML elements are methods on every component. This is the full list:

| Group | Tags |
|---|---|
| Blocks | `div` `p` `pre` `blockquote` `br` `hr` |
| Headings | `h1` `h2` `h3` `h4` `h5` `h6` |
| Inline text | `span` `a` `b` `i` `em` `strong` `small` `mark` `sub` `sup` `data` |
| Lists | `ul` `ol` `li` `dl` `dt` `dd` |
| Tables | `table` `thead` `tbody` `tfoot` `tr` `th` `td` |
| Forms | `form` `input` `textarea` `button` `select` `option` `optgroup` `datalist` `fieldset` `label` |
| Sections | `header` `footer` `nav` `section` `article` `aside` |
| Media | `img` `picture` `figure` `figcaption` `video` `audio` `canvas` `iframe` |

Funicular 0.6.0 added these tags: `b`, `i`, `em`, `strong`, `small`, `mark`, `sub`, `sup`, `pre`, `blockquote`, `figure`, `figcaption`, `picture`, `dl`, `dt`, `dd`, `fieldset`, `optgroup`, `datalist`, `tfoot` and `iframe`. An earlier version needs `tag` for them.

For an element that is not in the list, use the generic `tag`. Examples are `main`, `details`, `summary`, `code`, `time`, `dialog` and custom elements:

```ruby
def render
  tag(:main, class: "content") do
    tag(:details) do
      tag(:summary) { "More" }
      p { "The hidden part." }
    end
    tag("my-widget", data_id: 42)
  end
end
```

These names are not in the list on purpose. An application often has a method with such a name (`summary`, `details`, `code`), and a tag name is reserved.

If you use an off-list tag often, promote it to a bareword by defining a plain method, typically on a shared base class:

```ruby
# app/funicular/components/application_component.rb
class ApplicationComponent < Funicular::Component
  def main(props = {}, &block)
    tag(:main, props, &block)
  end
end

class PageComponent < ApplicationComponent
  def render
    main(class: "page") { h1 { "Hello" } }
  end
end
```

That is the whole extension mechanism: a tag is just a method, so extending the DSL is just defining one. Custom tags work identically in the browser and in server-side rendering.

Three rules to know:

- **Tag names are reserved.** Defining a method named after a built-in tag or DSL helper (`label`, `select`, `form_for`, ...) raises `Funicular::DSLCollisionError` at class-definition time, so a typo cannot silently break a tag. If you really need the name, declare `allow_dsl_override :label` and emit the element with `tag(:label, ...)`.
- **`p` builds a `<p>` element.** Debug-print with `puts value.inspect` inside components. Calling `p` with anything other than an attributes Hash raises with a hint.
- **A local variable shadows the paren-less call form.** After `option = ...`, a bare `option { ... }` refers to the variable (plain Ruby scoping); write `option()` or rename the local.

### Event handlers

Handlers accept a **Symbol**, a **Method**, or a **Proc/Lambda**:

```ruby
button(onclick: :handle_click)             { "Symbol (most common)" }
component(Child, on_x: method(:handle_x))  # Method: passes a bound callback down
button(onclick: -> { patch(open: true) })  { "Proc: inline logic" }
button(onclick: ->(e) { puts e.target[:value].inspect }) { "Proc with event" }
```

With a Symbol or Method, the event object is passed automatically. With a Proc, receive it only if you declare the parameter. Use a Symbol for ordinary handlers, `method(:name)` when handing a callback to a child, and a lambda for short inline logic or to capture a value at render time.

### State

- Define initial state in `initialize_state` (returns a Hash).
- Read with `state[:key]` or `state.fetch(:key)`.
- Update with `patch(key: value)` --- shallow merge, then re-render.
- For nested state, build the new structure yourself with `merge`:

```ruby
patch(user: state[:user].merge(profile: state[:user][:profile].merge(name: new_name)))
```

Prefer flat, normalized, descriptively named state over deep nesting.

### Lifecycle hooks

```
new(props) -> initialize_state -> render -> component_mounted
   -> [state changes -> component_will_update -> render -> component_updated] ...
   -> component_unmounted
```

- `component_mounted` runs after the component is inserted into the DOM --- the place to start subscriptions, load data, or focus an element.
- `component_will_update` runs before each render that `patch` starts.
- `component_updated` runs after each render that `patch` starts. The DOM is up to date then.
- `component_unmounted` runs just before removal --- the place to clean up (unsubscribe, clear timers). Always pair setup in `mounted` with teardown in `unmounted`.

Use these exact names. Funicular ignores a method with another name, for example the React name `componentDidMount`.

### `patch` in a lifecycle hook

The rules in this section are for Funicular 0.6.0 or later. An earlier version ignores a `patch` that arrives during an update.

A hook can call `patch`. Funicular merges the state at once and renders one more time after the hooks. Give such a `patch` a condition:

```ruby
def component_updated
  width = refs[:box][:offsetWidth].to_i
  patch(width: width) unless state[:width] == width
end
```

Without the condition, each render starts the next one. Funicular stops after 50 renders in a row and raises `Funicular::UpdateLoopError`. The message names the component and the keys of the last `patch`.

A hook can also wait. A child that loads its data in `component_mounted` waits for the response. The parent is not in an update at that time. A `patch` on the parent from an event handler renders at once.

`updating?` is true from `component_will_update` to the end of the DOM update. It is false in `component_updated` and in the `component_mounted` of a new child.

### Child components

When a parent renders again, Funicular decides for each child if it is the same child as before. The same child keeps its instance and its state. A new child starts with `initialize_state` and runs `component_mounted` again.

| What changed for the child | Without `preserve` | With `preserve: true` |
|---|---|---|
| The component class | New child | New child |
| A data prop (a String, a number, a Hash, a model) | New child | Same child, renders again |
| Only a lambda or a Proc prop | Same child, renders again | Same child, renders again |
| Nothing | Same child, no render | Same child, no render |

A lambda that you write in `render` is a new object in each render. Funicular 0.6.0 or later does not make a new child for that reason. An earlier version makes a new child in each render of the parent, so the child loses its state.

**Pass `method(:name)` for a callback.** `method(:handle_delete)` is equal in each render, so the child does not render again. A lambda works too, but the child renders again each time the parent renders:

```ruby
component(TodoItemComponent, todo: todo, on_delete: method(:handle_delete))  # no extra render
component(TodoItemComponent, todo: todo, on_delete: ->(id) { remove(id) })   # renders again each time
```

**Use `preserve: true` to keep the state of a child when its data changes.** An editor that keeps its cursor and its draft is an example:

```ruby
component(EditorComponent, document: state[:document], preserve: true)
```

The child gets the new props and renders again. It does not run `initialize_state` or `component_mounted` again, so read the new data from `props` in `render`.

**Use `key:` for the children of a list.** A key tells Funicular which child is which when the list changes its order or its length. Funicular does not pass `key:` to the child as a prop:

```ruby
state[:todos].each do |todo|
  component(TodoItemComponent, key: todo[:id], todo: todo, on_delete: method(:handle_delete))
end
```

A child with another key is a new child. To start a child again on purpose, change its key:

```ruby
component(WizardComponent, key: state[:attempt])
```

`key:` also works on a plain element, for example `li(key: todo[:id])`.

### Refs

Attach `ref: :name` to an element and reach the real DOM node via `refs[:name]` once mounted --- for focus management, text selection, or handing the node to a JavaScript library:

```ruby
class SearchBoxComponent < Funicular::Component
  def component_mounted
    refs[:search]&.focus
  end

  def render
    input(ref: :search, type: "text", placeholder: "Search...")
  end
end
```

See [Styling & Advanced](/funicular-on-rails-styling) for using refs to drive JS
libraries such as Chart.js.

## In the demo

[funicular-demo](https://github.com/hasumikin/funicular-demo) shows these
patterns at scale:

- [`chat_component.rb`](https://github.com/hasumikin/funicular-demo/blob/master/app/funicular/components/chat_component.rb)
  composes child components and lifts shared chat state.
- [`chat_components/`](https://github.com/hasumikin/funicular-demo/tree/master/app/funicular/components/chat_components)
  holds the child components (message list, input, single message) that report
  back to the parent via callbacks.
- [`blog_post_component.rb`](https://github.com/hasumikin/funicular-demo/blob/master/app/funicular/components/blog_post_component.rb)
  uses `component_mounted` to load data when it was not server-rendered.
