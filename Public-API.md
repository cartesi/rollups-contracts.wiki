We follow the [Semantic Versioning](https://semver.org/) specification. We must, therefore, define a public API.

To interact with deployed contracts, users generally need:

- Contract [ABIs](https://docs.soliditylang.org/en/latest/abi-spec.html) (functions, events, and errors)
- Contract addresses

Meanwhile, developers might also need:

- Source code (written in [Solidity](https://soliditylang.org/) and available on [Soldeer](https://soldeer.xyz/project/cartesi-rollups-contracts))
- Rust bindings (available on [crates.io](https://crates.io/crates/cartesi-rollups-contracts))
- Deployment scripts (written as [Cannonfiles](https://usecannon.com/))