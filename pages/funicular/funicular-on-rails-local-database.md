---
keywords: documentation
layout: page
tags: [Rails, Funicular]
title: "Funicular on Rails: Local Database (SQLite)"
sidebar: picoruby_sidebar
permalink: funicular-on-rails-local-database
folder: funicular
---

Funicular can provide a real relational database inside the browser: **SQLite,
compiled to WebAssembly, queried from Ruby with an ActiveRecord-flavored
API**. Reads are instant and synchronous --- no spinner, no network:

```ruby
Post.local.where(published: true).order(created_at: :desc).limit(10).each do |post|
  # instant, synchronous -- this never touches the network
end
```

The subsystem is **disabled by default**; an application that does not opt in
remains REST-only and never opens SQLite, IndexedDB, or Web Locks.

> **Requirements**: the local database needs **Funicular 0.5.0 or later**
> and, on the npm side, **`@picoruby/wasm-wasi` 4.0.3 or later**.

## Mental model

**The Rails server is the source of truth. The local database is a
structured, queryable replica plus a home for client-only data.**

Every row in the local database belongs to one of two categories:

- **Replica data** --- a local copy of rows that live in your Rails database.
  It arrives via the REST API you already have. Losing it costs nothing but a
  refetch; it exists so that reads are instant and relational.
- **Client-only data** --- drafts, local preferences, unsent form state.
  It exists nowhere but this browser, so it is persisted more aggressively
  and never dropped because of anything the server does.

Physically these are two separate SQLite databases, each snapshotted
independently to IndexedDB. You never open or manage them yourself; model
declarations decide where a model's table lives.

One lexical rule runs through the whole API:

- **The bare class talks to the model's source of truth.** For replica
  models that is the server, so the bare class speaks REST: `Post.all { }`,
  `Post.find(id) { }` --- asynchronous, callback-based, `(result, error)`.
- **`.local` is the local database view.** `Post.local.where(...)` is
  instant and synchronous, but possibly stale --- writing `.local` is how
  you acknowledge "this may be a cache".

For `storage :local` models the local database IS the source of truth, so
the `.local` prefix is optional there: `Draft.where(...)` ==
`Draft.local.where(...)`.

## Enabling the feature

Opt in on the Rails side, and declare how browser storage is isolated ---
both are mandatory:

```ruby
# config/initializers/funicular.rb (Rails)
Funicular.configure do |config|
  config.local_database = true
  config.application_id = "my_app"        # default: "funicular"
  config.user_key = ->(controller) {
    controller.current_user&.storage_key  # a stable, non-reusable id (UUID column is ideal)
  }
end
```

An application with no user accounts can deliberately share one anonymous
namespace instead:

```ruby
Funicular.configure do |config|
  config.local_database = true
  config.anonymous_only = true
end
```

Enabling the feature without exactly one of these identity declarations
fails during Rails startup. Snapshots are namespaced per application and
per user, so when user B signs in on a machine where user A never logged
out, user B's boot opens user B's namespace and never sees user A's drafts.
The framework also tracks a **session epoch** that rotates on every
login/logout; a tab whose session changed underneath it discards the
response, stops writing, and reloads (override with
`config.on_session_change`).

## Quick start

```ruby
# app/funicular/models/post.rb
class Post < Funicular::Model
  # Nothing to declare: attributes, endpoints, and associations
  # (post.user, post.comments) come from the server schema.
end

# app/funicular/models/draft.rb
class Draft < Funicular::Model
  storage :local do
    migrate 1 do |t|
      t.string  :title
      t.text    :body
      t.integer :post_id
      t.timestamps
    end
  end
end

# app/funicular/components/blog_index_component.rb
class BlogIndexComponent < Funicular::Component
  def initialize_state
    { posts: [] }
  end

  def component_mounted
    watch(:posts) { Post.local.where(published: true).order(created_at: :desc) }
    Post.all { |_posts, error| patch(error: error) if error }
  end

  def render
    div do
      state[:posts].each { |post| component PostRow, post: post }
    end
  end
end
```

What happens here:

1. `Post` is an ordinary schema-loaded model. With the local database
   enabled, the default `storage :replica` gives it a table auto-created
   from the schema your Rails server already delivers.
