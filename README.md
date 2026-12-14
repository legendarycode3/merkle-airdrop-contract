# Merkle Airdrop Smart Contract
A Solidity-based Merkle Airdrop system , that enables eligible users to claim ERC-20 tokens using Merkle proofs and EIP-712 Signatures. </br>
Build with `Solidity`, `Foundry`, `OpenZeppelin`, `Murky` and `Foundry DevOps`, the project demonstrates a gas-effecient approach to verifying a large whitelist on-chain without storing every eligible address in contract storage.



## Project Overview
The `Merkle Airdrop` is a soidity based token destribution system that allows ERC-20 tokens to be claimed by a predefined set of eligible addresses. </br>
Instead of storing the complete waitlist and individual token allocations directly onchain, the project uses a `Merkle tree` to effectively represent and verify claim eligibility. </br>
The resulting `Merkle root` is stored in the `MerkleAirdrop` contract , while users provide a merkle proof to cryptographically prove that their address and allocated token amount are included in the distribution. </br>
The claim process is secured with `EIP-712 typed structure data` and and `ECDSA signature`, allowing the contract to verify that the provided claim  authorization was signed by the eligible account.  </br>
Once all verification checks pass, the contract marks the account as claimed, emits a `Claim` event , and securely transfers the allocated ERC-20 tokens to the recipient using openzeppelin's `SafeERC20` implementation. </br>
The project also includes Foundry scripts for generating Merkle tree data, deploying and funding the airdrop contracts, and interacting with the deployed airdrop system.  </br>

**Core Claim Flow** 

```shell

Whitelist Data
     │
     ▼
GenerateInput.s.sol
     │
     ▼
input.json
     │
     ▼
MakeMerkle.s.sol
     │
     ├── Merkle Leaves
     ├── Merkle Proofs
     └── Merkle Root
     │
     ▼
DeployMerkleAirdrop.s.sol
     │
     ├── Deploy BagelToken
     ├── Deploy MerkleAirdrop
     └── Fund Airdrop Contract
     │
     ▼
User Claim
     │
     ├── EIP-712 Signature
     ├── Merkle Proof
     └── Claim Amount
     │
     ▼
MerkleAirdrop.claim()
     │
     ▼
ERC-20 Tokens Transferred
```



## Features
* **Merkle Tree-Based Eligibility Verification:** Uses a `Merkle tree` to represent eligible addresses and their token allocations without storing the complete whitelist directly on-chain.
* **Gas-Effecient On-Chain Verification:** Stores only the `Merkle root` on-chain while users provide their individual Merkle proofs during claims, significantly reducing on-chain storage requirements.
* **ERC-20 Token Distribution:** Distributes ERC-20 tokens to eligible users based on the allocation encoded in their Merkle leaf.
* **ERC-712 Typed-Data Signing:** Uses `ERC-712 structure data` to create a standardized and domain-separated 
 message for claim authoriization.
* **ECDSA Signature Verification:** Recovers the signer from the provided signature and verifies that it matches the eligible claiming account.
* **Duplicate Claim Potection:** Tracks successful claims using a mapping to ensure that an eligble address can not claim thesame allocation more than once.
* **Secure ERC-20 Transfers:** Uses Openzeppelin's `SafeERC20` implementation to safely transfer tokens to successful claimants.
* **Common Errors:** Uses Solidity `custom errors` instead of traditional revert strings to provide clearer failure conditions while reducing revert data overhead.
* **Immutable Configuration:** Stores the `Merkle root` and airdrop token s immutable values, preventing them from been changed after deployment.
* **Third-Party Gas Player Support:** Allows an account other than the eligible user to submit the claim transaction and pay the gas while the allocated tokens are sent directly to the eligible account.
* **Automated Merkle Tee Generation:** Provides foundry scripts that generates merkle leaves, proofs, and the Merkle root from predefined claim data.
* **JSON-Based Claim Data:** Generates and store Merkle input and output data in JSON file, making claim allocations  and proofs easier to inspect and manage.
* **Automated Contract Deployment:** Includes Foundry deployment scripts for deploying the ERC-20 token , Merkle Airdrop contract and funding the airdrop with the required token allocations.
* **Foundry-Based Testing:** Includes Automated Foundry tests, covering the core claim flow, including EIP-712 signing. Merkle Proof Verification, Token distibution and third party gas payment.
* **zksync-Aware Testing:** Includes chain-aware deployment logic that supports testing the airdrop flow across standard EVM environments and zksync-compatible environments.
* **Open-Zeppelin Security Primitives:** Leverages battle-tested Openzeppelin implementations for `ERC-20 , Ownable, MerkleProof,  EIP-712, ECDSA, SafeERC20` functionality.



