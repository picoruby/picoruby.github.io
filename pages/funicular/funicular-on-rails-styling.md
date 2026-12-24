---
keywords: documentation
layout: page
tags: [Rails, Funicular]
title: "Funicular on Rails: Styling & Advanced"
sidebar: picoruby_sidebar
permalink: funicular-on-rails-styling
folder: funicular
---

This page collects the rest of the toolkit: a **CSS-in-Ruby** DSL for scoped, semantic styles, plus three advanced features --- **error boundaries**, **enter/leave transitions**, and **JavaScript-library integration**. None of them are required to ship a Funicular app, but each one solves a recurring real-world need.

## Styling: the `styles` DSL

Define named styles in a `styles` block at the top of a component --- each bareword line declares one style --- then reference them as methods on `styles` in `render`:

```ruby
class LoginComponent < Funicular::Component
  styles do
    container "min-h-screen flex items-center justify-center bg-gray-100"
    card      "bg-white p-8 rounded-lg shadow-xl w-96"
    title     "text-3xl font-bold text-center mb-8 text-gray-800"
  end

  def render
    div(class: styles.container) do
      div(class: styles.card) do
        h1(class: styles.title) { "Welcome" }
      end
    end
  end
end
```

The class strings are just CSS class names, so the DSL pairs naturally with Tailwind. The benefit is **scoping and semantics**: `styles.card` reads better than a long utility string repeated across render methods, and styles change in one place.

Any name works as a style name --- including names like `display` or `hash` that would collide with Ruby's own methods in a naive implementation --- and resolves identically in the browser and during server-side rendering. Referencing an undeclared style raises immediately (`styles.tyop` is a `NoMethodError` listing the declared names), so typos surface at development time instead of shipping as a missing class.

### Conditional, variant, and combined styles

```ruby
styles do
  # base + conditional: styles.channel_item(true) appends the active classes
  channel_item base: "p-4 hover:bg-gray-700 cursor-pointer",
               active: "bg-gray-700 border-l-4 border-blue-500"

  # variants: pick one by name
  button base: "px-4 py-2 rounded font-semibold",
         variants: { primary: "bg-blue-600 text-white", danger: "bg-red-600 text-white" }
end

def render
  div(class: styles.channel_item(state[:current_id] == 1)) { "General" }
  button(class: styles.button(:primary)) { "Submit" }
  button(class: styles.button(props[:variant] || :primary)) { props[:label] }
end
```

The index form `styles[:button, :primary]` is equivalent to `styles.button(:primary)`; use whichever reads better. Combine styles (and raw strings) with the `|` operator, which drops `nil`s --- ideal for conditional classes:

```ruby
div(class: styles.card | (state[:highlighted] ? "ring-2 ring-blue-500" : nil)) { ... }
```

One rule inside the `styles` block: every bareword is a *declaration*, so you cannot call helper methods there. For computed values, use the explicit form, which receives the builder:

```ruby
styles do |css|
  css.define :brand, "text-[#{BRAND_COLOR}]"
end
```

(Passing a non-String value to a declaration raises with a hint, so an accidental helper call fails loudly rather than defining a phantom style.)

Share styles across components by including a module that calls `styles` in its `included` hook. Prefer semantic names, grouped by purpose, over generic ones.

## Error boundaries

`Funicular::ErrorBoundary` catches errors from its child subtree and renders a fallback instead of crashing the whole app --- like React error boundaries. Place boundaries around **independent features**, not the entire app, so one failure does not take down unrelated UI:

```ruby
component(Funicular::ErrorBoundary,
  fallback: ->(view, error) {
    view.div(class: "p-4 bg-red-50 border border-red-300") do
      view.h3 { "Something went wrong" }
      view.p  { error.message }
      view.button(onclick: -> { Funicular.router.navigate('/') }) { "Go Home" }
    end
  },
  on_error: ->(error, info) {
    puts "[ERROR] #{info[:component_class]}: #{error.message}"
    # report to your error tracker; info has { component_class:, props: }
  }
) do
  component(RiskyComponent)
end
```

Note that the `fallback` proc builds its elements through an explicit `view` argument instead of barewords. This is the one deliberate exception in the DSL: the proc is written in *your* component but runs during the *boundary's* render, so bareword tags would target the wrong component (and raise `RenderContextError`). Any proc handed to another component for rendering follows this rule; procs your own component consumes --- suspense fallbacks, for example --- stay bareword.

