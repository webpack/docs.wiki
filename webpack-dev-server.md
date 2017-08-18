The _webpack-dev-server_ is a little Node.js [Express](http://expressjs.com/) server, which uses the _[[webpack-dev-middleware]]_ to serve a _webpack bundle_. It also has a little runtime which is connected to the server via [Sock.js](http://sockjs.org). 

The server emits information about the compilation state to the client, which reacts to those events. You can choose between different modes, depending on your needs. 

Let's say you have the following config file (`webpack.config.js`):

```javascript
var path = require("path");
module.exports = {
  entry: {
    app: ["./app/main.js"]
  },
  output: {
    path: path.resolve(__dirname, "build"),
    publicPath: "/assets/",
    filename: "bundle.js"
  }
};
```
You have an `app` folder with your initial entry point that _webpack_ will bundle into a `bundle.js` file in the `build` folder.

**NOTE:** The webpack dev server is a separate NPM package. You can install it with: `npm install webpack-dev-server`.

## Content Base
The _webpack-dev-server_ will serve the files in the current directory, unless you configure a specific content base. 

```sh
$ webpack-dev-server --content-base build/
```

Using this configuration, _webpack-dev-server_ will serve the static files in your `build` folder. It'll watch your source files, and recompile the bundle whenever they are changed. 

This modified _bundle_ is served from memory at the relative path specified in `publicPath` (see [API](#api)). It will not be written to your configured `output` directory. Where a _bundle_ already exists at the same URL path, the _bundle_ in memory takes precedence (by default).

Using the configuration above, the _bundle_ is available at `localhost:8080/assets/bundle.js`.
 
To load your bundled files, you will need to create an `index.html` file in the `build` folder from which static files are served (`--content-base` option).  Here's an example:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Document</title>
</head>
<body>
  <script src="assets/bundle.js"></script>
</body>
</html>
```

By default, go to `localhost:8080/` to launch your app. In this example's configuration (with `publicPath`), go to `localhost:8080/assets/`.

## Automatic Refresh

The _webpack-dev-server_ supports multiple modes to automatically refresh the page:

* **Iframe mode** (page is embedded in an `iframe` and reloaded on change)
* **Inline mode** (a small webpack-dev-server client entry is added to the bundle which refreshes the page on change)

Each mode also supports **Hot Module Replacement**. In Hot Module Replacement, the bundle is notified that a change happened.  Rather than a full page reload, a Hot Module Replacement runtime could then load the updated modules and inject them into a running app.

### Iframe mode
No additional configuration is needed to use the iframe mode. Just navigate the browser to `http://«host»:«port»/webpack-dev-server/«path»`. 

With the above configuration: `http://localhost:8080/webpack-dev-server/index.html`.

* No configuration change needed.
* Nice information bar on top of your app.
* URL changes in the app are **not** reflected in the browser's URL bar.

### Inline mode
To use the inline mode, either

* specify `--inline` on the command line. 
* specify `devServer: { inline: true }` in your `webpack.config.js`

This adds the webpack-dev-server client entry point to the webpack configuration. There is no change in the URL required. Just navigate to `http://«host»:«port»/«path»`. 
  
With the above configuration: `http://localhost:8080/index.html`.

* Config option or command line flag needed.
* Status information in the console and (briefly) in the browser's console log.
* URL changes in the app are reflected in the browser's URL bar.


#### Inline mode with Node.js API

There is no `inline: true` flag in the webpack-dev-server configuration, because the webpack-dev-server module has no access to the webpack configuration. Instead, the user must add the webpack-dev-server client entry point to the webpack configuration.

To do this, simply add the following to all entry points: `webpack-dev-server/client?http://«path»:«port»/` 

With the above configuration:

``` js
var config = require("./webpack.config.js");
config.entry.app.unshift("webpack-dev-server/client?http://localhost:8080/");
var compiler = webpack(config);
var server = new WebpackDevServer(compiler, {...});
server.listen(8080);
```


#### Inline mode in HTML

There is also the option to add a reference to the webpack-dev-server client script to the HTML page:

```html
<script src="http://localhost:8080/webpack-dev-server.js"></script>
```


### Hot Module Replacement
To enable Hot Module Replacement with the webpack-dev-server specify `--hot` on the command line. This adds the `HotModuleReplacementPlugin` to the webpack configuration.

The easiest way to use Hot Module Replacement with the webpack-dev-server is to use the inline mode.


#### Hot Module Replacement with Inline mode on CLI

Nothing more is needed. `--inline --hot` does all the relevant work automatically. The CLI of the webpack-dev-server automatically adds the special `webpack/hot/dev-server` entry point to your configuration.
 
Just navigate to `http://«host»:«port»/«path»` and let the magic happen.

You should see the following messages in the browser log:

``` text
[HMR] Waiting for update signal from WDS...
[WDS] Hot Module Replacement enabled.
```

Messages prefixed with `[HMR]` originate from the `webpack/hot/dev-server` module. Messages prefixed with `[WDS]` originate from the webpack-dev-server client.

It's important to specify a correct `output.publicPath` otherwise the hot update chunks cannot be loaded.


#### Hot Module Replacement with node.js API

Similar to the inline mode the user must make changes to the webpack configuration.

Three changes are needed:

* add an entry point to the webpack configuration: `webpack/hot/dev-server`.
* add the `new webpack.HotModuleReplacementPlugin()` to the webpack configuration.
* add `hot: true` to the webpack-dev-server configuration to enable HMR on the server.

With the above configuration:

``` js
var config = require("./webpack.config.js");
config.entry.app.unshift("webpack-dev-server/client?http://localhost:8080/", "webpack/hot/dev-server");
var compiler = webpack(config);
var server = new webpackDevServer(compiler, {
  hot: true
  ...
});
server.listen(8080);
```

### Working with editors/IDEs supporting "safe write"

Note that many editors support "safe write" feature and have it enabled by default, which makes dev server unable to watch files correctly. "Safe write" means changes are not written directly to original file but to temporary one instead, which is renamed and replaces original file when save operation is completed successfully. This behaviour causes file watcher to lose the track because the original file is removed. In order to prevent this issue, you have to disable "safe write" feature in your editor.

* **VIM** - set `:set backupcopy=yes` ([see documentation](http://vimdoc.sourceforge.net/htmldoc/options.html#'backupcopy'))
* **IntelliJ** - **Settings ▶︎ System Settings ▶︎ Synchronization ▶︎ disable `safe write`** (may differ in various IntelliJ IDEs, but you can still use the search feature)

## Proxy

The Webpack dev server makes use of [http-proxy-middleware](https://github.com/chimurai/http-proxy-middleware) to optionally proxy requests to a separate, possibly external, backend server. A sample configuration is below.

```javascript
proxy: {
  '/api': {
    target: 'https://other-server.example.com',
    secure: false
  }
}

// In webpack.config.js
{
  devServer: {
    proxy: {
      '/api': {
        target: 'https://other-server.example.com',
        secure: false
      }
    }
  }
}

// Multiple entry
proxy: [
  {
    context: ['/api-v1/**', '/api-v2/**'],
    target: 'https://other-server.example.com',
    secure: false
  }
]
```

See the [http-proxy-middleware Options documentation](https://github.com/chimurai/http-proxy-middleware#options) for available configuration.

Proxying some URLs can be useful for a variety of configurations. One example is to serve JavaScript files and other static assets from the local development server but still send API requests to an external backend development server. Another example is splitting requests between two separate backend servers such as an authentication backend and a application backend.

### Bypass the Proxy

_(Added in v1.13.0)_ The proxy can be optionally bypassed based on the return from a function. The function can inspect the HTTP request, response, and any given proxy options. It must return either `false` or a URL path that will be served _instead_ of continuing to proxy the request.

For example, the configuration below will not proxy HTTP requests that originate from a browser. This is similar to the `historyApiFallback` option: browser requests will receive the HTML file as normal but API requests will be proxied to the backend server.

```javascript
proxy: {
  '/some/path': {
    target: 'https://other-server.example.com',
    secure: false,
    bypass: function(req, res, proxyOptions) {
      if (req.headers.accept.indexOf('html') !== -1) {
        console.log('Skipping proxy for browser request.');
        return '/index.html';
      }
    }
  }
}
```

### Rewriting URLs of proxy request

_(Added in v1.15.0)_ The request to the proxy can be optionally rewritten by providing a function. The function can inspect and change the HTTP request.

For example, the configuration below will rewrite the HTTP requests to remove the part `/api` at the beginning of the URL.

```javascript
proxy: {
  '/api': {
    target: 'https://other-server.example.com',
    pathRewrite: {'^/api' : ''}
  }
}
```

Note that `pathRewrite` is a feature from http-proxy-middleware, so check out [their docs](https://github.com/chimurai/http-proxy-middleware#http-proxy-middleware-options) for more configuration.

### Proxying local virtual hosts

It seems that `http-proxy-middleware` pre-resolves the local hostnames into `localhost`, you will need the following config to fix the proxy request:

```javascript
var server = new webpackDevServer(compiler, {
  quiet: false,
  stats: { colors: true },
  proxy: {
    "/api": {
      "target": {
        "host": "action-js.dev",
        "protocol": 'http:',
        "port": 80
      },
      ignorePath: true,
      changeOrigin: true,
      secure: false
    }
  }
});
server.listen(8080);
```


## webpack-dev-server CLI

``` sh
$ webpack-dev-server <entry>
```

All _webpack_ [[CLI|cli]] options are valid for the _webpack-dev-server_ CLI too, but there is no `<output>` default argument. For the _webpack-dev-server_ CLI a `webpack.config.js` (or the file passed by the `--config` option) is accepted as well.

There are some additional options:

* `--content-base <file/directory/url/port>`: base path for the content.
* `--quiet`: don't output anything to the console.
* `--no-info`: suppress boring information.
* `--colors`: add some colors to the output.
* `--no-colors`: don't use colors in the output.
* `--compress`: use gzip compression.
* `--host <hostname/ip>`: hostname or IP. `0.0.0.0` binds to all hosts.
* `--port <number>`: port.
* `--inline`: embed the _webpack-dev-server_ runtime into the _bundle_.
* `--hot`: adds the `HotModuleReplacementPlugin` and switch the server to _hot mode_. Note: make sure you don't add `HotModuleReplacementPlugin` twice.
* `--hot --inline` also adds the `webpack/hot/dev-server` entry.
* `--public`: overrides the host and port used in `--inline` mode for the client (useful for a VM or Docker).
* `--lazy`: no watching, compiles on request (cannot be combined with `--hot`).
* `--https`: serves _webpack-dev-server_ over HTTPS Protocol. Includes a self-signed certificate that is used when serving the requests.
* `--cert`, `--cacert`, `--key`: Paths the certificate files.
* `--open`: opens the url in default browser (for webpack-dev-server versions > 2.0).
* `--history-api-fallback`: enables support for history API fallback.
* `--client-log-level`: controls the console log messages shown in the browser. Use `error`, `warning`, `info` or `none`.

### Additional configuration options

When using the CLI it's possible to have the webpack-dev-server options in the configuration file under the key `devServer`. Options passed via CLI arguments override options in configuration file. For options under `devServer` see next section.

Example

``` js
module.exports = {
  // ...
  devServer: {
    hot: true
  }
}
```

## API

``` javascript
var WebpackDevServer = require("webpack-dev-server");
var webpack = require("webpack");
var fs = require("fs");

var compiler = webpack({
  // configuration
});
var server = new WebpackDevServer(compiler, {
  // webpack-dev-server options

  contentBase: "/path/to/directory",
  // Can also be an array, or: contentBase: "http://localhost/",

  hot: true,
  // Enable special support for Hot Module Replacement
  // Page is no longer updated, but a "webpackHotUpdate" message is sent to the content
  // Use "webpack/hot/dev-server" as additional module in your entry point
  // Note: this does _not_ add the `HotModuleReplacementPlugin` like the CLI option does. 

  historyApiFallback: false,
  // Set this as true if you want to access dev server from arbitrary url.
  // This is handy if you are using a html5 router.

  compress: true,
  // Set this if you want to enable gzip compression for assets

  proxy: {
    "**": "http://localhost:9090"
  },
  // Set this if you want webpack-dev-server to delegate a single path to an arbitrary server.
  // Use "**" to proxy all paths to the specified server.
  // This is useful if you want to get rid of 'http://localhost:8080/' in script[src],
  // and has many other use cases (see https://github.com/webpack/webpack-dev-server/pull/127 ).

  setup: function(app) {
    // Here you can access the Express app object and add your own custom middleware to it.
    // For example, to define custom handlers for some paths:
    // app.get('/some/path', function(req, res) {
    //   res.json({ custom: 'response' });
    // });
  },

  // pass [static options](http://expressjs.com/en/4x/api.html#express.static) to inner express server
  staticOptions: {
  },

  clientLogLevel: "info",
  // Control the console log messages shown in the browser when using inline mode. Can be `error`, `warning`, `info` or `none`.

  // webpack-dev-middleware options
  quiet: false,
  noInfo: false,
  lazy: true,
  filename: "bundle.js",
  watchOptions: {
    aggregateTimeout: 300,
    poll: 1000
  },
  // It's a required option.
  publicPath: "/assets/",
  headers: { "X-Custom-Header": "yes" },
  stats: { colors: true },

  https: {
    cert: fs.readFileSync("path-to-cert-file.pem"),
    key: fs.readFileSync("path-to-key-file.pem"),
    cacert: fs.readFileSync("path-to-cacert-file.pem")
  }
});
server.listen(8080, "localhost", function() {});
// server.close();
```

See _[[webpack-dev-middleware]]_ for documentation on middleware options.

Notice that _webpack configuration_ is not passed to `WebpackDevServer` API, thus `devServer` option in webpack configuration is not used in this case. Also, there is no _inline mode_ for `WebpackDevServer` API. `<script src="http://localhost:8080/webpack-dev-server.js"></script>` should be inserted to HTML page manually.

### The `historyApiFallback` option

If you are using the HTML5 history API you probably need to serve your `index.html` in place of 404 responses, which can be done by setting `historyApiFallback: true`. However, if you have modified `output.publicPath` in your Webpack configuration, you need to specify the URL to redirect to. This is done using the `historyApiFallback.index` option:

    // output.publicPath: '/foo-app/'
    historyApiFallback: {
      index: '/foo-app/'
    }

Using rewrites, it is also possible to use this feature to serve static pages:

```js
historyApiFallback: {
    rewrites: [
        // shows views/landing.html as the landing page
        { from: /^\/$/, to: '/views/landing.html' },
        // shows views/subpage.html for all routes starting with /subpage
        { from: /^\/subpage/, to: '/views/subpage.html' },
        // shows views/404.html on all other pages
        { from: /./, to: '/views/404.html' },
    ],
},
```

## Combining with an existing server

You may want to run a backend server or a mock of it in development. You should **not** use the _webpack-dev-server_ as a backend. Its only purpose is to serve static (webpacked) assets.

You can run two servers side-by-side: The _webpack-dev-server_ and your backend server.

In this case you need to teach the webpack-generated assets to make requests to the _webpack-dev-server_ even when running on a HTML-page sent by the backend server. On the other side you need to teach your backend server to generate HTML pages that include `script` tags that point to assets on the _webpack-dev-server_. In addition to that you need a connection between the _webpack-dev-server_ and the _webpack-dev-server_ runtime to trigger reloads on recompilation.

To teach _webpack_ to make requests (for chunk loading or HMR) to the _webpack-dev-server_ you need to provide **a full URL in the `output.publicPath`** option.

To make a connection between _webpack-dev-server_ and its runtime best, use the _inline mode_ with `--inline`. The _webpack-dev-server_ CLI automatically includes an entry point which establishes a WebSocket connection. (You can also use the _iframe_ mode if you point `--content-base` of the _webpack-dev-server_ to your backend server.  **If you need a websocket connection to your backend server**, you'll have to use iframe mode.

When you use the _inline mode_ just open the backend server URL in your web browsers. (If you use the _iframe mode_ open the `/webpack-dev-server/` prefixed URL of the _webpack-dev-server_.)

Summary and example:

* _webpack-dev-server_ on port `8080`.
* backend server on port `9090`.
* generate HTML pages with `<script src="http://localhost:8080/assets/bundle.js">`.
* webpack configuration with `output.publicPath = "http://localhost:8080/assets/"`.
* when compiling files for production, use `--output-public-path /assets/`.
* _inline mode_:
  * `--inline`.
  * open `http://localhost:9090`.
* or _iframe mode_:
  * _webpack-dev-server_ `contentBase = "http://localhost:9090/"` (`--content-base`).
  * open `http://localhost:8080/webpack-dev-server/`.

Or use the proxy option...