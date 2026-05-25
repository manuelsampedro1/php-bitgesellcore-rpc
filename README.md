# php-bitgesellcore-rpc

PHP JSON-RPC client for a Bitgesell Core node, based on Guzzle.

## Installation

Clone the repository and install dependencies with Composer:

```sh
git clone https://github.com/BitgesellOfficial/php-bitgesellcore-rpc.git
cd php-bitgesellcore-rpc
composer install
```

## Usage

```php
<?php

use naftalimurgor\Bitgesell\Client;

require __DIR__ . '/vendor/autoload.php';

$bgld = new Client([
    'scheme' => 'http',
    'host' => '127.0.0.1',
    'port' => 8332,
    'user' => 'rpcuser',
    'password' => 'rpcpassword',
]);

$info = $bgld->getBlockchainInfo();

print_r($info->result());
```

The client maps unknown method calls to JSON-RPC method names. For example,
`$bgld->getBlockHash(100)` sends a `getblockhash` RPC request with `100` as
the first parameter.

To preserve method casing, pass `preserve_case` in the configuration:

```php
$bgld = new Client([
    'preserve_case' => true,
    'user' => 'rpcuser',
    'password' => 'rpcpassword',
]);
```

## Async Requests

Async calls are available by appending `Async` to the RPC method wrapper:

```php
$bgld
    ->getBlockchainInfoAsync()
    ->then(function ($response) {
        print_r($response->result());
    });

$bgld->wait();
```

## Configuration

Supported connection options include:

- `scheme`: `http` or `https`
- `host`: Bitgesell Core RPC host
- `port`: Bitgesell Core RPC port
- `user`: RPC username
- `password` or `pass`: RPC password
- `ca`: path to a CA certificate file for TLS verification
- `timeout`: request timeout
- `preserve_case`: send RPC method names exactly as called

## Testing

```sh
vendor/bin/phpunit
```

## License

MIT
