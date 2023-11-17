We follow the [Semantic Versioning](https://semver.org/) specification. We must, therefore, define a public API.

In order to interact with deployed contracts, users generally need:

- Contract [ABIs](https://docs.soliditylang.org/en/latest/abi-spec.html) (constructor, functions, events, and errors)
- Contract addresses

Meanwhile, developers might also need:

- Source code (written in [Solidity](https://soliditylang.org/))
- TypeScript bindings (for [`ethers.js`](https://docs.ethers.org/v5/))
- Contract artifacts (for [`hardhat`](https://hardhat.org/))
- Deployment scripts and artifacts (for [`hardhat-deploy`](https://www.npmjs.com/package/hardhat-deploy))