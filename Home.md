# Installation
## System requirements
- Linux with installed `hidapi` library
- Access to `/dev/hidraw*` for StreamDeck control
- Access to `/dev/uinput` for `key_press` action

## Building
To build the tool you will need to have a working Go development environment.

- Most easy way is just to `go get -u github.com/Luzifer/streamdeck/cmd/streamdeck` the application.
- Alternatively you can download the source and execute a `go build` inside the `cmd/streamdeck` directory. This will provide you with a `streamdeck` binary in said directory.

# Configuration

The tool expects to get a configuration file in YAML format.

The config consists of a general part you need to supply:

```yaml
# Brightness to set on start (0-100)
default_brightness: 20
# Page to display on start
default_page: default
# Font to use when rendering buttons with text (must be a local path to a TTF file!)
render_font: /usr/share/fonts/TTF/Roboto-Regular.ttf
```

And a part configuring the different pages and keys on the pages:

```yaml
pages:

  default:
    keys:
      - display:
          type: image
          attributes:
            path: /home/myuser/.config/streamdeck/images/lock.png
        actions:
          - type: exec
            attributes:
              command: ["/home/myuser/.config/streamdeck/scripts/lock.sh"]
```

- Each page consists of a name (`default` in the example above) and key definitions.
- Each key consists of a `display` and one or more `action` configs.
- Each `display` or `action` config consists of a `type` and `attributes`.

## Action modules

Currently these `type`s of `action`s are supported:

### `exec`

This action will call any command on the system specified and detach from it (the command will continue to run in the background even when `streamdeck` exits).

```yaml
actions:
  - type: exec
    attributes:
      # Required: array of strings, command to execute
      command: ["/usr/bin/bash", "-c", "echo 'Hi there!'"]
```

### `key_press`

This action will emulate key-presses through the `uinput` kernel API.

```yaml
actions:
  - type: key_press
    attributes:
      # Optional: string, time to wait between key presses
      delay: 1s
      # Required: array of strings, keys to press in order
      keys: ["c"]
      # Optional: boolean, whether to activate `alt` during key presses
      mod_alt: false
      # Optional: boolean, whether to activate `ctrl` during key presses
      mod_ctrl: true
      # Optional: boolean, whether to activate `shift` during key presses
      mod_shift: false
```

### `page`

This action will switch to another page using its name.

```yaml
actions:
  - type: page
    attributes:
      # Required: string, name of the target page as defined in config
      name: second
```

### `reload`

This action will reload the config and switch back to the default page.

```yaml
actions:
  - type: reload
```

### `toggle_display`

This action will toggle the display brightness between `0` and the previous value.

```yaml
actions:
  - type: toggle_display
```