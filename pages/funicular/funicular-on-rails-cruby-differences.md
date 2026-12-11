---
keywords: documentation
layout: page
tags: [Rails, Funicular]
title: "Funicular on Rails: Differences from CRuby"
sidebar: picoruby_sidebar
permalink: funicular-on-rails-cruby-differences
folder: funicular
---

The code under `app/funicular/` does not run on CRuby. It runs in the browser on PicoRuby.wasm, which is built on mruby. Most Ruby that you write for Rails works there without a change. This page lists the differences that cause the most trouble.

Read this page before you port an application from another front-end framework. Give this page to an AI coding assistant too: it writes CRuby by habit.

## Summary

| Topic | CRuby | PicoRuby.wasm |
|---|---|---|
| Class names | Any name that Rails does not use | `Task`, `Thread`, `File`, `Time`, `Data` and more are built in |
| Libraries | `require`, gems, Bundler | Only the libraries in the runtime |
| Debug print | `p value` | `puts value.inspect` (`p` builds a `<p>` element in a component) |
| Regular expressions | Onigmo syntax | JavaScript `RegExp` syntax |
| Concurrency | Threads | Tasks that switch only when they wait |
| JavaScript values | Not applicable | `JS::Object`, which is not an `Object` |

## Class names that are built in

PicoRuby has classes that CRuby does not have, and some of them have names that an application wants for a model. `Task` is the usual one.

```ruby
class Task < Funicular::Model   # does not work: Task is a built-in class
end
```

The built-in `Task` has the superclass `Object`. The runtime does not let a class change its superclass, so the browser raises `TypeError: superclass mismatch for Task`.

Funicular 0.6.0 or later finds this problem when it compiles. The compiler stops and shows the file and the line. An earlier version compiles the file, and the error comes in the browser console.

These top-level names are the ones that an application is likely to want:

- `Task`
- `Thread`
- `File`
- `Time`
- `Data`
- `Sandbox`
- `Machine`
- `Signal`
- `Random`
- `Range`

There are two ways out.

**Use another class name and keep the table.** `table_name` keeps the name of the local table. `Funicular.load_schemas` ties the class to the schema of the Rails model, so the Rails model keeps its name:

```ruby
# app/funicular/models/task_item.rb
class TaskItem < Funicular::Model
  table_name "tasks"
end

# app/funicular/initializer.rb
Funicular.load_schemas({ TaskItem => "task" }) do
  # ...
end
```

**Put the class in a module of your application.**

```ruby
module MyApp
  class Task < Funicular::Model
  end
end
```

Inside `module MyApp`, the name `Task` is `MyApp::Task`. In a component at the top level, `Task` is the built-in class, so write `MyApp::Task` there.

It is not a problem to open a built-in class again without a superclass (`class String`).

## Libraries

There is no `require` for gems and no Bundler in the browser. The runtime has a fixed set of libraries, and Funicular loads them for you. `JSON`, `Time`, `Regexp`, `Base64` and `Random` are there. `Set`, `Date`, `ERB`, `Struct` and ActiveSupport are not.

The core classes have fewer methods than in CRuby. When a method is missing, the browser console shows a `NoMethodError`. Write the operation with the methods that exist, or define the method in your application.

The runtime of Funicular 0.6.0 has more `Enumerable` and `Array` methods than the runtime of 0.5. Examples are `count`, `sum`, `sort_by`, `group_by`, `none?`, `find_index`, `flat_map`, `each_slice` and `zip`.

This table shows methods that people ask about. The result is from the runtime of Funicular 0.6.0:

| Area | Works | Does not exist |
|---|---|---|
| String | `sub`, `gsub` (with a String, a Regexp or a block), `format`, `ljust`, `start_with?`, `match`, `split` | `unicode_normalize`, `scan` |
| Array and Enumerable | `max`, `min`, `max_by`, `min_by`, `tally`, `partition`, `each_with_object`, and the methods in the paragraph above | |
| Numbers | `Float#round(2)`, `Integer#digits` | |
| Time | `Time.now`, `Time#strftime` | |
| Encoding | `Base64.encode64`, `JSON.parse`, `JSON.generate` | |