## Smart Contracts
**MerkleAirdrop.sol - Airdrop Distribution and Claim Verification** 
The core contract responsible for claim eligibiity, validating EIP-712 signatures, preventing duplicate  claims, and distributing ERC-20 tokens to eligible accounts. </br>
The contract combines `Merkle proof verification,  EIP-712 typed-data hashing, and ECDSA signature recovery` to ensure that a claim satisfiesthe required eligibility and authorization checks before tokens are transfered. </br>

Key Responsibilites Include: </br>
* **Merkle Root Management** Stores the immutable Merkle root used to verify eligible addresses and their token allocations.
* **Claim Verification:** Validates each submitted  Merkle Proof against the stored root to comfirm that the claiment and requested amount belong to the distribution.
* **Signature Verification:** Uses EIP-712 and ECDSA  to verify that the provided signature was produced by the private key associated with the claiming account.
* **Duplicate Claim Prevention:** Tracks successful claims using a mapping to prevent thesame address from claiming more than once.
* **ERC-20 Token Distribution:** Transfers he allocated tokens to the eligible account using OpenZeppelin's SafeERC20 library.
* **Claim Event Emission:** Emits a claim event after successful verification to support transaction tracking and event monitoring.
* **Custom Error Handling:** Uses custom errors to identify invalid proofs , previously claimed allocations, and invalid signature. </br>

The contract uses the followning OpenZeppeling components: </br>
* MerkleProof - verifies Merkle proofs against the configured root.
* EIP712 - constructs domain-separated typed-data hashes for claim signatures.
* ECDSA - recovers the signer from the provided signature.
* SafeERC20 - provides safer ERC-20 token transfer handling.

The Merkle root and token address are immutable after deployment , making the airdrop configuration fixed for the lifetime of the contract.

**BagelToken.sol  - ERC20 Airdrop Token** </br>
A stable mintable ERC-20 token contract that serves as the distribution token for the airdrop system. It inherits OpenZeppelin's ERC20 and ownable contracts to provide standard token functionality and access- controlled minting.

Key Responsibilities Include: </br>
* **ERC-20 Token Functionality**: Inherits standard ERC-20 behavior , including token transfers , balances and allowances.
* **Owner-Restricted Minting**: Implement a mint() function protected by onlyOwner , allowing ony the token owner to create additional tokens.
* **Airdrop Funding**: Supplies the tokens that are transferred to the MerkleAirdrop contract for distribution to claiments.
* **Development and Testing**: Provides a simple token impplementation for demonstrating the deployment , funding and claiming workflow.
  
The BagelToken contract is intended primarily as demonstraction and testing token for this project. A production deployment should use a token whose functionality , permissions, and suitability has been evaluated for the intented application.



## Project Structure
The project follows a modular foundry directory structure , separating smart contracts, deployment scripts, Merkle tree generation , automated tests,, and project dependencies.  
```shell
     merkle-airdrop/
│
├── src/                              # Smart contract source files
│   ├── BagelToken.sol                # ERC-20 token used for the airdrop
│   └── MerkleAirdrop.sol             # Core airdrop and claim verification contract
│
├── script/                           # Deployment and automation scripts
│   ├── DeployMerkleAirdrop.s.sol     # Deploys and funds the airdrop contracts
│   ├── GenerateInput.s.sol           # Generates the initial whitelist JSON
│   ├── MakeMerkle.s.sol              # Generates Merkle root, leaves, and proofs
│   ├── Interact.s.sol                # Interacts with the deployed airdrop contract
│   │
│   └── target/                       # Generated Merkle tree data
│       ├── input.json                # Whitelist addresses and token allocations
│       └── output.json               # Generated Merkle root, leaves, and proofs
│
├── test/                             # Automated smart contract tests
│   └── MerkleAirdrop.t.sol           # Merkle Airdrop contract test suite
│
├── lib/                              # External Foundry dependencies
│   ├── forge-std/                    # Foundry testing and scripting utilities
│   ├── foundry-devops/               # Deployment and chain utilities
│   └── murky/                        # Merkle tree generation library
│
├── .gitignore                        # Files and directories excluded from Git
├── foundry.toml                      # Foundry project configuration
├── LICENSE                           # Project license
└── README.md                         # Project documentation
```

