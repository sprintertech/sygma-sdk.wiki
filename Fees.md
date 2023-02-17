Before submitting a deposit transaction, fee information must be obtained and then passed as an argument when calling the `sygma.deposit()` function.

Each resource may have a different fee strategy. Currently, Sygma supports two strategies: Basic and FeeOracle. The SDK provides the `fetchFeeData()` method which determines the fee strategy for a specific resource based on configuration and fetches it accordingly. Additionally, it exposes methods for fetching fee information for a specific strategy: `fetchBasicFeeData()` and `fetchFeeOracleData()`.

> Basic fee strategy - The fee is a static value configured on the smart contract. For more information, please refer to the Fees section inside the Solidity repository.

> Fee Oracle strategy - The fee is determined by fetching a fee quote from Sygma's fee oracle service, which calculates the execution cost on the destination chain. For more information, please refer to the Fees selection inside the Solidity repository, or consult the fee oracle's wiki page.

