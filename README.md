# Cross-chain Rebase Token
This project is a cross-chain rebase token where users can depost ETH in exchange for rebase tokens which accrue rewards over time.

1. A protocol that allows users to deposit into a vault and in return receive rebase token that represent their underlying balance.
2. Rebase token -> balanceOf function is dynamic to show the changing
  - Balance increases linearly with time
  - mint token to users every time they perform an ctionn(mint, tranferring, or... briding).
3. Interest rate
   - Individually set an interest rate of each user based on some global interest rate at the protocol at the time of the user deposits into the vault.
   - This global interest rate can only decrease to incentivise/reward early adaptor.
   - Increase token adaption!# foundry-cross-chain-rebase-token
