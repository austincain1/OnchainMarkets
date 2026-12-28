# 2026-12-28

## Market list changes
```
2026-12-27.json -> 2026-12-28.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: 37 -> 38
  NEW     (1): io:UVXY

hl:km: no change (23 markets)
hl:mkts: no change (24 markets)
hl:para: no change (41 markets)
hl:vntl: no change (15 markets)
hl:xyz: 165 -> 171
  NEW     (6): xyz:COGNITION, xyz:CRUSOE, xyz:PERP, xyz:REVOLUT, xyz:SSI, xyz:THINK

hyperliquid: no change (235 markets)
lighter: no change (235 markets)
variational: no change (600 markets)
```

## Funding dispersion
```
208 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
KORU           -1.8872%          -   -3.1207%   -2.4251%    1.2335%     1351%/yr
SOXS           -0.3776%          -   -0.6488%   -0.5187%    0.2712%      297%/yr
BOT             0.2024%          -    0.0000%    0.0000%    0.2024%      222%/yr
SOXL           -0.0808%          -   -0.2446%   -0.1299%    0.1638%      179%/yr
XPD             0.0472%    0.0566%    0.1381%    0.0000%    0.1381%      151%/yr
SKHYNIX               -    0.1116%    0.0037%    0.1045%    0.1079%      118%/yr
PRL             0.1152%          -    0.0100%    0.0100%    0.1052%      115%/yr
MINIMAX         0.0984%          -    0.0000%    0.0221%    0.0984%      108%/yr
SAMSUNG               -    0.0798%    0.0000%    0.0583%    0.0798%       87%/yr
USDJPY         -0.0168%   -0.0036%   -0.0827%   -0.0770%    0.0791%       87%/yr
MNT             0.0096%   -0.0680%          -    0.0100%    0.0780%       85%/yr  SIGN SPLIT
DIA                   -          -   -0.2016%   -0.2790%    0.0775%       85%/yr
WLFI            0.0096%   -0.0101%   -0.0658%   -0.0398%    0.0754%       83%/yr  SIGN SPLIT
HYUNDAI               -    0.0692%    0.0000%    0.0056%    0.0692%       76%/yr
ZORA           -0.0192%   -0.0590%    0.0031%    0.0100%    0.0690%       76%/yr  SIGN SPLIT
CXMT            0.0680%          -    0.0000%    0.0519%    0.0680%       74%/yr
STABLE         -0.0576%    0.0100%    0.0100%    0.0100%    0.0676%       74%/yr  SIGN SPLIT
STRC           -0.1000%          -   -0.0334%   -0.0873%    0.0666%       73%/yr
STONK           0.0736%          -          -    0.0100%    0.0636%       70%/yr
NOW             0.0032%          -    0.0560%    0.0000%    0.0560%       61%/yr
ALGO           -0.0496%   -0.0016%    0.0017%    0.0060%    0.0556%       61%/yr  SIGN SPLIT
CC             -0.0344%   -0.0278%   -0.0471%    0.0081%    0.0552%       60%/yr  SIGN SPLIT
BMNR            0.0032%          -    0.0370%    0.0496%    0.0464%       51%/yr
1000PEPE       -0.0328%   -0.0626%   -0.0348%   -0.0199%    0.0427%       47%/yr
TAO             0.0096%    0.0100%   -0.0005%   -0.0298%    0.0398%       44%/yr  SIGN SPLIT

46 symbols where one venue pays longs while another pays shorts:
  MNT, WLFI, ZORA, STABLE, ALGO, CC, TAO, SEI, AERO, LTC, TRX, ICP, PONS, ZK, MORPHO, OP, S, SUI, FIL, GRAM, MON, AAPL, PUMP, APT, MSTR, CRO, JTO, AAVE, ONDO, HBAR, STRK, DYDX, TRUMP, BCH, POL, 2Z, LINK, 1000SHIB, INJ, ADA
```

