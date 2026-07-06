This document specifies the changes necessary to implement the Output Indexing feature.

## 1. Motivation

The Rollups Node JSON-RPC request `cartesi_listOutputs` allows listing outputs emitted by an application and filtering them by output type and voucher destination. For example, the request below lists the first 50 outputs of the type "voucher" (identified by the selector `0x237a816f`), emitted by the application `my-app`, and targetting the address `0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266`.

```json
{
  "method": "cartesi_listOutputs",
  "params": {
    "application": "my-app",
    "output_type": "0x237a816f",
    "voucher_address": "0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266",
    "limit": 50,
    "offset": 0
  }
}
```

However, for some basic use cases, the filtering options available are not enough. One classic example is filtering vouchers by recipient address. For Ether transfers, we can filter vouchers by destination address, as shown in the example above. However, for other asset types, the recipient address is buried in the voucher payload, which the node cannot properly index. In order for the Rollups Node to properly index other asset-transfer outputs, they must have a top-level structure with indexable fields at known offsets. Rest assured, any arbitrary byte array would still be accepted as output by the Rollups Node and validated by the Rollups Contracts.

## 2. Changes to the Output Interface

In order to properly index fields related to asset transfers, the Cartesi Rollups and Cartesi Machine Emulator development teams have agreed with the addition of proper asset-transfer output types for ERC-20, ERC-721, and ERC-1155. Vouchers (which were renamed as CALL vouchers for added clarity) still enable Ether transfers and general on-chain interaction with other contracts. DELEGATECALL vouchers were removed, as they were mainly used for safe ERC-20 transfers, which are now fully supported as first-class citizens in the output interface. Furthermore, a 32-byte field was added to each canonical output type for application-specific metadata.

```solidity
struct Erc1155TransferItem { uint256 tokenId; uint256 value; }

function Notice                (bytes32 appContext, bytes calldata payload) external;
function CallVoucher           (bytes32 appContext, address destination, uint256 value, bytes calldata payload) external;
function Erc20Transfer         (bytes32 appContext, address recipient, address token, uint256 value) external;
function Erc721Transfer        (bytes32 appContext, address recipient, address token, uint256 tokenId) external;
function Erc1155Transfer       (bytes32 appContext, address recipient, address token, uint256 tokenId, uint256 value) external;
function Erc1155BatchTransfer  (bytes32 appContext, address recipient, address token, Erc1155TransferItem[] calldata items) external;
```