### Directories Responsibilities 
* **src/ — Smart Contracts:** Contains the Solidity source files, including the core Merkle Airdrop contract and the ERC-20 token contract.
* **script/ — Deployment and Automation:** Contains Foundry scripts for generating whitelist data , constructing Merkle trees, deploying ontracts , funding the airdrop and executing the claim transactions.
* **script/target/ — Generate Merkle Data:** Stores the JSON input and output files containning the whitelist, toke allocations, Merkle root, leaves, and corresponding proofs.
* **test/ — Automated Testing:**  Contains Foundry test cases for validating contract deployment, signature verification, Merkle proof verification, claim execution , and token distribution.
* **Lib/ —  External Dependencies:** Contains the external libraries and development utilities installed through Foundry, including Forge Standard Library , FOundry DevOps and Murky.
* **Foundry.toml — Project Configuration:** Defines foundry settings, including solidity compiler configuration, source directories, test paths, and dependency settings.
* **README.md —  Project Documentation:** Provides an overview of the project, architecture, features, smart contracts, installation instructions, usage and security considerations.




## Gas Optimization
The project incorporates several Solidity and smart contract design techniques aimed at reducing unnecessary on-chain storage, minimizing execution overhead, and  improving the efficiency of the token distribution process.
1. **Immutable State Variables**: The Merkle root and ERC-20 token address are declared as immutable because their values are established during contract deployment and remain unchanged throughout the contract's lifetime.
2. **Custom Error Handling:** The contract uses Solidity custom errors instead of traditional revert strings to handle unsuccessful claim attempts. Custom errors return encoded error identifiers rather than descriptive string messages, reducing the amount of revert data required when a transaction fails. They also provide clearly defined failure conditions for invalid Merkle proofs, previously claimed allocations, and invalid signatures, making error handling more efficient and easier to maintain.
3. **Merkle Tree-Based Eligibility Verification:** The project uses Merkle tree to represent the complete whitelist of eligible addresses and thier token allocations without storing every entry directly in a contract storage. Instead, only the Merkle rootis stored in the MerkleAirdrop contract, while each claiment supplies a corresponding Merkle proof during the claim process.  This significantly reduced the storage requirements and transaction cost associated with maintaining a complete on-chain whitelist , making the distribution system more scalable as the number of eligible participants increases.
4. **Off-Chain Merkle Tree Generation:** Merkle tree construction, leaf hashing, and proof generation are performed off-chain using Foundry  script and Murky library. The generated merkle root, leaves, and proofs ae stored in JSON files, allowing the smart contract to perform only the verification requuired for individual claims. Moving Merkle tree generation outside the blockchain eliminates the need for the contract to perform these computationally intensive operations on-chain and keeps the claim process more efficient.
5. **Mapping-Based Claim Tracking:** The contract uses mapping to maintain the claim status of individual addresses rather than storing and searching through an array of previously claimed participants. This provides direct key-based access when checking whether an account has lready claimed allocation, avoiding the increasing computational overhead associated with iteracting through a collection of addresses. It also provides an efficient way to enforce the one-claim-claim-per-address restriction.
6. **Calldata Optimization:**  The claim()  function accepts the Merkle proofs as a calldata parameter and is declared external because it is to be called from outside the contract. Using calldata allows the contract to read the externally supplied proof directly from transaction data without unneccessarily copying the dynamic array into memory. This reduces avoidable memory operations and helps keep the claim verification process efficient.
7. **Minimal On-Chain Storage:** The contract maintains only the essential state required for claim verification and token distribution, including the immutabele Merkle root, immutable ERC-20 token token address , and mapping used to track successful claims. It avoids maintaining a complete on-chain whitelist or storing unnecessary participant information. Minimizing persistent storage is an important optimization because Solidity storage operations, particularly new storage writes, can contribute significantly to tansaction gas costs.
8. **Early Claim Validation:** The claim() function performs it initial validation checks before prceeding with the remaining claim operations. It first checks whether the account has already claimed and verifies the applied signature before performing Merkle Proof Verification. This validation order allows the contract to reject previously claimed accounts




