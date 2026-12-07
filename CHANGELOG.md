# Changelog

All notable changes to MVC::Keayl are recorded here. The format groups entries
under Added, Changed, Fixed, and Removed.

## v0.9.4 - 2026-12-07

### Added

- `Application.boot` freezes the `Text::Inflector` rules after the
  initializers run, so an app registers its own words in an initializer:
  `$app.initializer('inflections', -> $app { Text::Inflector.inflections: { ... } })`.
  `Text::Inflector` is now a dependency.
- `MVC::Keayl::Mail` has `date` and `message-id` attributes, and the encoded
  message carries `Date:` and `Message-ID:` headers. A message id not given is
  generated at the sender's domain.
- `add-provides($root, $module, $path)` adds a module to an application's
  `META6.json` `provides`.
- `Adapter::Cro` writes a line for each request event to
  `requests-<pid>.log` when `KEAYL_REQUEST_LOG` names a directory: the request
  received, its body read, the app's response status, the response emitted,
  and the `dispatch.keayl`, `render.keayl`, `compile.keayl`, and
  `sql.active_record` start and end events with their duration, exception, and
  the first 80 characters of the SQL.
- `Notifications.instrument` sends a `<event>.start` notification before it
  runs the block.
- Template and helper module compiles send a `compile.keayl` event, and layout
  renders send a `render.keayl` event with kind `layout`.
- `View.precompile` compiles every template under the view paths. The app
  calls it at boot when `KEAYL_PRECOMPILE_VIEWS` or the `precompile-views`
  config setting is set.

### Changed

- The CLI generators, resource routes, controllers, and the `pluralize` view
  helper use `Text::Inflector` instead of their own plural rules.
- `keayl generate model` names the table the way ORM::ActiveRecord does:
  `LineItem` gets `line_items` instead of `lineitems`, and `Person` gets
  `people` instead of `persons`.
- `keayl new` and the generators write no `use lib` lines. Each generated
  controller, helper, model, mailer, job, and channel is added to the app's
  `META6.json` `provides`, and `keayl new` lists `HomeController` and
  `ApplicationHelper` there. `bin/server` and `bin/dev` start Raku with `-I.`,
  a new `.behave` sets the include path to `.` and `specs/support`, and
  `load-application` adds the app root to the include path. An app's modules
  load from one repository and one `.precomp` store.
- The HAML view handler compiles each template to a callable once and reuses
  it across renders, when the Template::HAML `emit` setting is `direct`.
- Concurrent requests that miss the view cache compile each template and helper
  module once.
- `Adapter::Cro.start` dies when its port cannot be bound.

### Fixed

- A route whose controller is not registered answers `404 Not Found`. It
  raised a type check error in the dispatcher.
- A failed test assertion reports its type as
  `X::MVC::Keayl::Test::AssertionFailed` instead of
  `MVC::Keayl::TestSupport::X::MVC::Keayl::Test::AssertionFailed`.
- `keayl new` writes a `specs/home-spec.raku` that starts and stops its
  `LiveServer` in each example instead of when the file loads.
- `keayl new .` names the app after the current directory. It wrote `.` as
  the app name.
- `keayl routes`, `keayl console`, and the generators print their error when a
  file is missing or has no routes block. They died with a signature error
  from `note`.
- `META6.json` lists `JSON::Fast` in `depends`. It installed only as a
  dependency of `Cro::HTTP`.
- `Mail.encoded` leaves the `Bcc:` header out of the message and ends lines with
  CRLF.

## v0.9.3 - 2026-10-28

### Added

- `storage-routes` declares the blob serving, direct upload, and disk upload
  routes, and `storage-controllers` lists the controllers that serve them.
- `Service.has-public-url` reports whether a storage service's `url` can be
  fetched by a browser. `DiskService` returns `False`.
- `Application.root` and `Application.secret-key-base`. A `secret-key-base`
  initializer sets the controllers' `secret` from the credentials
  `secret-key-base`, falls back to a fixed development value in development and
  test, and refuses to boot in production without one.
- `MVC::Keayl::Middleware::MethodOverride`, included in every application
  through a `method-override` initializer. A `POST` naming `PATCH`, `PUT`, or
  `DELETE` in a `_method` form field or an `X-HTTP-Method-Override` header is
  routed with that method, so the forms `button-to` and `form-with` render
  reach their routes.
- `Request.with-method` returns a copy of a request with a different method.
- `parse-body` is exported from `MVC::Keayl::Params`.

### Changed

