# API description

The server provides a REST API over HTTP via the endpoint [sync.php](https://github.com/PascalLG/Nubo/blob/master/Server/sync.php). Both queries and responses use [MsgPack](https://msgpack.org/). This format was chosen because by nature, nubo clients and servers exchange a lot of binary data, and neither JSON nor XML are good at embedding binary data: you have to encode them in base64 first, increasing network trafic and transfer time by more than 30%. (Apart from being binary encoded, MsgPack provides the exact same features as JSON, so for the sake of legibility, samples are presented hereafter in JSON.)

A query is a dictionary containing the following fields:

| Field    | Type       | Mandatory | Description |
|----------|------------|-----------|-------------|
| `cmd`    | String     | Yes       | The action the server should carry out. See below for a list of available commands. |
| `api`    | Integer    | Yes       | API Level. See below. |
| `auth`   | String     | No        | Authentication token. All commands but `ìnit` must provide this field. |
| `params` | Dictionary | No        | Additional information about the command. Exact content depends on `cmd`. |

The server response is also a dictionary:

| Field     | Type    | Presence         | Description |
|-----------|---------|------------------|-------------|
| `auth`    | String  | Always           | Renewed authentication token. |
| `error`   | Integer | In case of error | Error code. See [exception.php](https://github.com/PascalLG/Nubo/blob/master/Server/php/exception.php) for a comprehensive list of available codes.
| `message` | String  | In case of error | Textual description of the error. For debugging purposes only. |

Of course, depending on the command, the server response may contain additional fields.

## API Level

Both the client and server applications embeds an integer constant that defines their API version. It is found in [version.php](https://github.com/PascalLG/Nubo/blob/master/Server/php/version.php) on the server side and in [WebService.hs](https://github.com/PascalLG/Nubo/blob/master/Client/src/WebService.hs) on the client side.

This value must be incremented in the source code each time a new feature is developed that breaks compatibility with already deployed applications.

When it receives a query, the server compares the API level the client sends with its own API level. If the former is less than the latter, it means the client is too old and needs to be updated. On the other hand, if it is greater, it means the server is too old and needs to be updated. In both cases, the server returns an error instead of carrying out the requested command.

## Authentication

The client sends the server the user password only during the initialisation phase (via the `ìnit` command). All subsequent transactions are secured by an single-use authentication token.

A token is a string containing a *selector* and a *validator* part, colon separated. Both are randomly generated 16-byte values, hexadecimal encoded. The *selector* identifies a computer. The server generates one each time a new computer enters the cloud. It never changes. The *validator* identifies a transaction. The server generates a new validator after each API call, be it successful or not.

Basically, the workflow is as follows:

* To install nubo, the user types `nubo init` in a terminal and enters its password.
* The client application sends the server this password through the `init` command.
* If the password validates, the server generates a new selector for this computer and an initial validator. The token obtained by concatenating these two values is returned to the client.
* The client stores that token in its database.

Then, for all subsequent calls to the API:

* The client "signs" its query by sending in the `auth` field the last token it received.
* Using the selector part of this token, the server can determine which computer is issuing a command. Using the validator part, it can check if this computer is actually allowed to call the API.
* The server performs the requested command, then it *refreshes* the token by generating a new random value for the validator part. The selector remains unchanged. This new token is returned to the client via the `auth` field of the server response.
* The client stores this new token in its database for the next call.

This logic is implemented server-side by the `refresh_token()` function in [api.php](https://github.com/PascalLG/Nubo/blob/master/Server/php/api.php).

The client never stores the user password. It only stores single-use tokens. The server only stores a strong hash of the user password, using the native `password_hash()` and `password_verify()` functions. Moreover, to avoid authentication tokens are disclosed if the server database is compromised, the server only stores a hash of the validator part of each token.

## Commands

Dispatching is implemented in [sync.php](https://github.com/PascalLG/Nubo/blob/master/Server/sync.php). Commands are implemented in [api.php](https://github.com/PascalLG/Nubo/blob/master/Server/php/api.php).

### The `init`command

Validates the user's credentials and associates a new client computer to the server. The client application calls this API when executing the `nubo init` and the `nubo auth` commands.

The `params` field of the query is a dictionary containing the following fields:

| Field      | Type   | Description |
|------------|--------|-------------|
| `password` | String | The user password. |
| `computer` | String | A client generated UUID identifying the computer. |
| `hostname` | String | The computer name. This value is displayed "as is" on the server page that lists connected computers. |
| `salt`     | Bool   | Indicate whether the client needs the server salt or not. |

Sample query:

```JSON
{
  "cmd": "init",
  "api": 1,
  "params": {
      "password": "123456",
      "computer": "95A7EF37-B46C-40B7-ACB5-EDD81B8B2DD7",
      "hostname": "pascal-macbook",
      "salt": True
  }
}
```

The computer UUID is a random value generated by the client the first time it runs. The purpose of this UUID is to avoid zombie entries by detecting when the user issues a `nubo init` command from an already synchronised folder: in such a case, instead of creating a new entry in the server database, we can safely overwrite the previous one.

The salt is a random 32-byte value the server generates during its installation. It nevers changes. The encryption key derives from both this salt and the user password, the purpose being to increase the key entropy. The client typically requests this salt once, during initialisation. It is useless for subsequent authentications.

If the password validates, the server response contains the following fields:

| Field      | Type   | Description |
|------------|--------|-------------|
| `auth`     | String | The initial authentication token. |
| `salt`     | Binary | The server salt.  |

### The `directory`command

Returns a full list of files the server stores. This query has no parameter and the `params` field can be omitted.

The server response contains the following fields:

| Field      | Type   | Description |
|------------|--------|-------------|
| `auth`     | String | The renewed authentication token. |
| `result`   | Array  | The requested list of files.  |

In the `result` array, each file is represented by a dictionary containing the following fields:

| Field | Type   | Description |
|-------|--------|-------------|
| `f`   | String | Canonicalised filename. |
| `h`   | String | SHA-256 of the file content.  |

### The `put`command

TODO

### The `get`command

TODO

### The `delete`command

