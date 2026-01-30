# PROJECT-ONE

## Blockchain Smart Contract

A complete ERC20-like token smart contract implementation using Solidity.

### Features
- **Token Transfer**: Transfer tokens between accounts
- **Approval Mechanism**: Approve spending on behalf of another address
- **Burn Function**: Destroy tokens to reduce total supply
- **Event Logging**: Track all transactions with events

### Smart Contract Functions

#### Core Functions
- `transfer()`: Transfer tokens to another address
- `approve()`: Approve an address to spend tokens
- `transferFrom()`: Transfer tokens from an approved account
- `burn()`: Burn tokens to reduce supply

### Token Details
- **Name**: MyToken
- **Symbol**: MTK
- **Decimals**: 18

### Deployment

```solidity
// Deploy with initial supply (e.g., 1,000,000 tokens)
Token token = new Token(1000000);
```

### Testing

```bash
# Using Hardhat
npx hardhat compile
npx hardhat test
npx hardhat run scripts/deploy.js --network <network-name>
```

### Usage Example

```javascript
// Transfer tokens
await token.transfer(receiverAddress, amount);

// Approve spending
await token.approve(spenderAddress, amount);

// Transfer from approved account
await token.transferFrom(fromAddress, toAddress, amount);

// Burn tokens
await token.burn(amount);
```

### Security Considerations
- Uses safe arithmetic operations
- Validates addresses before transfers
- Implements proper event logging
- Follows OpenZeppelin standards

### Author
Sanjay K

### License
MIT
