# Anchor Vault Program

A Solana Vault program built with the Anchor framework.

## Instructions

- **Initialize** — Creates a vault and vault state PDA, funds vault with rent-exempt SOL
- **Deposit** — Transfers SOL from user into the vault
- **Withdraw** — Transfers SOL from the vault back to the user (PDA signer)
- **Close** — Drains all SOL from vault and closes the vault state account

## Tests

All 4 instructions tested and passing on localnet.

![Tests passing](Screenshot%202026-02-07%20223808.png)
