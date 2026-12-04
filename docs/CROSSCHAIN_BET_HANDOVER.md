# Polyquest betting: flow, program and embedded wallets (handover for "cross-chain & bet")

This is what the ops bot (`predictboi/pq-bot`) knows about how betting works on **polyquest.xyz**. It is written for a
session that will design a **cross-chain "bridge & bet"** flow: an EVM user deposits from Base/Arbitrum, and the bet lands
in their Solana embedded wallet.

Sources:
- the bot's client code: `src/client/polyquest.js`, `src/chain/read.js`, `src/lslmsr.js`, `src/claims.js`,
  `bin/onchain-close.js`;
- live calls against polyquest.xyz;
- on-chain transactions decoded on 2026-12-04.

Labels: ✅ verified live, 📖 read from code or docs, ❓ not verified.

No secrets in here. Brand name: **Polyquest**.

---

## 1. Platform basics

| Item | Value |
|---|---|
| Site / API | `https://polyquest.xyz` (Render; fresh DB since 2026-11-14, quest ids start at 1) ✅ |
| API style | tRPC + superjson at `/api/trpc/<procedure>`. Queries: `GET ?input={"json":…}`. Mutations: `POST {"json":…}` (dates need `"meta":{"values":{"endDate":["Date"]}}`). Mutation payloads are wrapped in `{data}` ✅ |
| Auth | NextAuth session cookie (`next-auth.session-token`, valid 7 days) ✅ |
| Rate limit | `/api/auth/*` returns **429** on bursts. Throttle logins (the bot uses one at a time, 2s gap, retry 429 with 5/10/20/40s backoff) ✅ |
| Network | Solana mainnet |
| LS-LMSR program | `4tjbrvyzZ4PVuCnLKhrbbpcKd4ghnT6xxWPLQ2Mav68z` (Pinocchio, **no IDL**) ✅ |
| USDP mint (collateral) | `9JFBge8qUEmnZ3XBhsvMNyfDJeNDojWL7s31oNFnGewN`, 6 decimals, "pegged" collateral ($1) ✅ |
| `token.listAll` ids | 1 USDP · 2 USDC · 3 USDT · 4 SOL · 5 BONK · 6 ETH · 7 WBTC ✅ (do not hardcode; resolve by mint) |
| `category.listAll` | 1 Politics · 2 Sports · 3 Crypto · 4 Economics · 5 Culture · 6 Science · 7 Social · 8 Other ✅ |
| Roles | `USER · VIP · ADMIN · CREATOR`. Admin promotes with `user.batchUpdate({ids, data:{role}})` and finds users with `user.adminListing({page,pageSize,walletAddress})` ✅ |

## 2. Login (wallet signature) ✅
1. `GET /api/auth/csrf` → `{csrfToken}`. Keep the cookies.
2. `POST /api/auth/nonce` `{walletAddress, chainType:"SOLANA"}` → `{nonce, message}`. This step is rate-limited, so retry on an empty body or 429.
3. Sign `message` (utf-8) with ed25519 and encode it as **base58**.
4. `POST /api/auth/callback/credentials` (JSON) with
   `{chainType:"SOLANA", walletName, walletAddress, nonce, signature, csrfToken, json:"true"}`.
   The response sets the `next-auth.session-token` cookie.
5. `GET /api/auth/session` → `user {id, role, walletAddress, walletName, privyUserId, privySolanaWalletAddress, privyEvmWalletAddress, …}`.

Notes:
- `chainType` suggests other chains exist ❓. Only SOLANA has been used.
- Telegram login goes through Privy: the `/telegram` page and `/api/telegram/{token,exchange,logout}`. The user row then has `walletName:"Privy"`. See §6.

## 3. Bet flow (BUY and SELL), exactly what the web app and bot do ✅

```
betting.draftLslmsr(input)  →  { data: { encodedTx (base64), betting: { id } } }
user signs encodedTx (Versioned or legacy tx; the trader is the only signer and the fee payer)
betting.confirm      { bettingId, signedTx }   ← BUY   (the backend broadcasts)
betting.confirmSell  { bettingId, signedTx }   ← SELL
```

