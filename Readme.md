# Wallet Service
Build a wallet service for a high-traffic application like a gaming platform or a loyalty rewards 
system. This service keeps track of each user’s balance of application-specific credits or 
points (for example, “Gold Coins” or “Reward Points”). It is a closed-loop system, meaning 
these credits only exist and can only be used inside our application—they are not real money, 
not crypto, and cannot be transferred between users like in a payment app. Even though the 
currency is virtual, data integrity is extremely important: every credit added or spent must be 
recorded correctly, balances must never go negative or out of sync, and no transactions can 
be lost. For example, if a user earns 100 reward points for completing a game level and later 
spends 30 points to buy an in-game item, the ledger must reliably record both actions and 
always show the correct remaining balance of 70 points, even under heavy traffic or system 
failures.





## Functional requirements

- Maintain user wallet balance
- Credit / Debit points
- Query balance
- Transaction history
- Idempotent operations
- Prevent negative balances

## Non-functional requirements

- Strong consistency for balance updates
- No lost transactions
- High throughput
