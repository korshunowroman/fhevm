# SDK Quick-start (local devnet)

## Prerequisites

- Docker and Docker Compose
- Node.js >= 18
- npm >= 9

## Steps

```bash
# 1. Start a local fhevm node
docker compose -f docker/docker-compose.devnet.yml up -d

# 2. Install dependencies
npm install

# 3. Deploy the example EncryptedERC20
npx hardhat run scripts/deploy-erc20.ts --network localfhevm

# 4. Interact via fhevmjs SDK
import { createInstance } from 'fhevmjs';
const instance = await createInstance({ network: window.ethereum });
const ciphertext = await instance.encrypt32(42);
// pass ciphertext to any Solidity function expecting `einput`
```

> **Tip:** Use `TFHE.isInitialized(handle)` in Solidity before performing
> arithmetic on a freshly received ciphertext to guard against zero handles.
## Troubleshooting

| Error | Likely cause | Fix |
|-------|-------------|-----|
| `handle not allowed` | `TFHE.allow()` missing | Call `TFHE.allow(handle, recipient)` before passing ciphertext |
| `decrypt returns 0` | Uninitialized handle | Guard with `TFHE.isInitialized(handle)` |
| `gas estimation failed` | FHE op in view function | Move FHE logic to state-mutating function |