- Blob serving controllers read the `signed_id` route parameter, keeping
  `signed-id` as a fallback.
- Signed ids and upload tokens use URL-safe Base64 without padding. Tokens
  issued with standard Base64 still verify.
- `RedirectController` streams the blob when the service has no public URL.
- A mounted dispatcher built without a `secret` uses the host's `secret`.

## v0.9.2 - 2026-09-18

### Added

- Request logging emits a `Started <method> <path>` line when a request begins,
  prefixed with the request ID when one is present, so a request appears in the
  log before its handler runs.

### Changed

- Storage accessors memoize their repository lookup. Reads such as
  `is-attached`, `blob`, `blobs`, `elems`, and `download` on one proxy share a
  single query. `attach`, `detach`, and `purge` refresh the proxy's cache, and a
  fresh accessor call re-reads the repository.

### Removed

- The `docs-src` MkDocs tree. The manual now lives in the keayl.dev site
  repository and is maintained there.

## v0.9.1 - 2026-07-11

### Added

- Multipart form parsing: a `multipart/form-data` request body parses text fields
  and file fields, each file becoming a `{ filename, content, type }` hash whose
  `content` is the raw upload as a `Blob`, so binary uploads reach controller
  parameters byte-for-byte.
- Model and form translation on the i18n backend: `human-attribute-name`,
  `human-model-name`, `translate-error`, `form-label`, `form-placeholder`, and
  `submit-default`, each accepting the model as a class or an instance.

### Changed

- Development defaults to a log level that shows request logging, so a locally
  booted app logs each request without extra configuration. Other environments
  stay silent unless `log-level` is set.

### Fixed

- Class-level controller traits (`is layout`, `is protect-from-forgery`,
  `is filter-parameters`, `is wrap-parameters`, and a class-level `helper-method`
  declaration) were silently dropped when the controller was precompiled in its
  own module. They are now stored on the class itself and survive precompilation.

## v0.9.0 - 2026-06-25

First public release. MVC::Keayl is the web layer of a Rails-style stack for
Raku, pairing with ORM::ActiveRecord for models and Template::HAML for views.

### Added

- Request and Response wrappers over the underlying HTTP server.
- Rack-like middleware stack and endpoint protocol, with built-in middleware for
  static file serving, host authorization, request logging, request IDs, SSL
  redirection, and secure headers.
- Abstract server adapter contract, with a Cro-based default adapter and an
  in-memory test adapter.
- Routes file DSL with resourceful routes, mounts, redirects, path patterns, and
  URL helpers.
- Base controller with per-request state, action dispatch, and filters.
- Inline controller DSL through method and class traits: `is before-action`,
  `is after-action`, `is around-action`, `is rescue-from`, `is helper-method`,
  `is layout`, `is protect-from-forgery`, `is rate-limit`, `is wrap-parameters`,
  `is filter-parameters`, `is add-flash-types`, and
  `is http-basic-authenticate-with`.
- View resolution, pluggable view handlers with a HAML handler, and view caching.
- URL, asset, date/time, form, number, options, tag, and text view helpers.
- Custom view helper modules from `app/helpers`, with an `ApplicationHelper` and
  per-controller `<Name>Helper` loaded into the view context and reloaded on
  change in development.
- Cookie jar with signed and encrypted variants.
- Session abstraction with cookie-backed and server-side stores.
- Flash messages that survive one redirect.
- CSRF authenticity tokens and forgery protection.
- Parameter filtering to redact sensitive values from logs.
- Transport and host security: SSL enforcement, host authorization, and secure
  headers.
- Secrets resolution, credentials, and key derivation.
- Content negotiation with MIME types, `respond-to`, and an API controller base.
- Conditional GET, cache headers, fragment caching, and response streaming.
- Application object with configuration loading, boot, and request dispatch.
- Internationalization with locales and pluralization.
- HTTP authentication helpers.
- Logging, instrumentation and notifications, error reporting, and a developer
  exception page.
- Background jobs with async, inline, test, and database queue adapters, plus
  GlobalID serialization.
- Mailer with file, SMTP, and test delivery, previews, and a delivery job.
- Action Mailbox for routing and ingesting inbound mail.
- Action Text for rich text content.
- Active Storage with services, attachments, variants, and blob serving.
- Cable with channels, connections, in-memory and external pub/sub, and
  broadcasting.
- Live streaming responses.
- Asset pipeline with serving and asset helpers.
- Health check and PWA controllers.
- Mountable engines.
- CLI with code generators and test support utilities.
