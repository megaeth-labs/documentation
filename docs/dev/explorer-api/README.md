---
description: MegaETH Testnet explorer API in the form of Etherscan's API — base URL, API key, limits, response format, errors, and paging.
---

# Explorer API

The explorer API returns transactions, token transfers, balances, logs, contract sources, and daily statistics of MegaETH Testnet (chain ID <code class="expression">space.vars.testnet_chain_id</code>).
It takes the requests of Etherscan's API and answers in the same form, so an existing client needs only another host.

- [Move from Etherscan](./migrate-from-etherscan.md) — what to change, what differs, and what is not supported.
- [Verify contracts](./verify-contracts.md) — settings for Forge and Hardhat.
- [Explorer API reference](./reference/README.md) — every action with its parameters, result, errors, and an example.

## Endpoint

| Setting | Value                                                                           |
| ------- | ------------------------------------------------------------------------------- |
| Host    | <code class="expression">space.vars.testnet_explorer</code>                     |
| Paths   | `/api`, or `/v2/api?chainid=6343` for clients of Etherscan's API V2             |
| Methods | `GET` with a query, or `POST` with a form (`application/x-www-form-urlencoded`) |
| Network | MegaETH Testnet only                                                            |

Both paths give the same answers.
`chainid` is optional, and any value other than `6343` is an error.
Scripts of any website can call the API from a browser.

Every request names a `module` and an `action`:

```bash
curl -sS -G https://EXPLORER_API_HOST/api \
  -d module=account \
  -d action=balance \
  -d address=0x7777777777777777777777777777777777777777
```

```json
{
  "status": "1",
  "message": "OK",
  "result": "1300000000000000"
}
```

Names of modules, actions, and parameters can have capital or small letters.
An empty parameter counts as missing.
A parameter that is there twice with different values is an error.

{% hint style="warning" %}
**TODO before release:** replace `EXPLORER_API_HOST` (host of the API), `API_KEY_CONTACT` (where to get a key), `PUBLIC_RATE_LIMIT` and `RATE_LIMIT` (requests per minute without and with a key), and `BURST_LIMIT` (requests per second).
{% endhint %}

## API key