`betting.draftLslmsr` input:
```json
{
  "questId": 220, "answerId": 512, "kind": "BUY" | "SELL",
  "spent": 100,                       // BUY: collateral in USDP; SELL: shares to sell
  "solAmount": null,
  "inputTokenAddr": "9JFBge8q…",      // the pay token (the USDP mint)
  "source": "APP",
  "slippageBps": 200,
  "approvedQuote": {                  // the client's own quote; the backend checks it
    "kind": "BUY", "shareUnits": "…", "grossUnits": "…"      // BUY (6-dec units)
    // SELL: { "kind":"SELL", "shareUnits":"…", "netUnits":"…" }
  }
}
```

- Quote math (`buildQuote`, §5):
  - BUY: `shares = sharesForAmount(i, spent/(1+fee)) × 0.995`, and `grossUnits = spent`.
  - SELL: `net = quoteSell(i, shares) × (1−fee) × 0.995`.
  - `fee = (platformFeeBps + creatorFeeBps)/10000`, which is 20 bps today.
- **`confirm` often returns 500 even though the bet landed.** Verify with `betting.listByWallet({walletAddress,page,pageSize})`:
  - The bet landed if the row has `bettingTxn` and `isValid !== false`.
  - Indexer race: the backend may void the draft row and record the fill as a "twin" row (id+1..+5, same quest, answer, kind and spent).
- ❓ **Other pay tokens:** `inputTokenAddr` and `solAmount`, plus USDC and SOL in `token.listAll`, suggest the backend can take
  USDC or SOL and swap them. This is **not verified**. Test `inputTokenAddr = USDC mint` before designing around it.
  Otherwise the user must hold USDP (or the backend must convert USDC → USDP).

Other bet-related procedures:
- Reads:
  - `quest.detail(id)`
  - `quest.lslmsrState(id)` → `marketState {outcomeSharesWad[], alphaWad, wadPerUnit, platformFeeBps, creatorFeeBps}`
  - `quest.lslmsrStates({questIds})`
  - `quest.lslmsrPriceHistory({questId, interval})`
  - `quest.listAll({page,pageSize,order,categoryId})`
  - `betting.listByQuest({questId,page,pageSize})` (rows: `walletAddress, kind, spent, shareAmountUnits, collateralAmountUnits, bettingTxn, isValid, isClaimed, claimTxn`)
  - `betting.listLslmsrPositionsByWallet({walletAddress})`
- Claim after resolution: `betting.listClaimableByWallet` → `betting.createClaim {questId, answerId}` → `{transaction}` → sign →
  `betting.confirmClaim {bettingId, signedTx}`.
- Creator fee: `quest.createClaimFee {questId}` → sign → `quest.confirmClaimFee {questId, signedTx}`.
- Market creation (CREATOR role): `quest.draft {type:"LSLMSR", title, …, tokenId, categoryId, answers, seed, alpha, openingRatios}` → sign →
  `quest.confirmDraftLslmsr {questId, signedTx}`. This costs about 0.0056 SOL rent plus the seed in USDP.
- Resolution: `quest.updateStatus {id, data:{status:"SUCCESS", finalAnswerId} | {status:"REVOKE"}}`, called by the creator or an admin.
  The backend resolves on-chain.
- Close (admin): `quest.closeLslmsrMarket(id)`. The backend closes every position, paying winnings and rent to the holder.
  It also claims the platform fee, sweeps the vault and closes the market, returning that rent to the seeder.

## 4. On-chain program (decoded from live txs) ✅

**PDAs**
- market: `["market", questId as u64 LE padded to 32 bytes]`
- vault: `["vault", market]`
- position: `["position", market, trader]`
- registry: `["registry"]`

**Account discriminators** (first 8 bytes)
- market `dbbed53700e3c69a` (473 bytes)
- position `aabc8fe47a40f7d0`
- registry `2fae6ef6b8b6fcda`
- collateral `07acee403d1a7601`

Market layout (after the discriminator), see `src/chain/read.js decodeAccount`:
```
admin(32) resolver(32) hasResolver(1) seeder(32) collateral_mint(32) collateral_decimals(1) wad_per_unit(u128)
vault(32) question_id(32) outcome_count(1) alpha_wad(u128) outcome_shares_wad[8](u128) initial_outcome_shares_units[8](u64)
seed_collateral_units(u64) max_seed_loss_units(u64) is_paused(1) is_resolved(1) is_void(1) winning_outcome(1) bump(1) vault_bump(1)
platform_fee_bps(u16) creator_fee_bps(u16) accrued_platform_fee_units(u64) accrued_creator_fee_units(u64) open_positions(u32)
```

