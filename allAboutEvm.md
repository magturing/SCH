Ethereum Accounts, Transactions, and EVM
1. Accounts in Ethereum
1.1 Externally Owned Accounts (EOAs)

    Controlled by people: Yes (private keys managed by users or wallets).

    Trigger transactions: Yes (they can sign and send transactions).

    Code and storage: No (they only hold ETH and tokens).

1.2 Smart Contracts (SCs)

    Controlled by people: No (controlled by code once deployed).

    Trigger transactions: No (cannot initiate transactions autonomously; can only respond to calls).

    Code and storage: Yes (contain executable code and persistent storage).

2. Transactions in Ethereum

A transaction can:

    Include or exclude ETH (value transfer optional).

    Target an EOA or a Smart Contract.

    Include or exclude data.

2.1 Transaction Scenarios

    Without data → EOA: Simple ETH transfer.

    Without data → SC:

        receive(): Executes if defined for ETH transfers.

        fallback(): Executes if receive() is missing but fallback is defined.

        Fail: If neither function exists.

    With data → EOA: Data ignored; treated as a simple transfer.

    With data → SC:

        Signature found: Calls the corresponding function.

        Signature not found: Triggers fallback().

3. EVM Components
3.1 Persistent Components

    Program Code: Immutable bytecode of the contract.

    Program Storage: Key-value store for contract data (persistent between transactions).

    Machine State: Includes storage root, balances, and nonce.

3.2 Global Variables

    Block: Data like block.timestamp, block.number.

    Transaction: Data like tx.gasprice, tx.origin.

    Message: Includes msg.sender, msg.value, msg.data.

3.3 Other Components

    Program Counter (PC): Tracks the next instruction to execute.

    Available Gas: Determines execution budget (prevents infinite loops).

    Stack: Last-In-First-Out (LIFO) data structure (max depth: 1024).

    Memory (Volatile): Temporary space, cleared after transaction.

Security Relevance of Components

    Gas: Gas exhaustion can lead to DoS vulnerabilities.

    Storage: Uninitialized storage can leak sensitive data.

    Message variables: tx.origin misuse can cause phishing attacks.

4. Transaction Lifecycle

    Creation: Signed by an EOA using a private key.

    Broadcast: Sent to the Ethereum network.

    Validation: Miners validate nonce, gas, and signatures.

    Execution:

        Updates state (balances, storage).

        May trigger contract calls.

        Consumes gas step-by-step.

    Finalization: Transaction is included in a block and becomes immutable after confirmations.

Security Risks:

    Reentrancy: External calls during execution can re-enter and drain funds.

    Gas griefing: Manipulation of gas limits can cause DoS.

    Front-running: Miners/validators exploit transaction ordering.

5. Types of Calls in Smart Contracts
5.1 External Calls

    Syntax: contractInstance.functionName()

    Risk:

        Reentrancy if state changes occur after the call.

        Failure to handle returned values (call() vs transfer() vs send()).

5.2 Delegatecall

    Definition: Executes code of another contract in the context of the caller's storage.

    Risk:

        Storage collision.

        Privilege escalation if malicious code is executed.

5.3 Staticcall

    Definition: Call that cannot modify state (read-only).

    Risk:

        Safe for reading, but attackers can manipulate return values from malicious contracts.

5.4 Call vs. Transfer vs. Send

    Transfer: Forwards 2300 gas, reverts on failure.

    Send: Forwards 2300 gas, returns false on failure (needs explicit check).

    Call: Forwards all gas, returns success/failure (prone to reentrancy).

Security Example: Delegatecall

// Vulnerable
contract Proxy {
    address public implementation;

    function upgrade(address newImplementation) public {
        implementation = newImplementation;
    }

    function execute(bytes memory data) public {
        (bool success,) = implementation.delegatecall(data);
        require(success);
    }
}

    Attack: Attacker upgrades implementation to malicious contract and takes over storage.

6. Security Best Practices

    Use checks-effects-interactions pattern.

    Avoid tx.origin for authentication.

    Validate external calls and delegatecall targets.

    Implement reentrancy guards.

    Use OpenZeppelin libraries for safe patterns.