## Builder-deployed markets
```
hl:xyz        171 mkts  OI $ 4,571,548,360  24h $ 2,411,706,109
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          38 mkts  OI $    77,991,473  24h $    59,948,723
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $    10,558,520  24h $     4,879,663
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:flx         16 mkts  OI $             0  24h $             0
             TSLA, NVDA, CRCL, COIN, XMR, GOLD, SILVER, OIL, GAS, BTC, COPPER, PALLADIUM, PLATINUM, USDE, USA500, USA100
hl:vntl        15 mkts  OI $             0  24h $             0  [SUNSET]
             SPACEX, OPENAI, ANTHROPIC, MAG7, SEMIS, ROBOT, INFOTECH, NUCLEAR, DEFENSE, ENERGY, BIOTECH, GOLDJM, SILVERJM, WHEAT, SOY
hl:hyna        25 mkts  OI $             0  24h $             0
             BTC, ETH, HYPE, SOL, LIT, ZEC, XRP, LIGHTER, BNB, DOGE, SUI, PUMP, FARTCOIN, ENA, XMR, LTC, LINK, XPL
hl:km          23 mkts  OI $             0  24h $             0
             US500, BABA, EUR, USBOND, SMALL2000, USTECH, USENERGY, USOIL, TSLA, SILVER, GOLD, AAPL, GOOGL, SEMI, GLDMINE, NVDA, TENCENT, JPN225
hl:abcd         1 mkts  OI $             0  24h $             0
             USA500
hl:cash        17 mkts  OI $             0  24h $             0
             USA500, TSLA, NVDA, HOOD, GOOGL, INTC, AMZN, MSFT, META, GOLD, SILVER, EWY, WTI, BTC, KWEB, ETH, CAR
hl:mkts        24 mkts  OI $             0  24h $        12,262
             US500, BABA, EUR, USBOND, SMALL2000, USTECH, USENERGY, USOIL, TSLA, SILVER, GOLD, AAPL, GOOGL, SEMI, GLDMINE, NVDA, TENCENT, JPN225

total 371 builder markets across 10 dexs
```

## Offchain reference rates (FRED)
```
OFFCHAIN REFERENCE RATES (FRED)

  SOFR      4.22%  2026-12-24     +3bp   Secured Overnight Financing Rate (what a desk funds at)
  DFF       4.14%  2026-12-25     +0bp   Effective fed funds
  IORB      4.15%  2026-12-28     +0bp   Interest on reserve balances
  DGS3MO    4.46%  2026-12-24     +0bp   3-month Treasury
  DGS10     5.04%  2026-12-24     +1bp   10-year Treasury
```

## Carry: funding vs borrow
```
PERP FUNDING (annualized from 8h feed) vs ONCHAIN BORROW

asset        lighter  hyperliq   binance     bybit  aave brw  aave sup
----------------------------------------------------------------------
BTC            10.5%     10.9%      5.9%      2.8%     0.00%     0.00%
ETH            10.5%     10.9%      7.1%      4.3%     0.00%     0.00%
SOL            10.5%     10.9%     10.9%     10.9%         -         -
ENA            10.5%     10.9%      4.0%      1.3%         -         -
HYPE           10.5%     10.9%     10.9%      3.0%         -         -
LINK           10.5%     10.9%     10.1%     -3.5%     0.00%     0.00%
AVAX           10.5%      7.0%      4.5%     -2.0%         -         -
DOGE            5.3%      4.6%     10.9%     10.9%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   GHO      borrow  2.40%  supply  1.02%
  aave   USDT     borrow  2.81%  supply  1.43%
  aave   RLUSD    borrow  3.73%  supply  2.99%
  aave   RLUSD    borrow  3.81%  supply  2.26%
  aave   USDC     borrow  3.96%  supply  2.82%
  aave   GHO      borrow  4.06%  supply  3.26%
  aave   GHO      borrow  4.07%  supply  3.28%
  morpho    cbBTC/USDC    borrow  3.86%  lltv 0.86  $242,115,481
  morpho     kBTC/PYUSD   borrow  4.20%  lltv 0.86  $138,362,517
  morpho   wstETH/USDT    borrow  2.49%  lltv 0.86  $114,870,158
  morpho     WETH/USDC    borrow  0.00%  lltv 0.92  $101,965,516
  morpho     WBTC/USDC    borrow  3.93%  lltv 0.86  $80,098,665
  morpho      PST/PYUSD   borrow  8.02%  lltv 0.86  $70,908,996

OFFCHAIN BENCHMARK: SOFR 4.22% (2026-12-24)
  BTC perp funding 10.51% vs SOFR 4.22%: spread +6.29pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 371 markets, 215 with volume today
  xyz:XYZ100       OI $  713,129,759  funding    -10.7%/yr
  xyz:ANT          OI $  697,588,725  funding    -15.1%/yr
  xyz:SP500        OI $  555,094,960  funding     -4.1%/yr
  xyz:NVDA         OI $  346,060,315  funding      8.6%/yr
  xyz:GOLD         OI $  249,672,562  funding     17.1%/yr
  xyz:GOOGL        OI $  239,119,728  funding     11.4%/yr
  xyz:SKHX         OI $  194,945,086  funding    120.1%/yr
  xyz:SPCX         OI $  143,955,246  funding      5.7%/yr
  xyz:SILVER       OI $   96,560,760  funding      5.5%/yr
  xyz:CL           OI $   90,412,453  funding      5.5%/yr
```
