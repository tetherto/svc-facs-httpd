# svc-facs-httpd

HTTP server facility for `bfx-svc-boot-js` workers, built on [Fastify](https://fastify.dev). The worker collects plugins, decorators, hooks and routes on the facility, then starts the server once.

## Install

```sh
npm install @tetherto/svc-facs-httpd
```

## Usage

Register the facility in the worker's `init()`, add the routes after the facilities have started, then start the server. The sample shows only the parts of a worker class that use the facility:

```js
const WrkBase = require('@bitfinex/bfx-wrk-base')
const async = require('async')

class MyWorker extends WrkBase {
  init () {
    super.init()

    this.setInitFacs([
      ['fac', '@tetherto/svc-facs-httpd', 'h0', 'h0', { port: this.ctx.port }, 0]
    ])
  }

  _start (cb) {
    async.series([
      next => { super._start(next) },
      async () => {
        const httpd = this.httpd_h0

        httpd.addRoute({
          method: 'GET',
          url: '/health',
          handler: async () => ({ status: 'ok' })
        })

        await httpd.startServer()
      }
    ], cb)
  }
}
```

The facility is available on the worker as `httpd_<label>`, which is `httpd_h0` above.

### Facility options

Passed as the options object in `setInitFacs`:

| Option | Description |
|---|---|
| `port` | Port to listen on. Takes precedence over `port` in the config file. |
| `host` | Host to bind to. Takes precedence over `host` in the config file. |
| `logger` | Fastify `logger` option, a boolean or a pino options object. |
| `trustProxy` | Fastify `trustProxy` option. |
| `bodyLimit` | Fastify `bodyLimit` option, the maximum request body size in bytes. |
| `staticRootPath` | Directory to serve with `@fastify/static`. Static files are served only when it is set. |
| `staticPrefix` | `@fastify/static` `prefix` option. |
| `staticConstraints` | `@fastify/static` `constraints` option. |
| `staticOn404File` | File inside `staticRootPath` sent as HTML with status 404 for unknown routes. Used only with `staticRootPath`. |
| `addDefaultRoutes` | Adds `GET /echo?value=<string>`, which responds with `{ "value": "<string>" }`. |
| `errorHandler` | Fastify error handler. Same as calling `addErrorHandler`. |

## Configuration

The facility reads `config/facs/httpd.config.json` from the worker root, keyed by the facility namespace (`h0` above). An environment-specific `config/facs/<env>.httpd.config.json` takes precedence when present. The file and the namespace entry must exist, the entry can be empty.

Sample `config/facs/httpd.config.json`:

```json
{
  "h0": {
    "host": "0.0.0.0",
    "port": 3000
  }
}
```

| Key | Description |
|---|---|
| `host` | Host to bind to. With no host at all Fastify listens on `localhost` only. |
| `port` | Port to listen on. |

## Methods

Everything is collected in memory and applied when the server starts, so all `add*` calls must happen before `startServer()`. After that they throw `ERR_FACS_SERVER_HTTP_ALREADY_INITED`.

| Method | Description |
|---|---|
| `addPlugin([plugin, opts])` | Registers a Fastify plugin with `server.register(plugin, opts)`. |
| `addDecorator([name, value, dependencies])` | Adds a decorator with `server.decorate(name, value, dependencies)`. |
| `addHook(name, handler)` | Adds a Fastify hook, such as `onRequest` or `onResponse`. |
| `addRoute(route)` | Adds a route. `route` is a Fastify route options object. |
| `addErrorHandler(handler)` | Sets the Fastify error handler. |
| `startServer()` | Creates the Fastify instance, applies everything above and starts listening. A second call fails with `ERR_FACS_SERVER_HTTP_CREATE_DUP`. |

Decorators, hooks and the error handler are set on the root Fastify instance before any plugin loads, so a decorator cannot depend on something a plugin adds. Routes are registered after all plugins. A route sees what a plugin adds only when the plugin is wrapped with `fastify-plugin`, as `@fastify/formbody` and `@fastify/sensible` are.

After `startServer()` the Fastify instance is available as `server` on the facility. The server is closed when the facility stops.