2. `Post.all { ... }` fetches from REST as it always has; the framework
   additionally upserts every fetched row into the replica table
   (**fetch-through**).
3. `watch(:posts)` binds `state[:posts]` to a local query. Whenever the
   `posts` table changes --- a fetch landed, a write went through --- the
   block re-runs and the component re-renders.

## Declaring models

### `storage` --- where the model's data lives

```ruby
storage :replica     # default; you do not write this
storage :ephemeral
storage :local
```

- **`:replica`** (default). Backed by a local table derived from the server
  schema. REST results flow into it automatically. The table is dropped and
  rebuilt whenever the server schema changes --- replicas are disposable by
  design.
- **`:ephemeral`**. No local table, nothing written to disk; the model is
  REST-only, exactly like classic Funicular. Use this for sensitive models
  whose data must not rest in browser storage (authentication/session
  models are the canonical case).
- **`:local`**. Client-only table, declared with `migrate` blocks (below).
  No server schema, no REST integration; writes are local and synchronous.

Table names derive from the class name with naive pluralization
(`Post` -> `posts`, `Category` -> `categories`); irregular names must be
declared with `table_name "people"`.

### Associations

```ruby
post.user       # -> User.local.find_by(id: post.user_id)
post.comments   # -> Comment.local.where(post_id: post.id), chainable
```

Associations are local-query sugar over the `<name>_id` convention and
always read locally --- an instance you are holding already came out of the
local database, so its neighborhood reads locally too. The classic N+1
concern barely applies: each "+1" is a microsecond query against local
memory.

#### Derived from the server

You rarely declare them. `Funicular::Schema.build` reads the ActiveRecord
reflections of the model and sends every `belongs_to` whose foreign key is
one of the attributes you expose. The client defines the readers from it:

```ruby
# Rails: class Comment < ApplicationRecord; belongs_to :post; end
# Schema: the attributes include "post_id"

class Comment < Funicular::Model; end   # comment.post is defined
class Post < Funicular::Model; end      # post.comments is defined too
```

The rules:

- A `belongs_to` derives when its foreign key is an exposed attribute. The
  key is public already, so the schema reveals only the class it points at.
- The inverse `has_many` derives on the target when the foreign key follows
  the convention (`post_id` -> `Post`). Its name is the child's table name
  (`comments`). A key like `author_id` -> `User` derives no inverse.
- Both ends must be replica models that the client carries. The match is by
  class name: Rails `Post` finds the client class `Post`. A `storage :local`
  or `storage :ephemeral` model never takes part.
- A derived association always yields. A hand-written declaration wins. So
  does an attribute or a method of the same name, public or private.
- An entry of the model's own schema outranks an inverse derived from
  another model. The order in which the schemas arrive does not matter.
- A polymorphic `belongs_to` and a composite foreign key do not derive.
- An app without the local database derives nothing.

In development, the console says why an association did not derive:

```
[Funicular] Comment: association :author not derived (the client carries no model User)
```

On the Rails side, the `associations:` keyword of `Schema.build` is the
escape hatch:

```ruby
Funicular::Schema.build(Comment, attributes: { ... },
  associations: {
    "author"  => nil,                                   # hide a derived one
    "replies" => { kind: "has_many", class_name: "Comment",
                   foreign_key: "parent_id" }           # by hand
  })

Funicular::Schema.build(Comment, attributes: { ... }, associations: false)   # none
```

#### Declared in the class

Declare an association yourself when the names differ from these defaults
(a client `Article` for the Rails `Post`, say), or on a `storage :local`
model:

```ruby
class Draft < Funicular::Model
  belongs_to :post
  has_many :attachments, class_name: "DraftFile", foreign_key: :draft_id
end
```

`class_name:` and `foreign_key:` are supported; `through:`, eager loading,
and polymorphic associations are not (v1).

A client test that stubs a schema by hand gets only the associations that
the stub lists under `"associations"`. Keep the entry in the stub, or
declare the association in the class.

### `storage :local do ... end` --- table shape and evolution

The table IS the fold of its numbered `migrate` blocks: block 1 creates it,
and every later change is simply the next block. There is no separate
schema declaration to keep in sync.