The encoding follows the [Solidity Contract ABI](https://docs.soliditylang.org/en/v0.8.35/abi-spec.html) for function calls: 4-byte selector, then one 32-byte word per head parameter, with dynamic `bytes` parameters encoded as an offset word in the head followed by a length word and padded data in the tail. Note the array of `Erc1155TransferItem` structs canonicalizes to `(uint256,uint256)[]`.

**Notice** — `Notice(bytes32,bytes)`

| 0xdd2a7453 (Notice) | appContext | 0x40 (offset) | length | payload |
|---|---|---|---|---|
| 4 bytes | 32 bytes | 32 bytes | 32 bytes | $32 \cdot \left\lceil \frac{\text{length}}{32} \right\rceil$ bytes |

**CallVoucher** — `CallVoucher(bytes32,address,uint256,bytes)`

| 0x6062d5e2 (CallVoucher) | appContext | destination | value | 0x80 (offset) | length | payload |
|---|---|---|---|---|---|---|
| 4 bytes | 32 bytes | 32 bytes | 32 bytes | 32 bytes | 32 bytes | $32 \cdot \left\lceil \frac{\text{length}}{32} \right\rceil$ bytes |

**Erc20Transfer** — `Erc20Transfer(bytes32,address,address,uint256)` (fully static, no tail)

| 0xcd5bd08c (Erc20Transfer) | appContext | recipient | token | value |
|---|---|---|---|---|
| 4 bytes | 32 bytes | 32 bytes | 32 bytes | 32 bytes |

**Erc721Transfer** — `Erc721Transfer(bytes32,address,address,uint256)`

| 0xc48121fd (Erc721Transfer) | appContext | recipient | token | tokenId |
|---|---|---|---|---|
| 4 bytes | 32 bytes | 32 bytes | 32 bytes | 32 bytes |

**Erc1155Transfer** — `Erc1155Transfer(bytes32,address,address,uint256,uint256)`

| 0xba112f83 (Erc1155Transfer) | appContext | recipient | token | tokenId | value |
|---|---|---|---|---|---|
| 4 bytes | 32 bytes | 32 bytes | 32 bytes | 32 bytes | 32 bytes |

**Erc1155BatchTransfer** — `Erc1155BatchTransfer(bytes32,address,address,(uint256,uint256)[])`

The array element is a static tuple (two `uint256` values), so each item occupies exactly 64 bytes in the tail, with no per-item offsets:

| 0x2d5a3c2e (Erc1155BatchTransfer) | appContext | recipient | token | 0x80 (offset) | length | items |
|---|---|---|---|---|---|---|
| 4 bytes | 32 bytes | 32 bytes | 32 bytes | 32 bytes | 32 bytes | $64 \cdot \text{length}$ bytes |

Two details worth noting: the offsets (0x40, 0x80) are measured from the start of the arguments (just after the selector) and equal 32 × (number of head words). For `Erc1155BatchTransfer`, `length` is the item count rather than a byte count, so the tail size is exactly 64 × (number of items) with no padding ceiling needed — each `Erc1155TransferItem` lays out as `tokenId` followed by `value`, 32 bytes each.

## 3. Output Semantics

This section specifies the semantics of each canonical output.

### 3.1. Notice

- `appContext`: `bytes32` - Application-specific (indexed)
- `payload`: `bytes` - Application-specific

Generic piece of non-executable information.

### 3.2. CALL Voucher

- `appContext`: `bytes32` (indexed) - Application-specific
- `destination`: `address` (indexed) - The address that will be called
- `value`: `uint256` - The amount of Wei to be transferred through the call
- `payload`: `bytes` - The payload, which—in the case of Solidity contracts—encodes a function call

Executes a generic `CALL` instruction from the context of the application contract, ensuring it succeeds, or propagating any error otherwise. When value is non-zero and payload is empty, it can be used to transfer Ether to the destination. Just like before, we can filter CALL vouchers by target address. Vouchers were renamed to CALL vouchers to clarify the underlying EVM opcode that is executed.

### 3.3. ERC-20 Transfer

- `appContext`: `bytes32` (indexed) - Application-specific
- `recipient`: `address` (indexed) - The address of the Ethereum account that will receive the ERC-20 token(s)
- `token`: `address` (indexed) - The address of the ERC-20 token contract
- `value`: `uint256` - The amount of ERC-20 tokens to be transferred to the recipient

(New!) Transfers ERC-20 token(s) locked in the application contract to an Ethereum account. More precisely, it calls `IERC20(token).transfer(recipient, value)` and ensures `true` is returned.

### 3.4. ERC-721 Transfer

- `appContext`: `bytes32` (indexed) - Application-specific
- `recipient`: `address` (indexed) - The address of the Ethereum account that will receive the ERC-721 token
- `token`: `address` (indexed) - The address of the ERC-721 token contract
- `tokenId`: `uint256` (indexed) - The ID of ERC-721 token to be transferred to the recipient

(New!) Transfers an ERC-721 token locked in the application contract to an Ethereum account. More precisely, it calls `IERC721(token).safeTransferFrom(appContract, recipient, tokenId)`.

### 3.5. ERC-1155 Transfer

- `appContext`: `bytes32` (indexed) - Application-specific
- `recipient`: `address` (indexed) - The address of the Ethereum account that will receive the ERC-1155 token(s)
- `token`: `address` (indexed) - The address of the ERC-1155 token contract
- `tokenId`: `uint256` (indexed) - The ID of ERC-1155 token(s) to be transferred to the recipient
- `value`: `uint256` - The amount of ERC-1155 tokens to be transferred to the recipient

(New!) Transfers ERC-1155 token(s) of the same ID locked in the application contract to an Ethereum account. More precisely, it calls `IERC1155(token).safeTransferFrom(appContract, recipient, tokenId, value, "")`.

### 3.6. ERC-1155 Batch Transfer

- `appContext`: `bytes32` (indexed) - Application-specific
- `recipient`: `address` (indexed) - The address of the Ethereum account that will receive the ERC-1155 token(s)
- `token`: `address` (indexed) - The address of the ERC-1155 token contract
- `items`: `(uint256,uint256)[]` - The IDs and amounts of ERC-1155 token(s) to be transferred to the recipient

(New!) Transfers ERC-1155 token(s) of multiple IDs locked in the application contract to an Ethereum account. More precisely, it unzips `items` into two separate arrays of `uint256` values (`tokenIds` and `values`), and calls `IERC1155(token).safeBatchTransferFrom(appContract, recipient, tokenIds, values, "")`.

## 4. Impact

This feature requires a few changes to the following components:

- Rollups Contracts:
  - Update `Outputs` interface
  - Update implementation of `executeOutput` in `Application` contract
  - Remove safe ERC-20 transfer contract (only used as DELEGATECALL voucher target)
  - Update implementation of `buildWithdrawalOutput` in `UsdWithdrawalOutputBuilder` contract
  - Update implementation of `buildRefundOutput` in `RefundOutputBuilder` contract
  - Update tests
  - Update deployment scripts

- Cartesi Machine Tools Library (libcmt):
  - Update interface
  - Update implementation
  - Update tests

- Rollups Node:
  - Update JSON-RPC schema
  - Update `cartesi_getOutput` and `cartesi_listOutputs` JSON-RPC request handling
  - Update database indexes for the canonical output types
  - Update tests