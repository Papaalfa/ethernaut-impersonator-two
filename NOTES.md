# Impersonator Two — Recon Notes

## 1. Win condition

> What exactly must be true when I submit the instance?

- The level **instance's own ETH balance must be 0** (`validateInstance` returns `_instance.balance == 0`). The funds only need to *leave* the contract — they don't need to land anywhere specific.

## 2. Authorization model

> Who can do what? For each state-changing function: who may call it, every gate/condition that must hold, and how each is enforced.

| Function     | Who can call it | Gates / conditions that must hold | How each is enforced |
| ------------ | --------------- | --------------------------------- | -------------------- |
| setAdmin     | anyone, *if* they can present a signature that recovers to `owner()` | signature over `"admin" + nonce + newAdmin` recovers to current `owner()`; uses current `nonce` | `_verify` → `ECDSA.recover(hash, sig) == owner()`; then `nonce++`, `admin = newAdmin` |
| switchLock   | anyone, *if* they can present a signature that recovers to `owner()` | signature over `"lock" + nonce` recovers to current `owner()`; uses current `nonce` | `_verify` → `ECDSA.recover(hash, sig) == owner()`; then `nonce++`, `locked = !locked` |
| withdraw     | `admin` only    | (1) `msg.sender == admin`  **and**  (2) `!locked`; funds are sent to `admin`, not `msg.sender` | (1) `onlyAdmin` modifier; (2) `require(!locked)` in the body |
| hash_message | everyone (`public pure`) | — none (pure helper) | — |
| _verify      | internal only (contract-internal) | — | — |

## 3. Trusted inputs

> Every input the contract accepts as proof of authority. For each: where does it come from, who produced it, what is it bound to?

| Input | Produced by | Bound to | Could it be reused / forged? |
| ----- | ----------- | -------- | ---------------------------- |
|       |             |          |                              |

## 4. Public information

> Everything already visible on-chain or in the level setup — deployment, constructor, initial calls, and any artifacts left behind by the deployer.

-

## 5. Library assumptions

> What do the OZ functions used here actually check? What do they *not* check? What must be true about their inputs for the result to mean anything?

-

## 6. Observations & oddities

> Anything that looks unusual, redundant, or "too convenient".

-

## 7. Hypotheses

> Possible attack paths, and what I'd need to confirm or rule out each one.

-

## 8. Plan

> Ordered steps from the current state to the win condition.

1.