**Trade instructions** (built by the backend in `draftLslmsr`; listed here so a client can verify them):

| Ix | Discriminator | Data after discriminator | Accounts (in order) |
|---|---|---|---|
| BUY | `28ef8a9a08256a6c` | `outcome u8, shares u64, max_collateral u64` | 0 trader (w, s, **payer**) · 1 market (w) · 2 vault (w) · 3 trader USDP ATA (w) · 4 USDP mint · 5 position PDA (w) · 6 token program · 7 system program |
| SELL | `b8a4a910e79ec7c4` | `outcome u8, shares u64, min_collateral_out u64` | same 8 accounts |

Example BUY data: `01 | af45ed2f00000000 | 70ce302700000000` = outcome 1, 804,079,023 share units, max cost 657.58 USDP
(the 647.70 spend plus about 1.5% slippage).

The tx also contains `ComputeBudget(limit, price)` and `ATA CreateIdempotent` (the trader's USDP ATA). The trader is the **only
signer and the fee payer**. A first buy creates the position PDA via a System Program CPI, and **the trader pays its rent**.

Admin and close instructions (used by `bin/onchain-close.js`):
- resolve `[246,150,236,206,108,63,58,10]`
- closePosition `[123,134,81,0,49,68,98,98]`: any caller; pays the winner; rent goes to the holder
- claimFee `[169,32,79,137,136,232,70,137]`
- sweepResidual `[230,118,35,155,165,110,141,19]`: the destination must be the seeder's ATA
- closeMarket `[88,154,248,186,48,14,123,244]`: rent goes to the seeder

Errors: 10 MathUnderflow · 25 AccountMismatch · 43 VaultNotEmpty · 48 UnclaimedFees.

**Rent and costs (measured)**

| Item | Cost |
|---|---|
| Position account | ≈ 0.00102 SOL, paid by the trader, refunded to the **holder** (not the payer) when closed |
| USDP ATA | ≈ 0.00204 SOL, one time per wallet, never auto-closed |
| Market + vault | ≈ 0.0056 SOL, paid by the creator, refunded to the seeder |
| Tx fee | ≈ 5,600–6,400 lamports per bet (priority fee included) |

## 5. LS-LMSR math (`src/lslmsr.js`) 📖✅
- `b(q) = α·Σq`, `C(q) = b·ln Σ exp(q_j/b)` (Othman et al. 2010). α = 0.05 on our markets.
- Buy k shares of i costs `C(q+k·e_i) − C(q)`. A sell refunds `C(q) − C(q−k·e_i)`. The winning share pays 1 USDP.
- The raw prices `p_i` sum to more than 1 (the LS-LMSR spread). **The site displays normalized prices** `p_i/Σp`.
- On-chain `q` is `outcome_shares_wad / 1e18`. `quest.lslmsrState` returns the same values as strings.
- Opening odds come from `openingRatios` at creation (e.g. `["66","34"]`). For 2-outcome markets index 0 = Yes and 1 = No.

## 6. Embedded wallets on Polyquest today
- **Telegram users** log in through **Privy**. They get a Privy **embedded Solana wallet**, which becomes `walletAddress`
  (`walletName:"Privy"`) ✅.
  The user row also stores:
  - `privyUserId`
  - `privySolanaWalletAddress`
  - `privyEvmWalletAddress`: a Privy embedded EVM wallet created during Polymarket onboarding ✅. Example user: `privyEvmWalletAddress 0x0a6c…f76c`.
- Polymarket onboarding uses Privy **signers** (`polymarketWallet.getSignerConfig` → Privy `addSigners({address, signers:[{signerId, policyIds}]})` →
  `polymarketWallet.markSignerReady`). The backend then signs Polymarket actions server-side. For embedded wallets this step was
  silent (no popup) in the 11/05 test ✅.
  So **the codebase already integrates Privy session signers**, and the same pattern can sign Solana bets server-side.
- External Solana wallets (Phantom etc.) log in with the signature flow in §2 and sign `encodedTx` in the wallet.

## 7. What we learned for cross-chain "bridge & bet" (research, 2026-11-23)

**Relay** (docs.relay.link):
- ✅ EVM → Solana to a **different recipient**. Solana chainId `792703809`; USDC `EPjFWdd5…Dt1v`.
  Use `POST /quote/v2` (requires an `x-api-key`) with `user`(EVM), `recipient`(Solana), `originChainId`, `destinationChainId:792703809`,
  `originCurrency`, `destinationCurrency`, `amount`, `tradeType:"EXACT_INPUT"`.
  - Doc example: 10 USDC Base → Solana, relayer fee about $0.26, fill time about 1–few s.
- ✅ `usePermit:true` (EIP-3009) gives a single signature with no approve tx and no origin gas.
- Status: `GET /intents/status/v3?requestId=` (or webhooks). Settled = `success` plus a destination tx hash.
- `appFees:[{recipient:<EVM addr>, fee:"<bps>"}]` adds revenue.
- ❌ No destination **calls** on Solana (the `txs` field is EVM-only), so the bet cannot be atomic with the bridge.
- ❌ No **gas top-up** on Solana.
- ❓ Deposit addresses for EVM → Solana are not documented.

**Privy** (docs.privy.io):
- ✅ Auto-create a Solana embedded wallet for EVM-wallet logins: `embeddedWallets.solana.createOnLogin:'all-users'`.
  This works for **modal login only**. Headless SIWE flows must create the wallet manually.
- ✅ Silent signing: `useSignAndSendTransaction` with `options.uiOptions.showWalletUIs:false`.
- ✅ Solana **fee sponsorship** (`sponsor:true`) covers **tx fees only**. It does not cover rent created by the program, because the trader account pays it (§4).
- ✅ Server-side signing via session signers: `useSigners().addSigners`, a key quorum and a policy.
  - Policy: `chain_type:'solana'`, `method:'signAndSendTransaction'`, allowlist `programId in [LS-LMSR, ComputeBudget, ATA, Token]`.
  - REST: `POST https://api.privy.io/v1/wallets/<id>/rpc` with `method:"signAndSendTransaction"`, `caip2:"solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp"`.
  - Gotcha: policies cannot resolve ALT addresses.

**Recommended flow (one user signature):**
1. Login with an EVM wallet (Privy modal). A Solana embedded wallet is auto-created. One-time `addSigners` with a policy restricted to the LS-LMSR program.
2. The user picks a market, outcome and amount, and pays in **USDC on Base or Arbitrum**.
3. The server gets a Relay quote (`recipient` = embedded Solana wallet, `usePermit:true`). The user signs **once** in their EVM wallet.
4. The server stores `{requestId, questId, answerId, amount}` and waits for the Relay webhook (`success` plus a destination hash).
5. The server runs `betting.draftLslmsr`, signs with the Privy session signer (`sponsor:true`), then `betting.confirm` and verifies (§3).
   - If the bet fails (price moved or slippage), the USDC stays in the embedded wallet. Offer "bet with balance" or retry.

**Open items to settle first:**
- **Rent:** a new position needs about 0.001 SOL and a first USDP ATA about 0.002 SOL, both paid by the trader (§4).
  Relay can't deliver SOL with USDC, and Privy sponsorship doesn't cover rent. Options:
  - just-in-time SOL top-up from the server (only after a first successful deposit; refunded rent recycles inside the user's wallet when markets close);
  - charge a small USDC fee for it;
  - a program change to record and refund the rent payer.
- **Collateral:** markets are USDP-collateralized. Confirm whether `draftLslmsr` accepts `inputTokenAddr = USDC` (swap).
  If it doesn't, convert USDC → USDP on arrival. Note that USDP is a pegged token we mint.
- **Login mapping:** an EVM-login user must map to their Solana embedded address as `walletAddress`, because bets, positions and claims are keyed by it.
- **Login 429:** don't log in per request. Keep sessions (7-day cookie).

## 8. Useful bot code to copy
- `src/client/polyquest.js`:
  - `login`
  - `trpc` / `trpcQuery`
  - `signEncodedTx`
  - `buildQuote` / `trade`
  - `verifyBetLanded`
  - `createLoginThrottle`
  - `platformIds` (token and category resolution)
- `src/chain/read.js`: market PDA and decoder, `readMarket`, balances.
- `src/lslmsr.js`: pricing and quoting.
- `src/claims.js`: claim flows.
- `bin/close-markets.js`: admin close via `quest.closeLslmsrMarket`.