```ruby
storage :local do
  migrate 1 do |t|
    t.string :title
    t.string :body
    t.timestamps
  end
  migrate 2 do |t|
    t.rename :body, :content            # destructive steps are ordinary steps
    t.string :status, default: "draft"  # in later blocks this is ADD COLUMN
  end
end
```

Builder vocabulary: `t.string` / `t.text` / `t.integer` / `t.float` /
`t.boolean` / `t.datetime` (options: `default:`, `null:`), `t.timestamps`,
`t.index` / `t.remove_index`, `t.rename`, `t.remove`, and `t.execute "..."`
as the raw-SQL escape hatch. Every table gets an implicit
`id INTEGER PRIMARY KEY`. Booleans map to 0/1 and `datetime` to UTC ISO
8601 TEXT, converted at the Ruby boundary by one shared codec.

Migrations apply per table on boot, inside one transaction; failure rolls
back --- user data is never left half-migrated. Three reset mechanisms
exist for when "throw it away" is the right tool:

- **Development auto-reset**: a failing migration in development drops and
  rebuilds the table with a console warning. Never in production.
- **`migrate 4, reset: true do ... end`**: a new baseline (a complete table
  definition, not a diff). Clients below it are rebuilt from scratch; older
  blocks may be deleted from the code. This doubles as history squashing.
- **`Draft.reset_local`**: drop and rebuild right now --- for a "clear
  local data" button or console debugging.

## Querying

`where`, `order`, `limit`, and `offset` build a lazy, chainable Relation;
SQL executes once, when you materialize it.

```ruby
Post.local.where(done: false)                      # equality
Post.local.where(id: [1, 2, 3])                    # IN
Post.local.where(created_at: t1..t2)               # range (BETWEEN)
Post.local.where("published_at < ?", now_iso8601)  # raw SQL fragment

Post.local.order(:pinned, created_at: :desc).limit(20).offset(40)
```

Edge semantics are pinned down ActiveRecord-style: `where(x: nil)` emits
`IS NULL`, `where(id: [])` is an always-empty relation, unknown column
names raise instead of reaching SQL, and multiple `where` calls AND
together.

Materializers:

```ruby
relation.each { |m| ... }   # enumerate model instances
relation.to_a               # array of instances
relation.first              # instance or nil (adds LIMIT 1)
relation.count              # SELECT COUNT(*)
relation.exists?            # SELECT 1 LIMIT 1

Post.local.find(42)         # instance, or raises Funicular::RecordNotFound
Post.local.find_by(id: 42)  # instance or nil
```

Rows come back as instances of your model class --- the same class the REST
mapper returns --- with attribute readers, validations, and associations.

`JOIN`, `OR`, `GROUP BY`, and everything else SQL can do remain available
through the raw handles. After a raw **write**, tell the framework so
watches fire and persistence is scheduled:

```ruby
Funicular::DB.local.execute("UPDATE drafts SET title = TRIM(title)")
Funicular::DB.notify_changed(Draft)
```

## Writing data

### Replica models: writes go through the server

The server owns replica data, so writes keep their existing REST form ---
and the local replica follows automatically (**write-through**):

```ruby
Post.create({ title: "Hello" }) do |post, error|
  # the server's authoritative row was upserted into the replica;
  # every watch on Post has already re-rendered
end

post.update(title: "Edited") do |post, error| ... end  # post = updated instance
post.destroy do |ok, error| ... end                    # ok = true on success
```

The framework applies the server's **response** (not your request) to the
replica, so the local copy reflects what the server actually stored ---
defaults, callbacks, and normalizations included.

A row writes only the attributes it carries. A resource usually has more
than one representation (an index summary without the body, a show detail
without the excerpt), and each one merges into the single replica row
instead of blanking the columns it omits. An attribute the server sends as
`null` is written as NULL.