For a method that is not in the table, try it in the browser console of a development page, or in a component test.

**`Float#to_s` keeps the fraction.** `320.0.to_s` is `"320.0"`, as in CRuby. JavaScript shows the same number as `320`. A JSON number without a fraction is an Integer in Ruby, and a JSON number such as `320.0` is a Float. To show a Float as a whole number, convert it: `value.to_i.to_s`, or `format("%.0f", value)`.

**No `unicode_normalize`.** Normalize on the server, or call the JavaScript method through a function that you define one time:

```ruby
# app/funicular/initializer.rb
JS.global.eval("globalThis.nfkc = function (s) { return s.normalize('NFKC'); }")

# in a component or a model
key = JS.global.nfkc(text).to_s
```

**The length of a String.** The runtime of Funicular 0.5 has a limit of 1 MiB for one String. A longer String raises `ArgumentError: string too long`, and a response body over the limit stops the application. The runtime of Funicular 0.6.0 has no such limit.

ActiveSupport methods do not exist. Use the plain Ruby form:

| ActiveSupport | Plain Ruby |
|---|---|
| `value.present?` | `!value.nil? && !value.empty?` |
| `value.blank?` | `value.nil? || value.empty?` |
| `array.second` | `array[1]` |
| `hash.symbolize_keys` | `hash.transform_keys(&:to_sym)` |
| `3.days.ago` | `Time.now - 3 * 86400` |

## `p` in a component

In a component, `p` is the tag method for a `<p>` element. For a debug print, use `puts`:

```ruby
puts value.inspect
```

`p` with an argument that is not a Hash of attributes raises an `ArgumentError` with a hint.

## Regular expressions

A `Regexp` in PicoRuby.wasm uses the `RegExp` engine of the browser. Write the pattern in JavaScript syntax. Most simple patterns are the same in the two syntaxes: `\d`, `\w`, `\s`, `\b`, groups, lookbehind and the `i` flag work.

These parts are different:

- `\A` and `\z` raise `ArgumentError: invalid regular expression`. Use `^` and `$`. They match at the start and the end of each line.
- `\h` and POSIX classes such as `[[:alpha:]]` raise the same error. Write `[0-9a-fA-F]` and `[a-zA-Z]`.
- The `x` flag (free spacing) does not work.
- `String#scan` does not exist. Use `match` in a loop, or `split`.
- `$1` is not set after `=~`. Use `match` and read the group by its number: `m = /(\d+)-(\d+)/.match(text)`, then `m[1]`.
- A named group compiles, but `m["year"]` and `m[:year]` raise `TypeError`. Read the group by its number.

`=~`, `match`, `match?` and `gsub` work.

## Tasks, not threads

The browser runs your Ruby in tasks. Each event handler runs as one task. A task runs until it waits. It waits when it does a `fetch` (each model call and each `Funicular::HTTP` call), when it sleeps, and when it awaits a JavaScript Promise. Only then does another task run.

The result is simple rules:

- Code between two waits runs as one piece. No other handler runs in the middle of it.
- A method that calls a model waits for the response. Other event handlers run in that time.
- A long loop without a wait blocks the page.

A lifecycle hook that loads data waits too. See [`patch` in a lifecycle hook](/funicular-on-rails-components#patch-in-a-lifecycle-hook) for what a `patch` does in that time.

## JavaScript values

A JavaScript object is a `JS::Object` in Ruby. Read a property with `[]`. A property that is a string, a number or `null` comes back as a Ruby `String`, `Integer` (or `Float`) or `nil`:

```ruby
value = event.target[:value]            # a Ruby String
count = element[:childElementCount]     # a Ruby Integer
```

`JS::Object` inherits from `BasicObject`, not from `Object`. That has three results:

- A method call with an ordinary name goes to the JavaScript object. This includes names that `Object` has in CRuby, such as `class`, `send`, `hash` and `dup`.
- `nil?`, `is_a?`, `kind_of?`, `respond_to?`, `==`, `to_s` and `inspect` are Ruby methods and work as usual. `respond_to?` does not tell if the JavaScript object has a property.
- Another name that ends in `?` or `!` raises `NoMethodError`.

`patch` converts the JavaScript values that you give it to Ruby values.
