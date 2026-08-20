# Home

Check definition and parameters can be found on the right

## Shared Parameters

| Parameter | Description                              | Default |   JSON    |
| :-------: | ---------------------------------------- | :-----: | :-------: |
|  Timeout  | Timeout to use in checks when applicable |   10    | `timeout` |

## Importing from JSON

When importing check structs from JSON files the naming convention of the definition is **camelCase**.

## Templating

Each check definition gets [go templated](https://pkg.go.dev/text/template) with the StaticConf object when ran.

| Template          | Intended Usage                                          |
| ----------------- | ------------------------------------------------------- |
| **TeamNumber**    | Team identifier: used in IPv4 addresses or domain names |
| **TeamNumberHex** | Team hexadecimal identifiers: IPv6                      |

## Results

When a check completes it returns a `Result` object, it contains the following information

| Name      | Description                                                                                                           |
| --------- | --------------------------------------------------------------------------------------------------------------------- |
| Passed    | Boolien value of if the check succeeded of failed                                                                     |
| Message   | Easily consumable error message when the check fails                                                                  |
| Details   | List of key/value objects that container additional information about the checks execution (usually during a failure) |
| Timestamp | Time when the check started evaluation                                                                                |

## Validating Checks

Each check definition has a function called Validate that tests if the parameters are compatible.
