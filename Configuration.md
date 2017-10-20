# Location

The configuration file is located at `$XDG_CONFIG_HOME/anypaste.conf`, or, if `$XDG_CONFIG_HOME` is not set, `$HOME/.config/anypaste.conf` (this is usually the case). It is created automatically the first time you run anypaste, with default plugins enabled.

# Syntax

The configuration file is loaded with `source`, so it is basically a mini bash script that just sets shell variables. For arrays, use `array_name=('elt1' 'elt2' 'elt3')`, and for normal variables, use `var_name='value'`. If you have configuration options that need to be made available to plugins (such as API keys or passwords), put `export` before the variable name, for example `export var_name='value'`. If you don't specify `export`, Anypaste Core can still view the variable, but plugins can't.

# Important Options

The only configuration option which is required to run Anypaste is `ap_plugins`. This is an array of all enabled plugins, in order of precedence. If your configuration file has this in it:

```
ap_plugins=(
'gfycat'
'sendvid'
'tinyimg'
)
```

Then the plugins `gfycat`, `sendvid`, and `tinyimg` would be enabled, and, for example, if `gfycat` and `sendvid` were both compatible for a certain file, `gfycat` would be selected first because it's listed first in the file.