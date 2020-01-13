## Description

Upload the plugin from local machine. It then installs the plugin, like [`norictl plugin install`](norictl-plugin-install).

## Usage 

`norictl plugin upload [OPTIONS]`

## Options

| Name, shorthand | Default | Description |
|---|---|---|
| --file , -f | | Stop after downloading the plugin, do not install it |


## Parent command

| Command | Description |
|---|---|
| [norictl](norictl) | The base command for Nori CTL |
| [norictl plugin](norictl-plugin) | Manage plugins on remote Nori node |

## Extended description

Get downloads the plugin, along with its dependencies. It then installs the plugin, like [`norictl plugin install`](norictl-plugin-install).