## Security Consideration
* **Merkle Root Integrity:** The Merkle root acts as the cryptographic source of truth for eligible addresses and their token allocations. An incorrect or malicious root could result in invalid eligibility rules, so the root should be generated from trusted claim data and independently verified before deployment.
* **Merkle Proof Verification:** Each claim must include a valid Merkle proof that connects the clainment's address and allocated amount to be stored Merkle root. This prevents users from modifying their claim amount or claiming  an allocation that is not included in the configured distribution.
* **:EIP-712 Signature Verification** Claims use EIP-712 `typed-data hashing` to produce a domain-separated claim message. The contract uses OpenZeppelin's `ECDSA` implementation to recover the signer and verifies that the recovered address matches the supplied claiming account. 
* **Claimant Signature Requirement:** The signature verification ensures that the eligible account controls the private key associated with the address included in the claim. A third-party may submit the transaction and pay the gas, but they cannot substitute another account's signature for the eligible claiment.
* **Double-Claim Protection:** The contract maintains a `_hasClaimed` mapping to track successfu claims. Once an account has completed a valid claim, subsequent attempts from thesame account are rejected with `MerkleAirdrop__AlreadyClaimed`.
* **Safe ERC-20 Transfers:** Token distributions use OpenZeppelin's `SafeERC20` library to provide safer ERC-20 transfer handling and compatibility with tokens that may not strictly follow the expected ERC-20  return-value behavior.
* **Immutable Airdrop Configuration:** The Merkle root and airdrop token are stored as immutable values and cannot be modified after deployment. This prevent the eligibility configuration or token address from being changed after the contract has been deployed.
* **Checks Before State Changes:** The `claim()` function performs its validation checks before making the account as claimed or transfering tokens. The contact verifies the claim status, signature, and Merkle proof before executing the successful claim state changes.
* **Claim Amount Integrity:** The claimed token amount is included in the Merkle leaf together with the claiment's address. A user therefore cannot simply request a larger allocation without possessing a valid merkle proof coressponding to that address and amount.
* **Reply Protection Through Claim Tracking:** Even when a valid signature and Merkle  proof are reused, the `s_hasClaimed` mapping prevents thesame account from successfully claiming claiming multiple times from thesame deployed airdrop contract.
* **EIP-712 Domain Separation:** The contract uses an EIP-712 domain with a name `MerkleAirdrop` , helping ensure that signed claim messages are associated with intended signing domain , rather than being treated as generic signature.
* **Trusted Off-Chain Merkle Generation:** The security of the distribution depends partly on the correctness of the off-chain Merkle tree generation process. The generated leaves, proofs, allocations, and final root should be verified before the root is deployed.
* **Airdrop Funding Requirement:** Thecontract must holda sufficient balance of the configured ERC-20 token to fulfil the valid claims. If the contract is underfunded , otherwise valid claims can fail when the token transfer is attempted.
* **Trusted Off-Chain Merkle Generation**: The security of the distribution depends partly on the correctness of the off-chain Merkle tree generation process. The generated leaves , proofs, allocations, and final root should be verified before the root is deployed.
* **Secure Development Credentials**: Development scripts may contain test addresses , signatures and configuration values. Production deployment should use secure key management and must never expose private keys or sensitive credentials in source code or version control.
* **Production Security Review:** Although the implementation uses established Openzeppelin cryptograhic and token-handling primitives,  the contract should undergo appropiate testing and an independent security review before being used to distribute valuable assets in production.




## Foundry

**Foundry is a blazing fast, portable and modular toolkit for Ethereum application development written in Rust.**

Foundry consists of:

- **Forge**: Ethereum testing framework (like Truffle, Hardhat and DappTools).
- **Cast**: Swiss army knife for interacting with EVM smart contracts, sending transactions and getting chain data.
- **Anvil**: Local Ethereum node, akin to Ganache, Hardhat Network.
- **Chisel**: Fast, utilitarian, and verbose solidity REPL.

## Documentation

https://book.getfoundry.sh/

## Usage

### Build

```shell
$ forge build
```

### Test

```shell
$ forge test
```

### Format

```shell
$ forge fmt
```

### Gas Snapshots

```shell
$ forge snapshot
```

### Anvil

```shell
$ anvil
```

### Deploy

```shell
$ forge script script/Counter.s.sol:CounterScript --rpc-url <your_rpc_url> --private-key <your_private_key>
```

### Cast

```shell
$ cast <subcommand>
```

### Help

```shell
$ forge --help
$ anvil --help
$ cast --help
```
