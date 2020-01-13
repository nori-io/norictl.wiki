## Description

Show plugin meta data.

## Usage 

`norictl plugin meta [PLUGIN_ID] [OPTIONS]`

## Options

| Name, shorthand | Default | Description |
|---|---|---|
| --deps , -d | |  Show only plugin dependencies |
| --deps-status | |  Show plugin dependencies with dependent plugin status (downloaded, installed, not found etc, with errors, running, installable,inactive) | 
|--dependent|| Show only plugins, that depend of specified plugin|
|--dependent-status||Show plugins, that depend of specified plugin with their status (downloaded, installed, not found etc, with errors, running, installable,inactive)|

## Parent command

| Command | Description |
|---|---|
| [norictl](norictl) | The base command for Nori CTL |
| [norictl plugin](norictl-plugin) | Manage plugins on remote Nori node |

## Extended description

Show plugin meta data.