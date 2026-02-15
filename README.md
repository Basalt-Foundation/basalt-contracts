# Basalt Bridge Contracts

Solidity smart contracts for the Basalt EVM bridge.

## Contracts

### BasaltBridge.sol

Core bridge contract handling cross-chain token locks and releases. Manages deposit tracking, multi-signature verification, and transfer finalization between Basalt and EVM-compatible chains.

### WBST.sol

Wrapped Basalt (WBST) ERC-20 token contract. Represents bridged BSLT tokens on EVM chains with mint/burn controlled by the bridge contract.

## Development

Contracts are written in Solidity and can be compiled with [Foundry](https://getfoundry.sh/) or [Hardhat](https://hardhat.org/).

## Related

- [Main Repository](https://github.com/Basalt-Foundation/basalt) — Basalt blockchain source code
- [Documentation](https://github.com/Basalt-Foundation/basalt-docs) — Technical documentation

## License

[Apache License 2.0](https://github.com/Basalt-Foundation/basalt/blob/main/LICENSE)
