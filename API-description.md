# API description

The server provides a REST API over HTTP via the endpoint [./Server/sync.php](https://github.com/PascalLG/Nubo/blob/master/Server/sync.php). Both queries and responses use [MsgPack](https://msgpack.org/). This format was chosen because by nature, nubo clients and servers exchange a lot of binary data, and neither JSON nor XML are good at embedding binary data: you have to encode them in base64 first, increasing network trafic and transfer time by more than 30%. Apart from being binary encoded, MsgPack provides the exact same features as JSON, so for the sake of legibility examples are presented hereafter in JSON.

A query is a dictionary containing at least two mandatory fields:

* The ``cmd`` field indicates the action the server should carry out. See below for a list of available commands.
* The ``api`` field indicates the API level. It is an integer value that is incremented in both applications each time a new feature breaks the compatibility. If the client value is less than the one in the server, it means the client is too old and needs to be updated. On the other hand, if it is greater, it means the server is too old and needs to be updated. In both cases, the server returns an error and does not carry out the requested command.

Queries can also contain two optional fields:

* The ``auth`` field contains an authentication token. All commands but ``ìnit`` must provide this field.
* The ``params`` field contains additional information about the command to carry out.

The server response is also a dictionary. Its exact content depends on the command. However, it always contain:

* An ``auth`` field containing the renewed authentication token. The client must store this token for the next call to the API.

Moreover, if an error occurs, the response always contains the following fields:

* An ``error`` field containing a numeric error code. See [./Server/php/exception.php](https://github.com/PascalLG/Nubo/blob/master/Server/php/exception.php) for a comprehensive list of available codes.
* A ``message`` field containing a textual description of the error. This is for debugging purposes only. This text is never displayed to the user.

## Authentication

The client sends the server the user password only during the initialisation phase (via the ``ìnit`` command). All other transactions are secured with an single-use authentication token.

A token is a string containing a *selector* and a *validator* part, colon separated. The *selector* identifies a computer. It is a 16-byte random value the server generates the first time a new computer enters the cloud. It never changes. The *validator* identifies a transaction. The server generates a new random validator after each transaction, making the whole token single-use.

Basically, the flow is as follows:

* The user enters ``nubo init`` in a terminal and provides its password
* The client application sends the server this password, through the ``init`` command
* If the server validates the password, it returns a random authentication token consisting of two parts, a selector and a validator
* The client stores that token in its database

Then, for all subsequent calls to the API:

* The client sends the last token it stored via the ``auth`` field of its query
* Using the selector part of this token, the server can determine which computer is issuing a command. Using the validator part, it can check that this computer is actually allowed to call the API
* The server performs the requested command, then it *refreshes* the token by generating a new random validator. This renewed token is returned to the client via the ``auth`` field of the server response
* The client stores this new token in its database for the next call

The client never stores the user password. The server only stores hashed passwords, using the recommended ``password_hash()`` and ``password_verify()`` PHP functions. Moreover, to avoid authentication tokens are disclosed if the server database is compromised, the server only stores a SHA-256 hash of the validator part of each token.

This logic is implemented server-side by the ``refresh_token()`` function in [./Server/php/api.php](https://github.com/PascalLG/Nubo/blob/master/Server/php/api.php).

## Commands

TODO

### The ``init``command

TODO

### The ``directory``command

TODO

### The ``put``command

TODO

### The ``get``command

TODO

### The ``delete``command

