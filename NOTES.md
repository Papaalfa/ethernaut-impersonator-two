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
| `signature` in `setAdmin` | legitimately: the owner. In practice: me, with the recovered key `d` | the full message `"admin" + nonce + newAdmin`, using the **current** nonce at call time (shared counter, so nonce 2 for my 1st action or 3 for my 2nd, depending on order) | **Reused:** no — old sigs are bound to spent nonces (0,1). **Forged:** yes — with `d` I sign a fresh message for the current nonce |
| `signature` in `switchLock` | legitimately: the owner. In practice: me, with `d` | the full message `"lock" + nonce`, using the **current** nonce at call time (same shared counter as above) | **Reused:** no (same reason). **Forged:** yes — same logic as the `setAdmin` sig |
| `newAdmin` in `setAdmin` | the caller (me) | **bound into the signed message** — a given signature only verifies for the exact `newAdmin` it was signed over; must match at call time | **Reused:** only trivially (same address). **Forged:** N/A on its own, but since I forge the signature I choose it — I'll embed **my** address so `withdraw` pays me |

## 4. Public information

> Everything already visible on-chain or in the level setup — deployment, constructor, initial calls, and any artifacts left behind by the deployer.

From `ImpersonatorTwoFactory`:

- **Owner** = `0x03E2cf81BBE61D1fD1421aFF98e8605a5A9e953a` (set via `transferOwnership`).
- **Admin** (set at deploy) = `0xADa4aFfe581d1A31d7F75E1c5a3A98b2D4C40f68`.
- **Two signatures**, both from the owner:
  - `SWITCH_LOCK_SIG` = r `e564…23c40`, s `70026fc3…8537e3`, v 27
  - `SET_ADMIN_SIG`   = r `e564…23c40`, s `4c3ac03b…b68a79`, v 27
  - **Same `r`** in both → the owner reused the ECDSA nonce `k`.
- **Setup call order:** `switchLock` (nonce 0, locks funds) → `setAdmin` (nonce 1, sets Alice admin). So on arrival: `nonce = 2`, `admin = Alice`, `locked = true`.
- Instance funded with `0.001 ETH` at creation.

Everything above is on-chain / in public source — nothing secret was needed to start.

## 5. Library assumptions

> What do the OZ functions used here actually check? What do they *not* check? What must be true about their inputs for the result to mean anything?

- `ECDSA.recover(hash, sig)` returns **whatever address signed `hash`** (or reverts on a malformed sig). It does **not** know *who* the legitimate signer is — the contract alone decides that by comparing to `owner()`. So the security rests entirely on the signer's private key staying secret.
- `ECDSA.toEthSignedMessageHash` prepends `"\x19Ethereum Signed Message:\n" + len` before hashing. My forged messages must use the *same* prefixing (I reuse the contract's `hash_message` to be safe).
- ECDSA security assumes a **unique random nonce `k` per signature**. That assumption is broken here (shared `r`), which is the entire vulnerability — two sigs with one `k` leak the private key.
- `Strings.toString(nonce)` encodes the nonce as **decimal ASCII text**, not raw bytes. `abi.encodePacked` then concatenates with no length separators.

## 6. Observations & oddities

> Anything that looks unusual, redundant, or "too convenient".

- **Two owner signatures with identical `r`** — the giant red flag. Reused nonce → recoverable private key.
- `nonce` is a **single shared counter** across `setAdmin` and `switchLock`; each call increments it. Gives replay protection but ties each signature to one specific nonce.
- `withdraw` pays `admin` (hardcoded), not `msg.sender`, and has **two** gates (`onlyAdmin` + `!locked`).
- `abi.encodePacked` mixes a variable-length decimal string (nonce) with fixed-width raw bytes (address) — generally a collision smell, not exploited here.
- `.transfer` with its 2300-gas stipend → chosen `admin` must be able to receive ETH (an EOA is safe).

## 7. Hypotheses

> Possible attack paths, and what I'd need to confirm or rule out each one.

- **Replay the original two signatures.** ❌ Ruled out — they're bound to spent nonces (0, 1); current nonce is 2.
- **Recover the owner's private key from the reused nonce, then forge fresh signatures.** ✅ Confirmed — solved the 2-equation system, `vm.addr(d) == owner`. This is the path.

## 8. Plan

> Ordered steps from the current state to the win condition.

Starting state: `nonce = 2`, `admin = Alice`, `locked = true`, balance = 0.001 ETH.

1. Recover owner private key `d` from the two reused-nonce signatures (done in `RecoverKey.t.sol`).
2. Forge **sig1** = owner-signature over `"admin" + "2" + myEOA` (nonce 2, embeds my address).
3. Forge **sig2** = owner-signature over `"lock" + "3"` (nonce 3).
4. Call `setAdmin(sig1, myEOA)` → `admin = myEOA`, `nonce → 3`.
5. Call `switchLock(sig2)` → `locked = false`, `nonce → 4`.
6. Call `withdraw()` **from `myEOA`** → sends full balance to `admin` (= myEOA). Instance balance → 0. ✅

Key gotchas: `withdraw` checks `msg.sender == admin` (must call from my EOA); each forged signature is married to the nonce live at its call; rebuild message bytes via the contract's own `hash_message`.
