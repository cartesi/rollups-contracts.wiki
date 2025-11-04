After having deployed the core contracts to a network, you can verify their source code in explorers such as Etherscan, so that users can interact and observe interactions with the contract more easily. This wiki page explains how this can be done using Cannon and Forge.

1. Clone the repository and follow its setup instructions.

2. Create a Shell script named `download.sh` with the following contents.

```sh
#!/usr/bin/env bash

set -euo pipefail

[ $# -ge 2 ] || (>&2 echo "Usage: $0 <version> <chain-id>" && exit 1)

version=$1
chain_id=$2

pnpm cannon inspect "cartesi-rollups:$version" \
    --chain-id "$chain_id" \
    --write-deployments "deployments/$chain_id"
```

3. Create a Shell script named `verify.sh` with the following contents.

```bash
#!/usr/bin/env bash

set -euo pipefail

[[ $# -ge 1 ]] || (>&2 echo "Usage: $0 <chain_id> [<deployments_dir>]" && exit 1)

chain_id=$1
deployments_dir=${2:-deployments/$chain_id}

# Ordered list of contracts
contracts=(
    InputBox
    EtherPortal
    ERC20Portal
    ERC721Portal
    ERC1155SinglePortal
    ERC1155BatchPortal
    AuthorityFactory
    QuorumFactory
    ApplicationFactory
    SelfHostedApplicationFactory
    SafeERC20Transfer
)

for contract in "${contracts[@]}"; do
    json_file="$deployments_dir/$contract.json"

    [[ -f "$json_file" ]] || (>&2 echo "JSON file not found for $contract." && exit 1)

    address=$(jq -r '.address' "$json_file")

    [[ "$address" =~ ^0x[0-9a-fA-F]{40}$ ]] || \
        (>&2 echo "Address for $contract is ill-formed: '$address'." && exit 1)

    echo "🔍 Verifying $contract at $address..."

    constructor_args=$(jq -r '.constructorArgs // empty' "$json_file")

    if [[ -n "$constructor_args" && "$constructor_args" != "null" ]]; then
        # Parse arguments into bash array
        mapfile -t args < <(jq -r '.constructorArgs[]' "$json_file")

        if [[ ${#args[@]} -eq 0 ]]; then
            # Empty array — treat as no constructor args
            forge verify-contract "$address" "$contract" \
                --chain-id "$chain_id"
        else
            # Build type list assuming all are addresses
            types=$(printf 'address,%.0s' "${args[@]}")
            types=${types%,}  # remove trailing comma

            # Encode args using cast
            abi_encoded=$(cast abi-encode "constructor($types)" "${args[@]}")

            forge verify-contract "$address" "$contract" \
                --chain-id "$chain_id" \
                --constructor-args "$abi_encoded"
        fi
    else
        # No constructorArgs field
        forge verify-contract "$address" "$contract" \
            --chain-id "$chain_id"
    fi
done
```

4. Export the environment variable `ETHERSCAN_API_KEY` with a valid Etherscan API key.

```bash
export ETHERSCAN_API_KEY=
```

5. Run the Shell scripts.

```sh
./download.sh $VERSION $CHAIN_ID
./verify.sh $CHAIN_ID
```