---
keywords: documentation
layout: page
tags: [Rails, Funicular]
title: "Funicular on Rails: Debugging"
sidebar: picoruby_sidebar
permalink: funicular-on-rails-debugging
folder: funicular
---

Funicular gives you two complementary debugging tools: an **in-page component highlighter** for seeing which component renders what, and a **Chrome DevTools extension** with IRB in a terminal, `binding.irb`, and a Funicular component inspector.
Both rely on the development (`debug`) runtime build, which is what `picoruby_include_tag` serves in development by default --- so in a standard Rails setup they are ready to use.

This page comes early in the series on purpose: with these tools in place, you can poke at every feature in the following chapters as you read.

## In-page component highlighter

In development, Funicular tags each rendered component with a `data-component` attribute holding its class name. The highlighter draws an outline around those elements so you can see the component boundaries directly on the page.

It ships as `funicular_debug.js` / `funicular_debug.css`, installed by `bin/rails funicular:install` (or `funicular:install:debug_assets`). Add them to your layout in development only:

```erb
<% if Rails.env.development? %>
  <%= javascript_include_tag "funicular_debug", "data-turbo-track": "reload" %>
  <%= stylesheet_link_tag "funicular_debug", "data-turbo-track": "reload" %>
<% end %>
```

Then turn it on by choosing a color in your initializer:

```ruby
# app/funicular/initializer.rb
Funicular.debug_color = "pink"  # "green", "yellow", "pink", "cyan", or nil to disable
```

The highlighter:

- outlines each component in the chosen color (using `outline`, so it never shifts your layout),
- shows a small triangle indicator in the bottom-right corner of each component,
- displays the component's class name and `id` (when present) on hover.

The indicator needs a positioned root element. A root with no `position` of its own gets `position: relative` from the stylesheet. The rule has a specificity of 0, so a `position` that your application sets (inline, by class, or by id) wins. A `fixed`, `absolute` or `sticky` root keeps its layout.

This is the behavior of Funicular 0.6.0 or later. An earlier stylesheet forces `position: relative` on each root and breaks such a layout. The stylesheet is a copy in your application, so run `bin/rails funicular:install:debug_assets` again after you update the gem.

Set `Funicular.debug_color = nil` to disable it. The value is exported to the browser as `window.FUNICULAR_DEBUG_COLOR`, which the highlighter script reads.

## Chrome DevTools extension

The **PicoRuby Debugger** is a Chrome DevTools extension. It adds a
**PicoRuby** panel with these tools:

- **IRB terminal**: IRB of CRuby with Reline, in a terminal (xterm.js) in the
  panel. Completion, colors and multiline input work as in a terminal.
- **`binding.irb`**: stops your Ruby code at that line and starts IRB on its
  binding.
- **Component inspector**: shows the Funicular component tree, and the state
  and the instance variables of each component.

### Requirements

- Chrome 102 or later
- The PicoRuby Debugger 0.3.0 or later
- The debug build of PicoRuby.wasm 4.1.0 or later on the page (Funicular
  0.6.0 or later carries it)

Only the debug build has the debug API. The production (`dist`) build does
not have it. With a release build, the panel shows an error and the terminal
stays inactive. With an older debug build, the panel shows a message in place
of the terminal.

In a Rails app, `picoruby_include_tag` serves `/picoruby/debug/init.iife.js`
in development. After you update the gem, run `bin/rails
funicular:install:wasm`. The task copies the runtime into `public/picoruby/`,
and `irb-gems.json` too: `binding.irb` loads IRB from this file.

If you self-host only the `dist` build or point `production_source` at the
CDN's release build, switch back to the debug build while you debug. Outside
Rails, load the `@debug` dist-tag directly:

```html
<script src="https://cdn.jsdelivr.net/npm/@picoruby/wasm-wasi@debug/dist/init.iife.js"></script>
```

### Installing the extension

Until it is published to the Chrome Web Store, load it unpacked from the PicoRuby repository:

1. Clone `picoruby/picoruby` (the extension lives in
   `mrbgems/picoruby-wasm/debugger/`).
2. Open `chrome://extensions`.
3. Enable **Developer mode** (top-right toggle).
4. Click **Load unpacked** and select the `debugger/` directory.

A **PicoRuby** tab then appears in DevTools whenever a page with a debug-build runtime is open.

### The IRB terminal

Open the **PicoRuby** panel. Press Enter in the terminal to start IRB at the
top level of the page:

```
irb(main):001> 1 + 1
=> 2
irb(main):002> exit
```

Use the commands of IRB, such as `ls` and `help`. Type `exit` to end the
session. IRB does not save the history of the session.

### Stopping your code with `binding.irb`

Add `binding.irb` to an event handler, or to a method that an event handler
calls:

```ruby
def handle_send_message(content)
  return if content.to_s.strip.empty?
  binding.irb   # the code stops here
  @subscription.perform("send_message", { content: content })
end
```