`fallback` receives the error; `on_error` receives `(error, info)` for logging or reporting. With no `fallback`, a default styled error message is shown. Give users a recovery action (retry, go home) in the fallback.

The default message shows the class and the message of the exception in development only (Funicular 0.6.0 or later).

### What a boundary catches

A boundary catches these exceptions of the components in its block (Funicular 0.6.0 or later):

- an exception of a render, also when a `patch` of a component in the block starts the render
- an exception of `component_mounted`
- an exception of `component_updated`

The boundary puts the fallback in the place of its whole block. A `patch` that fails this way returns to its caller and does not raise.

A boundary does not catch these exceptions:

- an exception of an event handler
- an exception of a callback that does not render (for example, the block of an HTTP request)

Use `rescue` in the handler or the callback for these.

The console gets each exception that a boundary catches (`console.error`), in every environment. The line is the same as without a boundary: `[Funicular] Chart (render) raised ArgumentError: ...`. Use `on_error` only to send the exception to another place.

A boundary also works when the server renders the page. See [Server-Side Rendering](/funicular-on-rails-ssr#an-exception-in-a-render-on-the-server).

### How the block comes back

The fallback stays while the parent renders the boundary with the same block. It goes when the parent renders the boundary with a changed block: the parent then makes a new boundary and new components in it.

To give the user a retry, change a prop of a component in the block. The `patch` in the fallback is the `patch` of the parent, because the parent writes the lambda:

```ruby
class DashboardComponent < Funicular::Component
  def initialize_state
    { attempt: 1 }
  end

  def render
    component(Funicular::ErrorBoundary,
      fallback: ->(view, error) {
        view.div do
          view.p { "The chart did not load." }
          view.button(onclick: -> { patch(attempt: state[:attempt] + 1) }) { "Try again" }
        end
      }
    ) do
      component(ChartComponent, attempt: state[:attempt])
    end
  end
end
```

A `patch` of the parent that does not change the block keeps the fallback.

### The error page of the router

A page that raises in its render or its mount does not leave an empty screen (Funicular 0.6.0 or later). The router puts an error page in the place of the page. The layouts stay, so the navigation works.

Without a setting, the router uses `Funicular::ErrorPage`:

- In development, it shows the exception, the component it came up in, and a Retry button.
- In the other environments, it shows `Something went wrong.` and a Reload button.

The exception is on the console (`console.error`) in every environment.

Set a component of your own with `router.error_page`:

```ruby
Funicular.start(container: "app") do |router|
  router.error_page(ErrorPage)
  router.layout(AppLayout) do
    router.get("/schedule", to: SchedulePage)
  end
end

class ErrorPage < Funicular::Component
  def render
    div(class: "error-page") do
      p { "This page did not load." }
      button(onclick: props[:retry]) { "Try again" }
    end
  end
end
```

The component gets these props:

| Prop       | Value                                                                  |
|------------|------------------------------------------------------------------------|
| `error`    | The exception                                                          |
| `place`    | The place that reported it, such as `"CellPicker (render)"`, or `nil`  |
| `location` | The path with its query                                                |
| `retry`    | A Proc that mounts the page again                                      |

The `place` is the first place that reported the exception. The code of the callback of a request gives `"the callback of GET /api/tasks"`, also when `component_mounted` waits for that request.

The error page is a component, so it uses bareword tags. A navigation to another page removes it.

The router catches the exceptions of the render and the hooks of a page and its components:

- In the first render and the mount.
- In a later update. A patch from an event handler, a timer, a Cable message or the callback of a request is an update too. Thus a page that loads its data and then renders gets the error page when that render raises.

An `ErrorBoundary` in the page takes the exception first, and the rest of the page stays. The router does not catch an exception of the code of an event handler itself. A layout that raises in its mount stops the application. Use `Funicular::ErrorBoundary` for a part of a page.

## Enter / leave transitions

`add_via` and `remove_via` animate elements in and out using native CSS transitions. Give the element an `id`, render it in its "from" classes, and call the helper:

```ruby
class MessageComponent < Funicular::Component
  def component_mounted
    add_via("message-#{props[:message]['id']}",
            "opacity-0 scale-95", "opacity-100 scale-100", duration: 300)
  end

  def render
    div(id: "message-#{props[:message]['id']}", class: "opacity-0 scale-95 transition-all") do
      p { props[:message]["content"] }
    end
  end
end
```

`remove_via` plays the exit transition, then runs its block --- update state there so the element is removed only after the animation finishes:

```ruby
def handle_delete(id)
  remove_via("message-#{id}", "opacity-100 max-h-screen", "opacity-0 max-h-0", duration: 500) do
    patch(messages: state[:messages].reject { |m| m["id"] == id })
  end
end
```

The two arguments are space-separated class strings: the starting state and the ending state. Define the `transition` properties in your CSS (or via the `styles` DSL); the helpers only toggle classes.

## Integrating JavaScript libraries

For charts, maps, or any existing JS library, use the **delegation model**: Ruby owns the component structure and data; JavaScript owns the DOM inside a container you hand it via a `ref`. Set up in `component_mounted`, tear down in `component_unmounted`:

```ruby
class ChartComponent < Funicular::Component
  def component_mounted
    @chart = JS.global.Chart.new(refs[:canvas], { type: 'bar', data: chart_data })
  end

  def component_unmounted
    @chart&.destroy
  end

  def render
    div(style: "height: 400px") { canvas(ref: :canvas) }
  end
end
```

Always target the library at a `ref`, not a class/id selector (which can conflict), keep business logic in Ruby, and re-sync the library from `component_updated(prev_props, prev_state)` only when the relevant data changed. The two parameters need Funicular 0.6.0 or later.

### File uploads

A file that the user selects is a JavaScript `File`. Read it from the `change` event of the input:

```ruby
def handle_file_select(event)
  file = event.target[:files][0]
  return unless file
  patch(file_name: file[:name].to_s)
  @file = file
end

def render
  input(type: "file", onchange: :handle_file_select)
end
```

**Send the file.** With Funicular 0.6.0 or later, give the file to `Funicular::HTTP` in `form:`. The request is a multipart request, and Rails reads the file from `params` as usual:

```ruby
Funicular::HTTP.post('/api/avatars', form: { name: "Me", avatar: @file }) do |response|
  if response.error?
    patch(error: response.error_message)
  else
    patch(image_url: response.data["url"])
  end
end
```

`Funicular::FileUpload.upload_with_formdata` does the same request and gives the body of the response to its block:

```ruby
Funicular::FileUpload.upload_with_formdata(
  '/api/avatars', fields: { name: "Me" }, file_field: "avatar", file: @file, method: "POST"
) do |result|
  result["error"] ? patch(error: result["error"]) : patch(image_url: result["url"])
end
```

The default `method:` is `"PATCH"`. `Funicular::FileUpload.mount` does nothing in Funicular 0.6.0, and a call is not necessary. In an earlier version, call it one time before `upload_with_formdata`. That version stops the wait after 10 seconds and does not call the block for a slow upload.

**Read the file in Ruby.** No upload is necessary to read a file:

```ruby
bytes = @file.to_binary          # a binary String with the bytes of the file
text  = @file.text.await.to_s    # the content as text
name  = @file[:name].to_s
size  = @file[:size].to_i
type  = @file[:type].to_s        # the MIME type
```

`to_binary` and `await` wait for the browser, as a model call does. `Base64.encode64(bytes)` makes Base64 from the bytes. For a preview of an image, `JS.global[:URL].createObjectURL(@file)` gives an address for `img(src: ...)`.

## In the demo

[funicular-demo](https://github.com/hasumikin/funicular-demo):

- Every component uses the `styles` DSL with Tailwind classes.
- [`error_boundary_demo_component.rb`](https://github.com/hasumikin/funicular-demo/blob/master/app/funicular/components/error_boundary_demo_component.rb) (`/error_demo/boundary`) has a widget that raises in a `Funicular::ErrorBoundary`, with a "Try again" button in the fallback.
- [`error_demo_component.rb`](https://github.com/hasumikin/funicular-demo/blob/master/app/funicular/components/error_demo_component.rb) (`/error_demo`) opens pages that raise in their render, to show the error page of the router.
- [`chat_components/message_component.rb`](https://github.com/hasumikin/funicular-demo/blob/master/app/funicular/components/chat_components/message_component.rb) animates messages in and out with `add_via` / `remove_via`.
- [`settings_component.rb`](https://github.com/hasumikin/funicular-demo/blob/master/app/funicular/components/settings_component.rb) uploads an avatar with `Funicular::FileUpload` (including a FormData submission).
