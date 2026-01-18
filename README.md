# wezterm-config

~/.config/wezterm/wezterm.lua
~~~sh
local wezterm = require 'wezterm'
local config = {}
config.default_prog = { '/usr/bin/fish' }

config.initial_cols = 80   -- or smaller like 60
config.initial_rows = 24

-- Auto-copy selection to clipboard
-- Right click pastes from clipboard
config.mouse_bindings = {
  {
    event = { Down = { streak = 1, button = 'Right' } },
    mods = 'NONE',
    action = wezterm.action.PasteFrom 'Clipboard',
  },
}

config.audible_bell = "Disabled"
config.font = wezterm.font "JetBrains Mono"
config.font_size = 12.0
config.harfbuzz_features = {"calt=0", "clig=0", "liga=0"}
config.initial_rows = 37
config.initial_cols = 135
config.color_scheme = "GitHub Dark"
config.window_padding = {
  left = 2,
  right = 2,
  top = 0,
  bottom = 0,
}

-- Tab bar settings
config.enable_tab_bar = true
config.use_fancy_tab_bar = true
config.tab_bar_at_bottom = true
config.hide_tab_bar_if_only_one_tab = false  -- Changed to false so you always see tabs

-- Custom keybindings for tabs
config.keys = {
  -- Create new tab
  { key = 't', mods = 'CTRL|SHIFT', action = wezterm.action.SpawnTab 'CurrentPaneDomain' },
  -- Close current tab
  { key = 'w', mods = 'CTRL|SHIFT', action = wezterm.action.CloseCurrentTab { confirm = true } },
  -- Navigate tabs
  { key = 'Tab', mods = 'CTRL', action = wezterm.action.ActivateTabRelative(1) },
  { key = 'Tab', mods = 'CTRL|SHIFT', action = wezterm.action.ActivateTabRelative(-1) },

  { key = 'r', mods = 'CTRL|SHIFT', action = wezterm.action.PromptInputLine {
      description = 'Enter new name for tab',
      action = wezterm.action_callback(function(window, pane, line)
        if line then
          window:active_tab():set_title(line)
        end
      end),
    },
  },

}

-- config.window_decorations = "RESIZE"
return config
~~~
