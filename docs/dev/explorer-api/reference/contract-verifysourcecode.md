---
description: "Explorer API reference for verifysourcecode and verifyvyper in the module contract."
---

# contract: verifysourcecode, verifyvyper

## Summary

Submits the sources of a contract for verification.
Both actions take the same parameters, and `codeformat` tells the language.

Toward the [rate limit](../README.md#rate-limits), a call counts as 10 requests.

Send the parameters as a form in a `POST` request.
The body can have up to 2 MiB.

The bytecode at the address is compared with the compiler output.
Constructor arguments are not checked, and `constructorArguments` and `licenseType` are ignored.

## Parameters

Send `module` as `contract` and `action` as `verifysourcecode` or `verifyvyper`.

**`contractaddress`** Address **REQUIRED**

Deployed contract.

---

**`contractname`** string **REQUIRED**

Contract with its file, such as `src/Example.sol:Example`.

---

**`compilerversion`** string **REQUIRED**

Version of the compiler, such as `v0.8.28+commit.7893614a`.
Vyper versions can begin with `vyper:`.

---

**`sourceCode`** string **REQUIRED**

Standard JSON input of the compiler, or one Solidity source file.
In a standard JSON input, each source needs `content`.
Sources with `urls` are refused.

---

**`codeformat`** string

`solidity-standard-json-input` or `vyper-json`.
With any other value or none, `sourceCode` is read as one Solidity file.

---

**`optimizationUsed`** string

`1` or `0`.
Required for one Solidity file, otherwise ignored.

---

**`runs`** integer

Runs of the optimizer, for one Solidity file.
The default is `200`.

---

**`evmversion`** string

EVM version, for one Solidity file.
The default is that of the compiler.

---

**`viaIR`** string

`true` to compile through the IR, for one Solidity file.
The default is `false`.

## Result

**`result`** string

GUID of the submission.
Pass it to [`checkverifystatus`](./contract-checkverifystatus.md).

## Errors

| `status` | `message` | `result`                                                                                | When it happens                                                                                                                |
| -------- | --------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `0`      | `NOTOK`   | `Contract source code already verified`                                                 | Nothing to do.                                                                                                                 |
| `0`      | `NOTOK`   | `Error! This contract is already being verified`                                        | An earlier submission still runs.                                                                                              |
| `0`      | `NOTOK`   | `Max rate limit reached. Please try again later`                                        | The queue is full.                                                                                                             |
| `0`      | `NOTOK`   | `Unable to locate ContractCode at ADDRESS`                                              | The address has no code.                                                                                                       |
| `0`      | `NOTOK`   | `Unable to process the standard-input-json you uploaded`                                | `sourceCode` is not a standard JSON input.                                                                                     |
| `0`      | `NOTOK`   | `For CODEFORMAT codeformat, enter ContractName as contractfile.sol:contractname format` | `contractname` lacks the file.                                                                                                 |
| `0`      | `NOTOK`   | `Error! Invalid compilerVersion`                                                        | `compilerversion` is malformed.                                                                                                |
| `0`      | `NOTOK`   | `Error! Each source needs its content, without urls`                                    | A source has `urls`.                                                                                                           |
| `0`      | `NOTOK`   | `Missing ContractName`                                                                  | `contractname` is missing. `Missing compilerVersion`, `Missing sourceCode`, and `Missing OptimizationUsed` have the same form. |
| `0`      | `NOTOK`   | `Error!`                                                                                | `contractaddress` is missing or malformed.                                                                                     |
| `0`      | `NOTOK`   | `Error! The verification service did not take this submission`                          | The settings are not accepted.                                                                                                 |

See also [Errors](../README.md#errors) for errors that every action can return.

## Examples

Endpoint: <code class="expression">space.vars.testnet_explorer</code>`/api`

The file `input.json` has the standard JSON input of the compiler.
Forge writes it with `forge verify-contract --show-standard-json-input`.

```bash
curl -sS 'https://testnet.megaeth.com/explorer/api' \
  -d module=contract \
  -d action=verifysourcecode \
  -d contractaddress=0x0a4351134bae6a303df5253c78447be26c9baf5f \
  -d contractname=contracts/HelloWorld.sol:HelloWorld \
  --data-urlencode compilerversion=v0.8.34+commit.80d5c536 \
  -d codeformat=solidity-standard-json-input \
  --data-urlencode sourceCode@input.json
```

An accepted submission returns a GUID:

```json
{
  "status": "1",
  "message": "OK",
  "result": "00000000-0000-4000-8000-000000000000"
}
```
