# Make a new plugin

When **maison** is starting, it look into a directory and try to load several plugins.
Plugins directory and names are both editable in the config file at lines below:

```yaml
plugins-directory: ./plugins
core:
  plugins:
    - MyPlugin1
```

## Plugins format

Plugins must plain [Golang plugins](https://golang.org/pkg/plugin/)
Only plugins ending by `.so` extensions will be loaded

You can build a GOlang plugin with the lines below:

```sh
go build -v -buildmode=plugin .
```

## Plugin content

A plugin must expose several **Symbols**.

```go
// Plugin name
var Name = "MyPlugin1"

// Init function is call before 'Run' to setup the plugin
func Init(config *viper.Viper) error {
    return nil
}

// Run the plugin core job
func Run(maison *core.Maison) {}

// Close gracefully the plugin
func Close(ctx context.Context) {}
```

## Plugin initialisation

`Init` function will be called once with corresponding plugin configuration. Users can add plugins configurations in the main maison config file.

```yaml
plugins:
    MyPlugin1:
        config_key: config_value
```

You can then access this configuration by calling this in the `Init` call:

```go
func Init(config *viper.Viper) error {

    key := config.GetString("config_key")

    return nil
}
```

## Plugin runs

The run call give you access to a `github.com/miton18/maison/core.Maison`.
This object will embed lots of things like event bus, api router metrics system and all stores.
