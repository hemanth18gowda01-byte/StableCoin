1. Relative Stability : Anchored or Pegged -> $1
    1. Chainlink price feed 
    2. Set a function that exchanges ETH & BTC -> $$
2. Stability Mechanism (Minting) : Algorithmic (Decentralized)
    1. People can only mint the stablecoin with enough collateral (coded)
3. Collateral : Exogenous (Crypto)
    1. wETH
    2. wBTC


# Introduction to Decentralized Finance (DeFi)

A beginner-friendly introduction to the ideas, technologies,
applications, and risks behind decentralized finance.

## Table of Contents

-   [1. What Is DeFi?](#1-what-is-defi)
-   [2. Traditional Finance vs. DeFi](#2-traditional-finance-vs-defi)
-   [3. How DeFi Works](#3-how-defi-works)
-   [4. Core Building Blocks](#4-core-building-blocks)
-   [5. Common DeFi Applications](#5-common-defi-applications)
-   [6. Example: A Decentralized Token
    Swap](#6-example-a-decentralized-token-swap)
-   [7. Benefits of DeFi](#7-benefits-of-defi)
-   [8. Risks and Limitations](#8-risks-and-limitations)
-   [9. Security Best Practices](#9-security-best-practices)
-   [10. Getting Started with DeFi](#10-getting-started-with-defi)
-   [11. Key Terms](#11-key-terms)
-   [12. Conclusion](#12-conclusion)
-   [13. Further Learning](#13-further-learning)

## 1. What Is DeFi?

**Decentralized Finance (DeFi)** is an ecosystem of financial
applications built primarily on public blockchain networks. It aims to
provide financial services---such as exchanging assets, lending,
borrowing, and earning returns---through software protocols rather than
relying entirely on traditional intermediaries such as banks or brokers.

DeFi applications commonly use **smart contracts**: programs deployed on
a blockchain that execute when their defined conditions are met.

The goal is to make financial services more open, programmable, and
accessible to people who have an internet connection and the required
digital assets. However, access does not automatically mean that a
service is safe, regulated, or suitable for every user.

## 2. Traditional Finance vs. DeFi

  -----------------------------------------------------------------------
  Traditional finance                 Decentralized finance
  ----------------------------------- -----------------------------------
  Often relies on banks, brokers, and Uses blockchain networks and smart
  payment providers.                  contracts.

  Accounts are generally managed by   Users often control their own
  institutions.                       wallets and private keys.

  Transactions may depend on business Blockchain applications can
  hours and intermediary processes.   generally operate around the clock.

  Rules and records are maintained by Transactions and contract activity
  institutions and their systems.     are recorded on a public
                                      blockchain.

  Access may depend on location,      Some protocols are publicly
  identity checks, and institutional  accessible, subject to network,
  approval.                           legal, and protocol restrictions.
  -----------------------------------------------------------------------

DeFi does not eliminate every intermediary. Users may still rely on
wallet software, stablecoin issuers, websites, infrastructure providers,
and centralized exchanges.

## 3. How DeFi Works

A typical DeFi interaction involves several parts:

1.  **Blockchain network:** A distributed network maintains a shared
    transaction history. Ethereum is one well-known example.
2.  **Wallet:** A software or hardware wallet lets a user manage
    cryptographic keys and authorize transactions.
3.  **Smart contract:** The contract contains the rules for an
    application, such as how a token swap or loan is processed.
4.  **User transaction:** The wallet signs a transaction requesting an
    action.
5.  **Network execution:** Blockchain validators or other network
    participants process the transaction according to the network's
    rules.
6.  **On-chain result:** The resulting state change is recorded on the
    blockchain.

### A simple example

Suppose a user wants to exchange Token A for Token B using a
decentralized exchange (DEX).

-   The user connects a wallet to the DEX interface.
-   The interface prepares a transaction that interacts with the
    exchange's smart contracts.
-   The user reviews and signs the transaction.
-   The blockchain processes it.
-   If the transaction succeeds, the wallet receives Token B, minus
    applicable fees and price impact.

The website is an interface; the smart contract and blockchain handle
the on-chain operation. The user should still verify the network,
contract, token, amount, and transaction details.

## 4. Core Building Blocks

### 4.1 Blockchain

A blockchain is a shared digital ledger maintained by a distributed
network. It records transactions in a way that makes historical changes
difficult, and often impractical, to carry out without detection or
network consensus.

### 4.2 Smart Contracts

Smart contracts are programs deployed to a blockchain. They can hold and
transfer digital assets and enforce programmed rules.

They are not automatically correct or secure. Coding mistakes, design
flaws, compromised administrative keys, and unexpected interactions can
cause losses.

### 4.3 Crypto Wallets

A wallet manages the keys used to access blockchain accounts and
authorize transactions.

-   **Private key / seed phrase:** Secret information that can grant
    control over assets. Anyone who obtains it may be able to take those
    assets.
-   **Public address:** An identifier that can be shared to receive
    assets.
-   **Custodial wallet:** A service provider controls the keys on the
    user's behalf.
-   **Self-custody wallet:** The user controls the keys and is
    responsible for protecting them.

Never share a seed phrase or private key with another person or website.

### 4.4 Tokens

Tokens are digital assets represented on a blockchain. They may
represent utility, governance rights, claims on assets, or other
functions defined by their design.

A token's name or ticker is not proof of authenticity. Different tokens
can use similar names, so contract addresses matter.

### 4.5 Stablecoins

Stablecoins are tokens designed to track the value of another asset,
often a currency such as the US dollar. They may be backed by reserves,
crypto collateral, or algorithmic mechanisms.

Stablecoins can lose their intended peg. Their safety depends on factors
such as reserve quality, redemption arrangements, collateral,
governance, and market conditions.

### 4.6 Oracles

Smart contracts cannot automatically access arbitrary real-world
information. **Oracles** provide external data---such as asset
prices---to blockchain applications.

Incorrect, delayed, manipulated, or unavailable oracle data can create
serious risks for DeFi protocols.

## 5. Common DeFi Applications

### 5.1 Decentralized Exchanges (DEXs)

DEXs allow users to exchange tokens through smart contracts. Many use
**automated market makers (AMMs)**, which use liquidity pools rather
than a conventional order book.

### 5.2 Lending and Borrowing

DeFi lending protocols let users supply assets to a pool and may allow
other users to borrow from it. Borrowers commonly provide collateral.

If collateral value falls below a required threshold, the protocol may
liquidate some or all of it to protect the lending pool.

### 5.3 Liquidity Provision

Users can deposit token pairs into liquidity pools to facilitate swaps.
They may receive a portion of trading fees or other incentives.

Liquidity providers face risks, including impermanent loss,
smart-contract vulnerabilities, and changes in token prices.

### 5.4 Yield Farming

Yield farming means moving or supplying crypto assets to DeFi protocols
to seek rewards. Advertised yields can change quickly and may include
incentives that are not sustainable.

A high displayed annual percentage yield (APY) is not a guarantee of
profit.

### 5.5 Decentralized Autonomous Organizations (DAOs)

A DAO is an organization that uses blockchain-based tools and governance
processes to coordinate decisions. Governance may involve token-based
voting, delegated voting, or other mechanisms.

Token voting does not necessarily mean that every participant has equal
influence.

## 6. Example: A Decentralized Token Swap

Consider a user exchanging Token A for Token B through an AMM-based DEX.

1.  The user selects the token pair and enters the amount.
2.  The DEX interface estimates the output using the pool's current
    state.
3.  The interface displays an estimated price, network fee, and possible
    price impact.
4.  The user checks the token contract addresses and transaction
    details.
5.  The wallet asks the user to approve or sign the required
    transaction.
6.  The smart contract executes the swap if its conditions are met.
7.  The blockchain records the transaction and the wallet balance
    updates.

Important concepts:

-   **Liquidity pool:** Tokens deposited in a smart contract to support
    trading.
-   **Slippage:** The difference between the expected and executed
    price.
-   **Gas fee:** The network fee paid to process a transaction.
-   **Price impact:** The effect of a trade on the pool's price.
-   **Token approval:** Permission for a smart contract to transfer a
    specified token amount.

A transaction can fail and still consume a network fee. Always review
approvals and avoid granting unlimited permissions when they are
unnecessary.

## 7. Benefits of DeFi

-   **Open access:** Many applications are available to anyone who can
    use the supported network, subject to applicable restrictions.
-   **Transparency:** Public blockchains allow users to inspect many
    transactions and contract interactions.
-   **Programmability:** Smart contracts can combine financial
    operations into automated workflows.
-   **Composability:** Applications can interact with other protocols,
    sometimes described as "money legos."
-   **Continuous operation:** Many protocols operate without
    conventional banking hours.
-   **Self-custody:** Users can retain direct control of their assets
    when using self-custody wallets.

These are potential benefits, not guarantees. Actual access,
transparency, decentralization, and reliability vary by protocol.

## 8. Risks and Limitations

DeFi involves substantial technical, financial, and operational risks.

### 8.1 Smart-Contract Vulnerabilities

A bug or exploit in a contract can allow attackers to drain funds or
disrupt a protocol. Audits can reduce some risks but cannot guarantee
security.

### 8.2 Private-Key Loss or Theft

If a user loses their seed phrase or an attacker obtains it, the user
may permanently lose control of their assets. Blockchain transactions
are generally difficult or impossible to reverse.

### 8.3 Scams and Phishing

Fake websites, malicious tokens, impersonation, and fraudulent
investment offers are common threats. A familiar logo or
professional-looking website does not prove legitimacy.

### 8.4 Market Volatility

Crypto asset prices can change sharply. Collateral values, liquidity,
and the value of rewards may fall quickly.

### 8.5 Liquidation Risk

Borrowers may lose collateral if its value falls or if protocol
parameters change. Liquidations may happen rapidly during volatile
markets.

### 8.6 Liquidity and Slippage

A pool with limited liquidity may produce poor execution prices. Users
may receive fewer tokens than expected.

### 8.7 Governance and Centralization

A protocol may have administrators, upgrade keys, concentrated voting
power, or dependencies on centralized infrastructure. These can create
control and failure risks.

### 8.8 Regulatory and Tax Uncertainty

Rules differ across jurisdictions and may change. Users should
understand the laws and tax obligations that apply where they live.

## 9. Security Best Practices

-   Use official project documentation to find application links; beware
    of sponsored search results and impersonation.
-   Verify the blockchain network and token contract address before
    interacting.
-   Keep seed phrases and private keys offline and secret.
-   Never enter a seed phrase into a website to "verify" or
    "synchronize" a wallet.
-   Use a separate wallet with limited funds for experimentation.
-   Review transaction details and token approvals before signing.
-   Revoke unnecessary token approvals using a trustworthy tool.
-   Be cautious of unsolicited messages, airdrops, and guaranteed-return
    claims.
-   Research audits, known incidents, protocol documentation, and
    upgrade permissions.
-   Remember that an audit is not a guarantee that a protocol is safe.

## 10. Getting Started with DeFi

A cautious learning path:

1.  Learn the basics of blockchain, public-key cryptography, wallets,
    and transaction signing.
2.  Understand gas fees, tokens, stablecoins, and smart contracts.
3.  Explore a blockchain test network and use test tokens that have no
    real-world value.
4.  Read the documentation of a simple open-source token or DEX
    contract.
5.  Learn how to inspect transactions and contract addresses with a
    block explorer.
6.  Study common vulnerabilities such as re-entrancy, access-control
    mistakes, oracle manipulation, and arithmetic or accounting errors.
7.  Only consider real-asset interactions after understanding the risks,
    fees, and legal requirements.

**Learning note:** Test networks are useful for practice, but their
tokens are not real money and test-network behavior may differ from
production systems.


## 11. Key Terms

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  DeFi                                Financial applications built using
                                      blockchain technology and smart
                                      contracts.

  Blockchain                          A distributed ledger maintained by
                                      a network of participants.

  Smart contract                      A program deployed on a blockchain.

  Wallet                              Software or hardware used to manage
                                      keys and authorize transactions.

  Private key                         Secret cryptographic information
                                      used to authorize control of an
                                      account.

  Public address                      An identifier used to receive
                                      blockchain assets.

  Token                               A digital asset represented on a
                                      blockchain.

  Stablecoin                          A token designed to track the value
                                      of another asset.

  DEX                                 A decentralized exchange that
                                      enables token trading through
                                      blockchain protocols.

  AMM                                 An automated market maker that uses
                                      a formula and liquidity pools to
                                      price trades.

  Liquidity pool                      Assets deposited in a smart
                                      contract to support protocol
                                      activity.

  Gas fee                             A fee paid to process a transaction
                                      on a blockchain network.

  Slippage                            The difference between an expected
                                      trade price and its execution
                                      price.

  Oracle                              A system that supplies external
                                      data to smart contracts.

  DAO                                 A group coordinated through
                                      blockchain-based governance
                                      mechanisms.

  TVL                                 Total value locked; an estimate of
                                      assets deposited in a protocol's
                                      contracts.

  APY                                 Annual percentage yield; a measure
                                      of annualized returns that may
                                      include compounding.
  -----------------------------------------------------------------------


## 12. Conclusion

Decentralized Finance uses blockchains and smart contracts to create
financial applications that can operate without relying entirely on
traditional intermediaries. It introduces useful ideas such as open
access, self-custody, transparency, and programmable financial services.

However, DeFi also introduces risks involving software vulnerabilities,
private-key security, scams, volatile markets, liquidity, governance,
and regulation. Understanding how a protocol works---and what can go
wrong---is more important than chasing advertised returns.

## 13. Further Learning

Use primary documentation and educational resources when studying DeFi:

-   [Ethereum Documentation](https://ethereum.org/en/developers/docs/)
    --- blockchain and smart-contract fundamentals.
-   [Ethereum.org: DeFi](https://ethereum.org/en/defi/) --- an overview
    of decentralized finance.
-   [Solidity Documentation](https://docs.soliditylang.org/) --- the
    Solidity smart-contract programming language.
-   [OpenZeppelin Documentation](https://docs.openzeppelin.com/) ---
    reusable smart-contract libraries and security guidance.
-   [OWASP Smart Contract Security](https://scs.owasp.org/) ---
    smart-contract security risks and resources.

------------------------------------------------------------------------

**Disclaimer:** This README is for educational purposes only. It is not
financial, investment, legal, or tax advice. DeFi activities can result
in the loss of some or all funds. Do your own research and comply with
applicable laws.


<h1>ChainLink</h1>

# Chainlink Automation with Foundry

> **Documentation status --- December 2026**
>
> This guide teaches the traditional Chainlink Automation (formerly
> Keepers) contract workflow using Foundry. Chainlink's documentation
> states that Automation v1.x was deprecated on June 30, 2026, and
> Automation v2.1 was deprecated on July 31, 2026 (testnet: June 24,
> 2026). Use this material for learning, maintaining legacy projects,
> and understanding the `checkUpkeep` / `performUpkeep` pattern. For new
> production automation, evaluate the **Chainlink Runtime Environment
> (CRE)** and its migration guide before building.
>
> Official migration notice:
> <https://docs.chain.link/cre/reference/cla-migration>

------------------------------------------------------------------------

## 1. What is Chainlink Automation?

Chainlink Automation is an off-chain monitoring and on-chain execution
service for smart contracts. It allows a smart contract function to be
called when a specified condition is met or when a configured schedule
is reached.

A smart contract cannot independently wake itself up or submit its own
transaction. It needs an externally initiated transaction. Automation
provides a decentralized network that monitors registered contracts and
submits transactions when the upkeep conditions are satisfied.

### Example use cases

-   Execute a DeFi position-management function when a condition is met.
-   Close an auction after its deadline.
-   Trigger a recurring maintenance function.
-   Distribute rewards when a defined condition is reached.
-   Execute a liquidation or safety action when a threshold is crossed.

### Important terminology

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  Upkeep                              A registered automation task.

  Upkeep contract                     The smart contract whose logic is
                                      checked and/or executed.

  `checkUpkeep()`                     Function simulated by the
                                      Automation network to determine
                                      whether work is needed.

  `performUpkeep()`                   Function called on-chain to execute
                                      the required work.

  `checkData`                         Data configured when registering an
                                      upkeep and supplied to
                                      `checkUpkeep`.

  `performData`                       Data returned by `checkUpkeep` and
                                      passed to `performUpkeep`.

  LINK                                Token historically used to fund
                                      Automation upkeeps.
  -----------------------------------------------------------------------


## 2. How Chainlink Automation works

The traditional custom-logic flow is:

1.  A developer deploys an Automation-compatible smart contract.
2.  The developer registers the contract as an upkeep and configures its
    parameters.
3.  Automation nodes periodically simulate `checkUpkeep(checkData)`.
4.  If `checkUpkeep` reports that work is required, the network obtains
    the returned `performData`.
5.  An Automation transaction calls `performUpkeep(performData)`.
6.  The contract validates the request and performs the required state
    change.

``` text
Developer
   |
   v
Deploy upkeep contract
   |
   v
Register upkeep
   |
   v
Automation network monitors contract
   |
   v
Simulate checkUpkeep(checkData)
   |
   +---- upkeepNeeded == false ----> Wait and check again
   |
   v
upkeepNeeded == true
   |
   v
Submit transaction
   |
   v
performUpkeep(performData)
   |
   v
Contract state updated
```

**Important:** `checkUpkeep` is a simulation/checking step. It does not
itself execute the state-changing action. The state change happens in
the on-chain `performUpkeep` transaction.


Create `src/CounterAutomation.sol`:

``` solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

import {
    AutomationCompatibleInterface
} from "@chainlink/contracts/src/v0.8/automation/AutomationCompatible.sol";

contract CounterAutomation is AutomationCompatibleInterface {
    uint256 public counter;
    uint256 public immutable interval;
    uint256 public lastTimeStamp;

    address public owner;

    error NotOwner();
    error UpkeepNotNeeded();

    event CounterIncremented(uint256 newCounter, uint256 timestamp);

    constructor(uint256 updateInterval) {
        require(updateInterval > 0, "Interval must be greater than zero");

        interval = updateInterval;
        lastTimeStamp = block.timestamp;
        owner = msg.sender;
    }

    modifier onlyOwner() {
        if (msg.sender != owner) revert NotOwner();
        _;
    }

    // Simulated by the Automation network.
    function checkUpkeep(
        bytes calldata
    )
        external
        view
        override
        returns (bool upkeepNeeded, bytes memory performData)
    {
        upkeepNeeded =
            (block.timestamp - lastTimeStamp) >= interval;

        performData = "";
    }

    // Called on-chain when an upkeep is performed.
    function performUpkeep(
        bytes calldata
    ) external override {
        bool upkeepNeeded =
            (block.timestamp - lastTimeStamp) >= interval;

        if (!upkeepNeeded) {
            revert UpkeepNotNeeded();
        }

        lastTimeStamp = block.timestamp;
        counter++;

        emit CounterIncremented(counter, block.timestamp);
    }

    // Optional manual configuration function.
    function setInterval(uint256 newInterval) external onlyOwner {
        require(newInterval > 0, "Invalid interval");
        // This example uses an immutable interval, so it cannot be changed.
        // Use a non-immutable state variable if runtime updates are required.
        newInterval;
        revert("Interval is immutable");
    }
}
```



### Understanding the contract

**State variables**

-   `counter`: Stores the number of successful upkeep executions.
-   `interval`: Minimum time between executions.
-   `lastTimeStamp`: Timestamp of the last successful execution.
-   `owner`: Address that deployed the contract.

**`checkUpkeep()`**

``` solidity
upkeepNeeded = (block.timestamp - lastTimeStamp) >= interval;
```

This checks whether the configured interval has elapsed.

It returns: - `upkeepNeeded`: Whether the contract requires an upkeep. -
`performData`: Additional data that should be passed to `performUpkeep`.
This simple example does not need extra data.

**`performUpkeep()`**

This function: 1. Rechecks the condition on-chain. 2. Reverts if the
upkeep is no longer needed. 3. Updates the last execution timestamp. 4.
Increments the counter. 5. Emits an event.

Always validate important conditions again inside `performUpkeep`. Do
not blindly trust data produced by an off-chain simulation.

> The optional `setInterval` function above is intentionally
> non-functional because `interval` is immutable. You can remove the
> function entirely, or change `interval` to a mutable state variable
> and implement an owner-only setter. The simplest version of this
> example does not require a setter.

## 6. A cleaner minimal contract

For a first Foundry project, this shorter version is sufficient. It
avoids the optional setter and is the recommended version to compile and
test.

``` solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

import {
    AutomationCompatibleInterface
} from "@chainlink/contracts/src/v0.8/automation/AutomationCompatible.sol";

contract CounterAutomation is AutomationCompatibleInterface {
    uint256 public counter;
    uint256 public immutable interval;
    uint256 public lastTimeStamp;

    error UpkeepNotNeeded();

    event CounterIncremented(uint256 counter, uint256 timestamp);

    constructor(uint256 updateInterval) {
        require(updateInterval > 0, "Invalid interval");
        interval = updateInterval;
        lastTimeStamp = block.timestamp;
    }

    function checkUpkeep(
        bytes calldata
    )
        external
        view
        override
        returns (bool upkeepNeeded, bytes memory performData)
    {
        upkeepNeeded = block.timestamp - lastTimeStamp >= interval;
        performData = "";
    }

    function performUpkeep(bytes calldata) external override {
        if (block.timestamp - lastTimeStamp < interval) {
            revert UpkeepNotNeeded();
        }

        lastTimeStamp = block.timestamp;
        counter++;

        emit CounterIncremented(counter, block.timestamp);
    }
}
```

Use this minimal contract for the tests and deployment sections below.

## 7. Write Foundry tests

Create `test/CounterAutomation.t.sol`:

``` solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

import {Test} from "forge-std/Test.sol";
import {CounterAutomation} from "../src/CounterAutomation.sol";

contract CounterAutomationTest is Test {
    CounterAutomation automation;

    uint256 constant INTERVAL = 60;

    function setUp() public {
        automation = new CounterAutomation(INTERVAL);
    }

    function testUpkeepNotNeededInitially() public view {
        (bool upkeepNeeded, ) = automation.checkUpkeep("");

        assertFalse(upkeepNeeded);
    }

    function testUpkeepNeededAfterInterval() public {
        vm.warp(block.timestamp + INTERVAL);

        (bool upkeepNeeded, ) = automation.checkUpkeep("");

        assertTrue(upkeepNeeded);
    }

    function testPerformUpkeepIncrementsCounter() public {
        vm.warp(block.timestamp + INTERVAL);

        automation.performUpkeep("");

        assertEq(automation.counter(), 1);
    }

    function testPerformUpkeepUpdatesTimestamp() public {
        uint256 expectedTimestamp = block.timestamp + INTERVAL;

        vm.warp(expectedTimestamp);
        automation.performUpkeep("");

        assertEq(automation.lastTimeStamp(), expectedTimestamp);
    }

    function testCannotPerformUpkeepTooEarly() public {
        vm.expectRevert(CounterAutomation.UpkeepNotNeeded.selector);

        automation.performUpkeep("");
    }

    function testCannotPerformUpkeepTwiceWithoutWaiting() public {
        vm.warp(block.timestamp + INTERVAL);

        automation.performUpkeep("");

        vm.expectRevert(CounterAutomation.UpkeepNotNeeded.selector);
        automation.performUpkeep("");
    }
}
```
### Run the tests

``` bash
forge build
forge test
```

Run with detailed traces:

``` bash
forge test -vvvv
```

Expected test coverage:

  Test                           Expected result
  ------------------------------ -----------------
  Upkeep not needed initially    Pass
  Upkeep needed after interval   Pass
  Counter increments             Pass
  Timestamp updates              Pass
  Early execution reverts        Pass
  Duplicate execution reverts    Pass

### Why use `vm.warp()`?

Foundry provides `vm.warp()` to change the block timestamp during tests.

For example:

``` solidity
vm.warp(block.timestamp + 60);
```

This simulates the passage of 60 seconds without waiting in real time.

It is useful for testing time-based contracts.

## 8. Deploy using a Foundry script

Create `script/DeployCounterAutomation.s.sol`:

``` solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

import {Script} from "forge-std/Script.sol";
import {CounterAutomation} from "../src/CounterAutomation.sol";

contract DeployCounterAutomation is Script {
    function run() external returns (CounterAutomation) {
        uint256 deployerPrivateKey = vm.envUint("PRIVATE_KEY");

        vm.startBroadcast(deployerPrivateKey);

        CounterAutomation automation =
            new CounterAutomation(60);

        vm.stopBroadcast();

        return automation;
    }
}
```

Create a `.env` file in the project root:

``` bash
SEPOLIA_RPC_URL=YOUR_SEPOLIA_RPC_URL
PRIVATE_KEY=YOUR_PRIVATE_KEY
ETHERSCAN_API_KEY=YOUR_ETHERSCAN_API_KEY
```

Add `.env` to `.gitignore`:

``` text
.env
```

Never commit private keys, seed phrases, or API secrets to GitHub.

Load environment variables:

``` bash
source .env
```

Deploy to Sepolia:

``` bash
forge script script/DeployCounterAutomation.s.sol:DeployCounterAutomation \
  --rpc-url $SEPOLIA_RPC_URL \
  --broadcast \
  -vvvv
```

Save the deployed contract address from the terminal output.

## 9. Registering an upkeep (legacy Automation workflow)

The traditional workflow required registering the deployed contract with
the Automation service.

Conceptually, registration includes:

1.  Open the relevant Automation interface, if the selected network and
    legacy service are still supported.
2.  Connect the wallet that will administer the upkeep.
3.  Select the target network.
4.  Register a custom-logic upkeep.
5.  Enter the deployed contract address.
6.  Configure the gas limit and check data as required.
7.  Set the upkeep administrator and fund the upkeep where required.
8.  Confirm the registration transactions.
9.  Monitor the upkeep status and execution history.

Legacy interface: <https://automation.chain.link/>

**Availability warning:** Because the legacy Automation versions have
been deprecated, do not assume that the registration interface,
registry, or testnet service is still available. Check the official
migration documentation and supported-network information before
attempting registration.

## 10. Interacting with the contract using Cast

Foundry's `cast` command can read contract state and submit
transactions.

Read the counter:

``` bash
cast call CONTRACT_ADDRESS \
  "counter()(uint256)" \
  --rpc-url $SEPOLIA_RPC_URL
```

Read the last execution timestamp:

``` bash
cast call CONTRACT_ADDRESS \
  "lastTimeStamp()(uint256)" \
  --rpc-url $SEPOLIA_RPC_URL
```

Read the interval:

``` bash
cast call CONTRACT_ADDRESS \
  "interval()(uint256)" \
  --rpc-url $SEPOLIA_RPC_URL
```

Call `checkUpkeep` locally through an RPC read:

``` bash
cast call CONTRACT_ADDRESS \
  "checkUpkeep(bytes)(bool,bytes)" 0x \
  --rpc-url $SEPOLIA_RPC_URL
```

For a manual test transaction, use a funded test wallet:

``` bash
cast send CONTRACT_ADDRESS \
  "performUpkeep(bytes)" 0x \
  --rpc-url $SEPOLIA_RPC_URL \
  --private-key $PRIVATE_KEY
```

A manual call is useful for testing the contract, but it is not proof
that the Automation network is operating.

## 11. Important security considerations

### Revalidate conditions on-chain

The result of `checkUpkeep` is not a guarantee that the condition will
still be true when the transaction executes. State can change between
simulation and execution.

### Protect state-changing functions

Do not assume that only Automation can call `performUpkeep`. If the
application requires restricted execution, use an appropriate
authorization design, such as a configured Automation Forwarder or a
carefully managed role.

Avoid hardcoding an unverified address.

### Prevent duplicate execution

Update state before making external calls where possible. Use
checks-effects-interactions and consider reentrancy protection when
external calls are involved.

### Keep gas usage predictable

Automation execution has gas constraints. Avoid unbounded loops and
operations whose gas requirements can grow without limit.

### Handle failure conditions

Consider what happens if: - The upkeep has insufficient funding. - The
target contract reverts. - The required condition changes before
execution. - An external dependency becomes unavailable. - The upkeep is
paused or cancelled.

### Test adversarial cases

Test repeated calls, boundary timestamps, invalid input, unauthorized
callers, and state changes between check and execution.

## 12. Troubleshooting

  -----------------------------------------------------------------------
  Problem                 Possible reason         What to check
  ----------------------- ----------------------- -----------------------
  Import not found        Incorrect remapping or  Check `lib/chainlink`
                          dependency path         and `foundry.toml`.

  Compiler version error  Dependency and compiler Check the imported
                          versions do not match   source pragma and
                                                  configured compiler.

  `forge build` fails     Invalid Solidity syntax Run
                          or dependency mismatch  `forge build -vvvv`.

  `checkUpkeep` returns   Time interval has not   Check `lastTimeStamp`
  false                   elapsed                 and `interval`.

  `performUpkeep` reverts Condition is not        Check the timestamp and
                          satisfied               contract state.

  Upkeep is not executed  Legacy service          Verify service status,
                          unavailable, upkeep     registration, and
                          inactive, or            funding.
                          underfunded             

  Deployment fails        Invalid RPC,            Check `.env` and wallet
                          insufficient gas funds, balance.
                          or invalid key          
  -----------------------------------------------------------------------

## 13. Chainlink Automation vs Chainlink CRE

Chainlink's migration documentation describes CRE as the successor
environment for workflows previously handled by Automation.

  Traditional Automation   Chainlink CRE
  ------------------------ ------------------------------------------------
  Upkeep registration      Workflow deployment
  `checkUpkeep()`          Off-chain workflow handler logic
  `performUpkeep()`        Signed report consumed by an on-chain receiver
  Time-based upkeep        Cron trigger
  Log-trigger upkeep       EVM Log trigger
  Automation registry      CRE workflow infrastructure

In CRE, a workflow can react to triggers, perform off-chain computation
and on-chain reads, and submit signed reports to a receiver contract.

Migration guide: <https://docs.chain.link/cre/reference/cla-migration>

CRE templates: <https://github.com/smartcontractkit/cre-templates>

## 14. Official references

1.  **Chainlink Automation migration guide**\
    <https://docs.chain.link/cre/reference/cla-migration>

2.  **Chainlink Automation documentation**\
    <https://docs.chain.link/chainlink-automation>

3.  **Chainlink Automation quickstart --- Circuit Breaker**\
    <https://docs.chain.link/quickstarts/circuit-breaker>

4.  **Foundry documentation**\
    <https://getfoundry.sh/>

5.  **Chainlink Solidity contracts**\
    <https://github.com/smartcontractkit/chainlink>

6.  **Chainlink CRE documentation**\
    <https://docs.chain.link/cre>

------------------------------------------------------------------------
## 15. Final checklist

-   [ ] Install Foundry.
-   [ ] Create the Foundry project.
-   [ ] Install Chainlink Solidity dependencies.
-   [ ] Configure remappings and Solidity compiler.
-   [ ] Implement the upkeep-compatible contract.
-   [ ] Write unit tests using `vm.warp()`.
-   [ ] Run `forge build` and `forge test`.
-   [ ] Configure RPC and private key securely.
-   [ ] Deploy to a test network only after checking current network
    support.
-   [ ] Verify contract behavior with `cast`.
-   [ ] For legacy Automation, verify that the service and registration
    flow remain available.
-   [ ] For new production projects, evaluate Chainlink CRE and its
    migration documentation.

**Learning outcome:** After completing this guide, you should understand
how the traditional Chainlink Automation interface works, how to
implement and test its upkeep functions with Foundry, and why new
projects should evaluate CRE rather than depending on deprecated
Automation versions.


# Advanced Foundry Testing 

# Advanced Foundry Testing --- Practical Documentation

> A practical reference for writing reliable, security-focused tests
> with Foundry.
>
> **Audience:** Solidity developers who already understand basic
> `forge test`, `setUp`, and assertions.\
> **Examples:** Solidity `^0.8.24` and `forge-std`. Adjust compiler
> versions and imports to match your project.

------------------------------------------------------------------------

## 1. What advanced testing should prove

A strong smart-contract test suite should check more than whether
functions return expected values. It should verify:

-   **Correct state transitions:** balances, ownership, permissions, and
    statuses change only as intended.
-   **Access control:** unauthorized callers cannot perform privileged
    actions.
-   **Failure behavior:** invalid inputs and invalid states revert with
    the expected error.
-   **Accounting:** funds entering and leaving the protocol are fully
    accounted for.
-   **Adversarial behavior:** unusual inputs, call sequences, and actors
    cannot break the protocol.
-   **Deployment correctness:** scripts deploy the expected contracts
    with the correct configuration.
-   **Regression resistance:** previously discovered bugs remain fixed.

Use several testing techniques together. Unit tests check individual
behavior; integration tests check interactions; fuzz tests explore input
ranges; invariant tests explore sequences of state changes; fork tests
check behavior against real deployed contracts.

## 2. Useful commands

``` bash
# Run the complete test suite
forge test

# Verbose output and traces
forge test -vvv

# Run one test contract or file
forge test --match-path test/Vault.t.sol

# Run tests whose names match a pattern
forge test --match-test testFuzz

# Run a single test
forge test --match-test test_RevertWhen_NotOwner

# Show gas usage
forge test --gas-report

# Generate coverage
forge coverage

# Generate an LCOV coverage report
forge coverage --report lcov

# Run tests against a fork (requires an RPC URL)
forge test --fork-url $SEPOLIA_RPC_URL

# Debug a test
forge test --debug testWithdraw

# Inspect available options for your installed version
forge test --help
```

Use `-vvvv` when you need detailed call traces. Exact CLI options can
vary by Foundry version; `forge test --help` is the local source of
truth.

## 3. Recommended project layout

``` text
my-project/
├── src/
│   ├── Vault.sol
│   └── interfaces/
├── script/
│   ├── DeployVault.s.sol
│   └── HelperConfig.s.sol
├── test/
│   ├── unit/
│   │   └── Vault.t.sol
│   ├── integration/
│   │   └── VaultIntegration.t.sol
│   ├── fuzz/
│   │   └── VaultFuzz.t.sol
│   ├── invariant/
│   │   ├── VaultHandler.sol
│   │   └── VaultInvariant.t.sol
│   ├── fork/
│   │   └── VaultFork.t.sol
│   └── script/
│       └── DeployVaultTest.t.sol
├── lib/
└── foundry.toml
```

Keep tests grouped by purpose as the project grows. Small projects can
use fewer files.
