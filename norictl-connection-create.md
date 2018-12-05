# norictl connection create

## Description

Create new connection to remote Nori node.

## Usage 

`norictl connection create [OPTIONS] [SERVER]`

## Options

| Name, shorthand | Default | Description |
|---|---|---|
| --cert | | Path to certificate file |
| --name , -n | default | Connection name |
| --secure , -s | false | Use or not certificate for connection  |

## Parent command

| Command | Description |
|---|---|
| [norictl](norictl) | The base command for Nori CTL |
| [norictl connection](norictl-connection) | Manage connections to remote Nori nodes |

## Extended description

Create new connection to remote Nori node.

## Create connection to local node

If you want create default connection to your local Nori node you can specify this 
```sh
norictl connection create localhost:29876
```

You can connect to any remote Nori node if a node does not require secure connection or if you have a certificate.

## Connection store

The NoriCTL store all connection configs as json files in `~/.config/norictl/connections/{connection_name}.json`.

Default connection has a name `default` and stored in `~/.config/norictl/connections/default.json`.  