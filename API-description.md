# API description

The server provides a REST API over HTTP via the endpoint [sync.php](https://github.com/PascalLG/Nubo/blob/master/Server/sync.php). Both queries and responses use [MsgPack](https://msgpack.org/). This format was chosen because by nature, nubo clients and servers exchange a lot of binary data, and neither JSON nor XML are good at embedding binary data: you have to encode them in base64 first, increasing network trafic and transfer time by more than 30%. (Apart from being binary encoded, MsgPack provides the exact same features as JSON, so for the sake of legibility, samples are presented hereafter in JSON.)

A query is a dictionary containing the following fields:

| Field    | Type       | Mandatory | Description |
|----------|------------|-----------|-------------|
| `cmd`    | String     | Yes       | The action the server should carry out. See below for a list of available commands. |
| `api`    | Integer    | Yes       | API Level. See below. |
| `auth`   | String     | No        | Authentication token. All commands but `ìnit` must provide this field. |
| `params` | Dictionary | No        | Additional information about the command. Depends on `cmd`. |

The server response is also a dictionary:

| Field     | Type    | Presence         | Description |
|-----------|---------|------------------|-------------|
| `auth`    | String  | Always           | Renewed authentication token. |
| `error`   | Integer | In case of error | Error code. See [exception.php](https://github.com/PascalLG/Nubo/blob/master/Server/php/exception.php) for a comprehensive list of available codes.
| `message` | String  | In case of error | Textual description of the error. For debugging purposes only. |

Of course, depending on the command, the server response may contain additional fields.

## API Level

Both the client and server applications embed an integer constant that defines their API version. It is found in [version.php](https://github.com/PascalLG/Nubo/blob/master/Server/php/version.php) on the server side and in [WebService.hs](https://github.com/PascalLG/Nubo/blob/master/Client/src/WebService.hs) on the client side.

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
* Using the selector part of this token, the server can determine which computer is issuing a command. Using the validator part, it can check if this computer is actually allowed to issue that command.
* The server performs the requested action, then it *refreshes* the token by generating a new random value for the validator part. The selector remains unchanged. This new token is returned to the client via the `auth` field of the server response.
* The client stores this new token in its database for the next call.

This logic is implemented server-side by the `refresh_token()` function in [api.php](https://github.com/PascalLG/Nubo/blob/master/Server/php/api.php).

The client never stores the user password. It only stores single-use tokens. The server only stores a strong hash of the user password, using the native `password_hash()` and `password_verify()` functions. Moreover, to avoid authentication tokens are disclosed if the server database is compromised, the server only stores a hash of the validator part of each token.

## Commands

Dispatching is implemented in [sync.php](https://github.com/PascalLG/Nubo/blob/master/Server/sync.php). Commands are implemented in [api.php](https://github.com/PascalLG/Nubo/blob/master/Server/php/api.php).

### The `init` command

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
      "salt": true
  }
}
```

The computer UUID is a random value generated by the client the first time it runs. The purpose of this UUID is to avoid zombie entries by detecting when the user issues a `nubo init` command from an already synchronised folder: in such a case, instead of creating a new entry in the server database, we can safely overwrite the previous one.

The salt is a random 32-byte value the server generates during its installation. It nevers changes. The encryption key for all the user content derives from both this salt and the password, the purpose being to increase the key entropy. The client typically requests this salt once, during initialisation. It is useless in subsequent authentications.

If an error occurs, such as an invalid credential, the server response contains the already described `error` and `message` fields. Otherwise, the server response contains the following fields:

| Field      | Type   | Description |
|------------|--------|-------------|
| `auth`     | String | The initial authentication token. |
| `salt`     | Binary | The server salt.  |

Sample response:

```JSON
{
  "auth": "55cde4294b89f30d6a6642d970b40112:1a9fc42fc8fdde205b3dedeadcb48aa8",
  "salt": "<binary data>"
}
```

### The `directory` command

Returns a full list of files the server stores. This query has no parameter and the `params` field can be omitted.

Sample query:

```JSON
{
  "cmd": "directory",
  "api": 1,
  "auth": "55cde4294b89f30d6a6642d970b40112:1a9fc42fc8fdde205b3dedeadcb48aa8"
}
```

If an error occurs, the server response contains the already described `error` and `message` fields. Otherwise, the server response contains the following fields:

| Field      | Type   | Description |
|------------|--------|-------------|
| `auth`     | String | The renewed authentication token. |
| `result`   | Array  | The requested list of files.  |

In the `result` array, each file is represented by a dictionary containing the following fields:

| Field | Type   | Description |
|-------|--------|-------------|
| `f`   | String | Canonicalised filename. |
| `h`   | String | SHA-256 of the file content.  |

Sample response:

```JSON
{
  "auth": "55cde4294b89f30d6a6642d970b40112:1a9fc42fc8fdde205b3dedeadcb48aa8",
  "result": [{
    "f": "Path/To/Some/File.txt",
    "h": "5f7ba1490bf78dbd7368ec35220da59253813b2bd1d7b0d58c1318ff64425939"
  }, {
    "f": "Path/To/Some/OtherFile.txt",
    "h": "3edb7f269cb3fda80aab3d779e4c36b11527969c29c9b7bfe8b938f53daabf60"
  }, {
    "f": "Yet Another File.jpg",
    "h": "1e6e8ddb13f22b89cef983b633de622b27042655856c45ad3a85d9917b077df3"
  }]
}
```

### The `put` command

Uploads a file to the server, overwriting the previous stored version, if any.

The `params` field of the query is a dictionary containing the following fields:

| Field      | Type    | Description |
|------------|---------|-------------|
| `name`     | String  | Canonicalised name of the file to upload. |
| `hash`     | String  | SHA-256 of the file content, or an empty string if the name refers to a directory. |
| `mtime`    | Integer | Last modification date, as a UNIX timestamp. |
| `content`  | Binary  | File content. This field is omitted if the name refers to a directory. |

Sample query:

```JSON
{
  "cmd": "put",
  "api": 1,
  "auth": "55cde4294b89f30d6a6642d970b40112:1a9fc42fc8fdde205b3dedeadcb48aa8",
  "params": {
      "name": "Path/To/Some/File.txt",
      "hash": "de063a2b9f9f00944d17d54662f553a86c3e0e5a132625079622756751546228",
      "mtime": 1470420783,
      "content": "<binary data>"
  }
}
```

The server considers file content as opaque. Actually, files are compressed and ciphered by the client; the server has no way of decoding and accessing their content.

This command has no return value. If an error occurs, the server response contains the already described `error` and `message` fields. Otherwise, the server response only contains the usual renewed authentication token.

Sample response:

```JSON
{
  "auth": "55cde4294b89f30d6a6642d970b40112:1a9fc42fc8fdde205b3dedeadcb48aa8"
}
```

### The `get` command

Downloads a file from the server.

The `params` field of the query is a dictionary containing the following fields:

| Field      | Type    | Description |
|------------|---------|-------------|
| `name`     | String  | Canonicalised name of the file to download. |

Sample query:

```JSON
{
  "cmd": "get",
  "api": 1,
  "auth": "55cde4294b89f30d6a6642d970b40112:1a9fc42fc8fdde205b3dedeadcb48aa8",
  "params": {
      "name": "Path/To/Some/File.txt"
  }
}
```

If an error occurs, the server response contains the already described `error` and `message` fields. Otherwise, the server response contains the following fields:

| Field      | Type    | Description |
|------------|---------|-------------|
| `hash`     | String  | SHA-256 of the file content, or an empty string if the name refers to a directory. |
| `mtime`    | Integer | Last modification date, as a UNIX timestamp. |
| `content`  | Binary  | File content. This field is omitted if the name refers to a directory. |

Sample response:

```JSON
{
  "auth": "55cde4294b89f30d6a6642d970b40112:1a9fc42fc8fdde205b3dedeadcb48aa8",
  "hash": "3fde6d6a9bb388dfeda1e1f51ca208d1c1fcc68e53b629b136b1991c5b097c44",
  "mtime": 1507579445,
  "content": "<binary data>"
}
```

### The `delete` command

Deletes a file from the server.

The `params` field of the query is a dictionary containing the following fields:

| Field      | Type    | Description |
|------------|---------|-------------|
| `name`     | String  | Canonicalised name of the file to delete. |

Sample query:

```JSON
{
  "cmd": "delete",
  "api": 1,
  "auth": "55cde4294b89f30d6a6642d970b40112:1a9fc42fc8fdde205b3dedeadcb48aa8",
  "params": {
      "name": "Path/To/Some/File.txt"
  }
}
```

This command has no return value. If an error occurs, the server response contains the already described `error` and `message` fields. Otherwise, the server response only contains the usual renewed authentication token.

Sample response:

```JSON
{
  "auth": "55cde4294b89f30d6a6642d970b40112:1a9fc42fc8fdde205b3dedeadcb48aa8"
}
```

### The `test` command

Simply returns in the `test` field of the response the content of the `params` field it receives in the query.

This is used by the client to implement basic sanity checks. By calling this command with carefully chosen parameters, the client can check the whole communication pipeline works as expected: MsgPack encoding and decoding both client and server side, authentication, call to the web service, and so on.