The API works without a key.
A key gives you a higher [rate limit](#rate-limits), and Hardhat needs one to [verify contracts](./verify-contracts.md).
To get a key, contact `API_KEY_CONTACT`.

Send it in the parameter `apikey`, in the URL or in the form of a `POST` request.
An empty `apikey` counts as no key, and an unknown one is an error.

## Rate limits

| Request       | Limit per minute    | Counted for |
| ------------- | ------------------- | ----------- |
| Without a key | `PUBLIC_RATE_LIMIT` | IP address  |
| With a key    | `RATE_LIMIT`        | Key         |

A key can have another limit of its own.
In addition, an IP address can send about `BURST_LIMIT` requests per second, with or without a key.

[`getapilimit`](./reference/getapilimit-getapilimit.md) returns the limit and what is left of it.
The response headers `RateLimit-Limit`, `RateLimit-Remaining`, and `RateLimit-Reset` have the same numbers, with the end of the minute in Unix seconds.

Actions that need more work count as several requests:

| Action                                                                                                                         | Counts as |
| ------------------------------------------------------------------------------------------------------------------------------ | --------- |
| `txlist`, `txlistinternal`, `tokentx`, `tokennfttx`, `token1155tx` with `page` and an `offset` of up to 100                    | 1         |
| The same without `page` and `offset`, or with a larger `offset`                                                                | 5         |
| `getLogs`, `gasoracle`, `eth_call`, `eth_estimateGas`                                                                          | 5         |
| `tokenbalance`, `tokenbalancehistory`, `tokensupply`, `tokensupplyhistory`, `tokeninfo`, `tokenholderlist`, `tokenholdercount` | 5         |
| Daily statistics of more than 10 days                                                                                          | 5         |
| `addresstokenbalance`, `addresstokennftbalance`, `addresstokennftinventory`, `topholders`                                      | 10        |
| `getcontractcreation`, `verifysourcecode`, `verifyvyper`                                                                       | 10        |
| Every other action                                                                                                             | 1         |

Above a limit, `result` is `Max rate limit reached (N per minute)` or `Max rate limit reached (N per second)`.
For the limit per minute, wait until the time in `RateLimit-Reset`.
For the limit per second, wait one second.

A request body can have up to 2 MiB.
Give a request at least 10 seconds before your client ends it.

## Response format

| Field     | Type   | Notes                                                            |
| --------- | ------ | ---------------------------------------------------------------- |
| `status`  | string | `1` for a result, `0` for an error or an empty list.             |
| `message` | string | `OK`, `OK-` with a note, `NOTOK`, or the text for an empty list. |
| `result`  | any    | The result, or the text of the error.                            |

Most numbers are decimal strings, and [`getLogs`](./reference/logs-getLogs.md) has hex strings.
Fields that Etherscan fills and this API does not are `""` or `null`, so they are never missing.
The module [`proxy`](./reference/proxy.md) answers in the form of JSON-RPC instead.

### Empty lists

An empty list has `status` `0`, a text such as `No transactions found`, and `[]` in `result`:

```json
{
  "status": "0",
  "message": "No transactions found",
  "result": []
}
```

### Notes about missing data

The API says so when an answer can lack data.
The note is behind `OK-`, or behind the text for an empty list:

| `message`                                                                         | Meaning                                                                     |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `OK-Blocks before N are not indexed yet`                                          | Older rows can be missing.                                                  |
| `OK-Blocks after N are not indexed yet`                                           | Newer rows can be missing.                                                  |
| `OK-Blocks not indexed yet: COUNT from N to M`                                    | Rows of some blocks in between can be missing.<br>Only in `txlistinternal`. |
| `No transactions found-Blocks before N are not indexed yet`                       | Nothing was found, but there can be rows in the older blocks.               |
| `OK-Tokens can be missing`, `OK-NFTs can be missing`, `OK-Holders can be missing` | The list can be incomplete.                                                 |
| `OK-N days are missing. Only the last 90 days are available`                      | The range has days without statistics.                                      |

To accept these answers, test whether `message` begins with `OK` rather than whether it equals `OK`.

## Errors

An error has HTTP status `200`, `status` `0`, `message` `NOTOK`, and its text in `result`:

```json
{
  "status": "0",
  "message": "NOTOK",
  "result": "Error! Missing Or invalid Action name"
}
```

Every action can return these errors:

| `result`                                                                       | Cause                                                      | Fix                                                 |
| ------------------------------------------------------------------------------ | ---------------------------------------------------------- | --------------------------------------------------- |
| `Invalid API Key`                                                              | Unknown key.                                               | Check the key, or send none.                        |
| `Max rate limit reached (N per minute)`                                        | Too many requests in this minute.                          | Wait for the next minute, or use a [key](#api-key). |
| `Max rate limit reached (N per second)`                                        | Too many requests at once.                                 | Wait one second.                                    |
| `Missing or unsupported chainid parameter. This service has only chainid=6343` | Another chain.                                             | Send `6343`, or leave `chainid` out.                |
| `Error! Missing Or invalid Module name (#2)`                                   | Unknown module.                                            | See the [reference](./reference/README.md).         |
| `Error! Missing Or invalid Action name`                                        | Unknown action, or one that is not supported.              | See the [reference](./reference/README.md).         |
| `Error! Parameter "NAME" is there twice`                                       | Two values for one parameter.                              | Send one value.                                     |
| `Query Timeout occured. Please select a smaller result dataset`                | The request took too long.<br>`message` has the same text. | Take fewer blocks or rows.                          |
| `Error! The data could not be read. Please try again`                          | Temporary failure.                                         | Try again later.                                    |

A temporary failure can also have another text that begins with `Error!`.
A body above 2 MiB has HTTP status `413` and no JSON.

## Paging

Lists take `page` and `offset`, where `offset` is the number of rows per page.

- Send both.
  With only one of them, or none, the answer has the first 1,000 rows.
- A page has at most 1,000 rows.
  A larger `offset` counts as 1,000, so no rows are lost between two pages.
- `page` × `offset`, with the numbers that you send, can be at most 10,000.
  Beyond that, `message` is `Result window is too large, PageNo x Offset size must be less than or equal to 10000`.

To read more than 10,000 rows of a list with a block range:

1. Send `sort=asc` and read pages until the limit.
   `getLogs` has no `sort` and always lists the oldest first.
2. Take the block number of the last row as the new `startblock`, or `fromBlock` for `getLogs`, and begin again at page 1.
3. Drop the rows of that block that you already have.