When the code comes to the line, the terminal shows the prompt of IRB. Read
and change the local variables, then type `exit` to continue the code. A
change to a local variable stays after `exit`:

```
irb(#<ChatComponent:0x39...>):001> content
=> "hello"
irb(#<ChatComponent:0x39...>):002> content = content.upcase
=> "HELLO"
irb(#<ChatComponent:0x39...>):003> exit
```

The chat then sends `HELLO`.

The terminal does not show the code around the line, as CRuby's IRB does.
Funicular compiles your code into `.mrb`, so the browser has no source file
to read it from.

While IRB waits for a key, only the stopped code waits. The other parts of
the app continue: Action Cable receives messages, and timers run. The stopped
code does not patch its component until you type `exit`. The terminal shows
the output of the stopped code only. The `puts` of the other parts goes to
the console of the page, as before.

The first `binding.irb` of a page fetches `/picoruby/debug/irb-gems.json`
(5.8 MB, 0.9 MB with gzip). The next sessions of the page start at once.

One session runs at a time. A `binding.irb` in other code waits until you
type `exit`. A badge at the right end of the toolbar of the panel shows the
number of them, such as `1 binding.irb waiting`. If the
PicoRuby panel is not open, `binding.irb` writes a warning in the console of
the page after one second and continues to wait. Open the panel to show the
session.

### Where `binding.irb` works

`binding.irb` can wait only in Ruby code that runs in a task. In a Funicular
app, these places run in a task:

- Event handlers (`onclick:`, `onsubmit:`, `oninput:` and the others), and the
  methods and the lambdas that they call
- Lifecycle hooks (`component_mounted` and the others) and `render`, in the
  browser
- The blocks of model calls (`Post.all { |posts, error| ... }`), of
  `JS.global.setTimeout`, and of Action Cable subscriptions
- The blocks of `each`, `map`, `select`, `times`, `Hash#each` and most other
  iterators
- The top level of `app/funicular/initializer.rb`

### Where `binding.irb` does not work

| Place                                                      | What happens                                                      |
|------------------------------------------------------------|-------------------------------------------------------------------|
| Code that the server runs for SSR                          | `binding.irb` runs in the Rails process. The panel shows nothing. |
| A listener with `sync: true`, and `navigation_guard`       | `RuntimeError: binding.irb cannot wait here`                      |
| A block that a method in C calls (`sort { }`, `index { }`) | `RuntimeError: binding.irb cannot wait here`                      |
| The production build                                       | `NoMethodError`                                                   |
| Code that you call from the IRB session                    | `binding.irb` returns `nil` at once.                              |

**Code that the server runs for SSR.** For a server-rendered page, the
server runs `initialize_state` and `render` in the Rails process. A
`binding.irb` there does not come to the browser. Put `binding.irb` in
`component_mounted` or in an event handler: these run only in the browser.

**A listener with `sync: true`.** The browser needs the result of such a
listener at once, so the listener cannot wait. `binding.irb` raises
`RuntimeError` with the message `binding.irb cannot wait here`, and the rest
of the listener does not run. Funicular calls `navigation_guard`
from a `beforeunload` listener with `sync: true`, so the same applies to it.
Put `binding.irb` in code that the listener does not call.

**A block that a method in C calls.** Some methods are written in C, and the
blocks that they call cannot wait. `Array#sort` with a block and `Array#index`
with a block are two of them. A `binding.irb` in such a block raises
`RuntimeError` with the message `binding.irb cannot wait here`. Put
`binding.irb` before or after the call. `sort_by`, `find` and
`each_with_index` work, so you can use them in place of `sort { }` and
`index { }`.

**The production build.** Only the debug build has `binding.irb`. Remove
`binding.irb` before you deploy.

**Code that you call from the IRB session.** The session already runs in
this task. A second session in the same task cannot start, so `binding.irb`
returns `nil` and the code continues.

### Component inspector

When Funicular runs in debug mode (the case under the development debug build), a **Components** panel appears next to the terminal showing the live component tree.
Click any component to inspect its `@state`, `@props`, child components, and event listeners --- useful for confirming that `patch` produced the state you expect.

## The local database

A replica is easy to misread in DevTools: a page of plain HTTP does not
persist, and the HTTP cache of the browser shows a 304 of its own.
See [Checking the replica in the browser](/funicular-on-rails-local-database#checking-the-replica-in-the-browser).

## In the demo

[funicular-demo](https://github.com/hasumikin/funicular-demo) runs the debug
build in development. Open the PicoRuby panel on it, and watch the state of
each component in the component inspector.

To try `binding.irb`, put it in `handle_send_message` of
[`app/funicular/components/chat_component.rb`](https://github.com/hasumikin/funicular-demo/blob/master/app/funicular/components/chat_component.rb),
just before `@subscription.perform`. Send a message in a channel. IRB starts
in the panel with the message in `content`. Change `content`, type `exit`, and
the chat shows the changed message.