A server-side validation failure (`render json: { errors: record.errors },
status: :unprocessable_content`) lands on the record's `errors` and is
yielded as a `Funicular::Model::Errors`, like a client-side one. See
[Forms & Validation](/funicular-on-rails-forms#server-side-validation-errors).

### Conditional GET: the replica as an HTTP cache

A manual fetch revalidates rather than re-downloads. A replica model
remembers the `ETag` of every GET it made (in the replica database, so per
user namespace and gone with `wipe`) and sends `If-None-Match` next time.
A `304 Not Modified` is answered from the replica rows the previous
response listed: no write, no change event, no re-render. In development
the console shows `[Funicular::HTTP] GET /posts 304 -> replica`.

Rails serves the 304 with no controller code (`Rack::ETag` and
`Rack::ConditionalGet`). Add `stale?` to skip the query and the rendering
too:

```ruby
def index
  posts = Post.published
  render json: posts.map { |p| post_json(p) } if stale?(posts)
end

def show
  post = Post.find(params[:id])
  render json: post_json(post) if stale?(post)
end
```

The replica trusts a 304: it keeps the rows that it holds. An `ETag` from
`stale?` must thus change with every change of the response. The `ETag` of
a relation changes with the count and the newest `updated_at` of its rows,
so it sees a deleted row. It does not see a value that the JSON takes from
another record. Add that record to the `ETag`:

```ruby
# The JSON of a comment holds the display name of its author.
def index
  comments = @post.comments.includes(:user)
  authors = User.where(id: @post.comments.select(:user_id))
  render json: comments.map { |c| comment_json(c) } if stale?(etag: [comments, authors])
end
```

If you cannot name every source of the response, do not call `stale?`.
`Rack::ETag` computes the `ETag` from the body, so it is always correct.

A response with `Cache-Control: no-store` is never remembered. Ephemeral
models and apps without the local database keep the unconditional GET.
When a representation depends on who is asking, add `etag { current_user&.id }`
to the controller so two users never share an ETag.

**One id is one resource.** The replica has one row for each id, and all responses write to that row. A row must have the same value of an attribute in every response that carries it. A summary in `index` and a detail in `show` are correct: each response fills the attributes that it carries. A response whose content changes with the query is not correct. An example is a singular resource `GET /board?tab=a` and `GET /board?tab=b` that both answer with `id: 1`. `Model.local` and `watch` read what the last response wrote. There are two ways out:

- Give each content an id of its own, for example `"board:a"` and `"board:b"`.
- Declare `storage :ephemeral` for that model. It has no replica rows.

**A 304 and the shared row.** A 304 is answered from the rows, and another response can write a row in the meantime: another path, a `create` or an `update`. With Funicular 0.6.0 or later, a write that puts another value where the row had one ends every remembered `ETag` of that table. The next GET of each path is unconditional and gets the body. A `NULL` that gets a value does not end them. An earlier version answers the 304 with what the other response wrote.

**Rows that the server deleted.** The server can delete a row in a way that the page does not see: another user, a job, or a `destroy` whose result a crash lost. With Funicular 0.6.0 or later, a fetch removes such a row from the replica:

- Each path remembers the ids that its last response listed. A row that the path listed before and does not list now leaves the replica, unless another path of the table still lists it.
- A `404` or a `410` on `find`, `reload` or `update` removes that row. On `all`, it removes the rows that the path listed.
- A row of `create` joins the list of the POST path when the app fetched that path before. The next `all` of that path is an unconditional GET.

The framework never fetches on its own, so your fetch is what finds a deleted row. Fetch the path again when the page mounts, and a `watch` shows the result. The rows of a path that the app does not fetch again stay in the replica. The first boot after the upgrade to this version rebuilds the replica empty one time.

> **Breaking change vs Funicular <= 0.4**: every REST callback is now
> uniformly `(result, error)`. `update` and `destroy` used to yield
> `(true/false, data_or_error)`; callsites reading the first argument as a
> boolean must be updated.

There is no local bulk delete for replica models
(`Funicular::DB::ReplicaWriteError`); deletions reach the replica through
write-through `destroy`.

### Local models: writes are local, synchronous, validated

```ruby
draft = Draft.create(title: "untitled", body: "")   # returns the instance
draft.update(body: "...")                           # true/false (validations)
draft.errors                                        # standard validation errors
draft.destroy                                       # true
Draft.where("updated_at < ?", cutoff).delete_all    # bulk delete
```

No blocks --- these cannot fail like a network call can. Validation
failures report through `valid?`/`errors` exactly like the REST mapper.
`created_at`/`updated_at` (via `t.timestamps`) are maintained
automatically.

## Reactivity: `watch`

`watch` binds a state key to a Relation. The block runs once immediately,
and re-runs (patching the key and re-rendering) whenever the underlying
table changes --- fetch-through, write-through, local write, or wipe:

```ruby
def component_mounted
  watch(:todos) { Todo.local.where(done: false).order(:id) }
end
```

Subscriptions die with the component; unmount cleans up automatically.
Change events fire only after the surrounding transaction commits, at most
once per changed table per transaction, and are never delivered inside
another component update. For derived values (counts, combined queries),
use the primitive plus an ordinary `patch`:

```ruby
def component_mounted
  @sub = Todo.on_change { patch(open_count: Todo.local.where(done: false).count) }
  patch(open_count: Todo.local.where(done: false).count)
end

def component_will_unmount
  Todo.off_change(@sub)
end
```

`render` keeps its existing rule: it reads `state`, nothing else. `watch`
exists so that "state" and "live view of the local DB" are the same thing.

## Persistence and durability

SQLite runs in wasm memory; durability comes from snapshotting each
database into IndexedDB, automatically:

|                        | replica DB                 | local DB                 |
|------------------------|----------------------------|--------------------------|
| Contains               | server-recoverable copies  | unrecoverable user data  |
| Auto-persist (debounced) | ~5 s quiet               | ~500 ms quiet            |
| Extra persist          | on tab hidden              | on tab hidden            |
| On schema mismatch     | dropped and rebuilt        | never dropped; migrated  |

A page reload restores both databases from their last snapshot --- the
replica gives you instant first paint from the previous session's data
(stale until your fetches revalidate it). A crash can lose the seconds
since the last snapshot: browser storage is best-effort, not a transaction
log. **Data the user must never lose should eventually reach the server**;
the local DB is not a substitute for that.

When at least one `storage :local` model is declared, the framework
requests persistent storage (`navigator.storage.persist()`); opt out with
`config.request_persistent_storage = false`. `Funicular::DB.flush` forces a
snapshot right now (rarely needed), and persistence failures are logged and
reported through `config.on_persist_error`.

A page of plain HTTP on a host other than `localhost` does not persist at
all. The browser gives the Web Locks API only to a secure context, and
the page runs `volatile` without it. Use HTTPS or `localhost` to test
persistence. See [Checking the replica in the browser](#checking-the-replica-in-the-browser).

### `config.replica_version`: drop every replica one time

Some changes make the rows of a replica unfit and leave the schema as it
is. Examples:

- A wrong `ETag` kept old values in the replicas.
- A column keeps its name and its type, and its meaning changes.
- Rows that no path lists accumulate.

Set `config.replica_version` on the Rails side for these cases:

```ruby
# config/initializers/funicular.rb
Funicular.configure do |config|
  config.replica_version = "2026-12-15"
end
```

Change the value, and each client rebuilds its replica empty one time, at
its next boot. The value is a String or an Integer. The client compares it
for equality only, so an earlier value has the same effect as a new one.
The default is `nil`.

The `storage :local` data stays. Do not change `application_id` to drop a
replica: that also hides the local data of each user.

The client reads the value at its boot only. A tab that stays open keeps
its replica until a reload. During a rolling deploy, a reload can rebuild
the replica more than one time. The only cost is an empty first paint.

`replica_version` does not erase data for security. An open tab and the
snapshot in IndexedDB keep the rows until the next boot. Use `wipe` for
that (see "Logout" below).

### Multiple tabs: one writer per namespace

Two tabs snapshotting the same name would silently overwrite each other, so
the framework elects a single writer per namespace using a Web Lock. Every
page runs in exactly one of three durability states, decided instantly at
boot:

- **`persistent_writer`** --- the tab holding the lock: restores, persists,
  writes. Exactly one per namespace.
- **`persistent_reader`** --- any additional tab, for the life of the page.
  The replica works fully, but `storage :local` writes raise
  `Funicular::DB::ReadOnlyTabError` --- unrecoverable data is never written
  where it would be silently lost. To write, reload after the writer tab
  has closed.
- **`volatile`** --- Web Locks or IndexedDB unavailable (e.g. blocking
  private modes): everything works, including local writes, but nothing
  persists, and that is announced loudly rather than faked.

### Logout: wiping local data

Namespaces already isolate users, so `wipe` is a cleanup tool, not a
security requirement --- call it when the product wants no trace left on a
shared machine:

```ruby
Funicular::DB.wipe
```

One call drops every table in both databases of the current namespace and
deletes its snapshots. In-flight REST responses are discarded, pending
persists are cancelled, and watches re-render onto empty tables.

## Server-side rendering

Local queries do not exist on the server. If a component's SSR path reaches
one, it raises `Funicular::DB::UnavailableError` --- deliberately loud,
because silently rendering an empty list would defeat SSR and hide the bug.
Components rendered through SSR read their data from state seeded by the
controller (see [SSR & Hydration](/funicular-on-rails-ssr));
`watch`-driven components belong on client-rendered routes.

A hydrated page can still hand its seeded rows to the replica.
`Comment.absorb(state[:comments])` in `component_mounted` applies them as a
fetched collection would (one transaction, one change event), so a `watch`
or `on_change` started right after reads the server-rendered rows instead
of an empty table. The rows must carry the attributes the replica columns
expect (`id` included). `absorb` is a no-op without a replica.

`absorb` also accepts the params of `all`. The rows are then the response of
that path, so a row that the path listed before and does not list now leaves
the replica. An empty Hash names the index without params.

```ruby
Comment.absorb(state[:comments], post_id: post_id)
Post.absorb(state[:posts], {})
```

Give the params only when the page holds every row that `all(params)`
answers. Do not pass an initial empty Array as a response: `absorb` then
removes the rows of that path. Without params, `absorb` only writes the rows.

## Checking the replica in the browser

A replica is easy to misread in DevTools. The page looks the same when the
replica works and when it does not: the fetch fills the list a moment later
in both cases. Use the checks below to know which case you see.

### 1. Make sure that the page persists

The page must be a secure context. The browser gives the Web Locks API only
to HTTPS and to `localhost`, and the framework does not persist without it.
A page such as `http://192.168.1.20:3000` runs `volatile`: everything works,
and each reload starts with an empty replica.

- Open the app as `http://localhost:3000`, or use HTTPS.
- From another machine, forward the port: `ssh -L 3000:localhost:3000 <host>`.
- A phone or a tablet on the LAN needs HTTPS.

Type this in the console. The answer must be `true`:

```js
window.isSecureContext
```

With Funicular 0.6.0 or later, a volatile page says so in the console:

```
[Funicular] the Web Locks API is unavailable; this page runs volatile ...
[Funicular] persistent storage is unavailable; this page runs volatile ...
```

The first line is about the secure context. The second line is about
IndexedDB, for example in a private window. In the REPL of the DevTools
extension (see [Debugging](/funicular-on-rails-debugging)),
`Funicular::DB.durability` gives the state of the tab:

| State                | Meaning                                                  |
|----------------------|----------------------------------------------------------|
| `:persistent_writer` | This tab saves the snapshots.                            |
| `:persistent_reader` | Another tab is the writer. This tab restores, but does not save. |
| `:volatile`          | Nothing persists.                                        |

The snapshots are in IndexedDB: **Application** > **IndexedDB** >
`funicular` > `kv`. The keys start with `funicular:snapshot:replica:` and
`funicular:snapshot:local:`.

### 2. Wait for the snapshot before a reload

The framework saves the replica about 5 seconds after the last change, and
when the tab goes to the background. A reload inside those 5 seconds
restores the snapshot before the change. Wait about 10 seconds after a
fetch, then reload.

### 3. Read the Network tab with the cache off

The browser has an HTTP cache of its own. When the framework sends a GET
without `If-None-Match`, the browser can add that header itself. The server
answers 304, the Network tab shows 304, and the browser gives the cached
body to the framework as a 200. So a 304 in the Network tab does not tell
that the replica answered.

Select **Disable cache** in the Network tab. Then the only `If-None-Match`
is the one of the framework:

| Status of the GET | Meaning                                                    |
|-------------------|------------------------------------------------------------|
| 304               | The replica has the `ETag` of this path, and it answered.  |
| 200               | The replica had no `ETag` of this path: a first fetch, a rebuilt replica, or a write that ended the `ETag`. |

The console gives the same answer without that setting. In development,
this line shows only when the framework itself got the 304:

```
[Funicular::HTTP] GET /posts 304 -> replica
```

### 4. See the first paint of the replica

On a fast server the answer arrives before you can see the replica rows.
Make the server slow for a moment:

```ruby
def index
  sleep 5 # for this check only
  posts = Post.published
  render json: posts.map { |p| post_json(p) } if stale?(posts)
end
```

Reload the page. With a replica, the list shows at once and the request is
pending for 5 seconds. Without a replica, the list is empty for 5 seconds.

### 5. Check a row that the server deleted

1. Open the page, and wait about 10 seconds.
2. Delete a row on the server, for example with `bin/rails runner`.
3. Reload the page, with the slow action of step 4.

The deleted row shows for 5 seconds, from the replica. Then the answer
arrives, and the row leaves the list. Reload again: the row does not show
at all, because the snapshot does not have it now.

In the same way, check what your page does when the user clicks such a row
during those 5 seconds. The page must be correct after the answer arrives.

### 6. Check `config.replica_version`

Rails reads an initializer only when the server starts. Restart the server
after you change the value.

1. Select **Disable cache**. Reload, and confirm a 304.
2. Change `config.replica_version`, and restart the server.
3. Reload. The script tag of PicoRuby has `data-funicular-replica-version`
   with the new value, and the GET answers 200.
4. Reload again. The GET answers 304: the rebuild happens one time.

### When the result is not what you expect

| What you see                                   | Probable cause                                  |
|------------------------------------------------|-------------------------------------------------|
| The replica is empty after each reload         | The page is not a secure context, or the reload came before the snapshot. |
| A 304 after a rebuild of the replica           | The HTTP cache of the browser. Select **Disable cache**. |
| A deleted row stays after the fetch            | The `ETag` of the server did not change (see [Conditional GET](#conditional-get-the-replica-as-an-http-cache)), or the app does not fetch that path again. |
| A value stays old after a 304                  | The `ETag` does not cover every source of the response. |
| A new `replica_version` has no effect          | The server did not restart, or the tab was not reloaded. |
| A second tab does not keep its changes         | That tab is a `persistent_reader`. Close the other tabs and reload. |

## Configuration reference

Runtime DB hooks and tuning are optional, in
`app/funicular/initializer.rb`:

```ruby
Funicular::DB.configure do
  config.replica_debounce_ms         = 5000   # default
  config.local_debounce_ms           = 500    # default
  config.request_persistent_storage  = true   # default
  config.on_persist_error            = nil    # ->(error) { ... }
  config.on_boot_error               = nil    # ->(errors) { ... }
  config.on_session_change           = nil    # default: reload the page
end
```

The application/user namespace, the session epoch and `replica_version`
are configured on the Rails side (`Funicular.configure`), not here.

## Limitations (v1)

- **Whole-database snapshots**: persistence cost scales with database size.
  Replicate what your screens need, not your whole warehouse.
- **Memory-bound**: both databases live in wasm memory. Same advice.
- **Binary attributes are not replicated** (they never ride the REST JSON;
  use Blob/object URLs or the Cache API for assets).
- **Replica rows need an `id`** (integer or UUID; keyless models must
  declare `storage :ephemeral`).
- **`JOIN`, `OR`, aggregates** beyond `count`: raw SQL escape hatch only.
- **No optimistic writes** for replica models: a `create`/`update` shows up
  locally when the server confirms it, not before.
- **No reader-to-writer promotion**: a reader tab that needs to write
  reloads once the writer tab is gone.

## Relationship to Stores

The Store layer ([Stores & Realtime](/funicular-on-rails-stores)) is
deprecated since Funicular 0.6.0, and a later release removes it. Use a
`storage :local` model instead. The Stores page has a table that maps each
Store feature to its replacement.

## Further reading

The complete design document --- including boot order, schema
fingerprinting, the session epoch, and every guarantee stated precisely ---
lives in the gem repository:
[docs/local_database.md](https://github.com/picoruby/funicular/blob/master/docs/local_database.md).
