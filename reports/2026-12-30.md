# 2026-12-30

## Market list changes
```
2026-12-29.json -> 2026-12-30.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: no change (40 markets)
hl:km: no change (23 markets)
hl:mkts: no change (24 markets)
hl:para: no change (41 markets)
hl:vntl: no change (15 markets)
hl:xyz: 171 -> 172
  NEW     (1): xyz:ETCHED

hyperliquid: no change (235 markets)
lighter: no change (235 markets)
variational: no change (600 markets)
```

## Funding dispersion
```
208 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
PRL             0.4968%          -    0.2282%    0.0100%    0.4868%      533%/yr
STONK           0.3016%          -          -    0.0100%    0.2916%      319%/yr
TAO            -0.2824%   -0.1662%   -0.0569%   -0.1158%    0.2255%      247%/yr
BMNR            0.0032%          -    0.0977%    0.0501%    0.0945%      103%/yr
EVAA            0.0912%          -    0.0218%    0.0100%    0.0812%       89%/yr
FOLKS           0.0096%          -    0.0816%    0.0672%    0.0720%       79%/yr
STRC           -0.0008%          -    0.0000%   -0.0687%    0.0687%       75%/yr
SKHYNIX               -   -0.0683%    0.0000%    0.0000%    0.0683%       75%/yr
BIO             0.0096%    0.0767%    0.0100%    0.0100%    0.0671%       73%/yr
ONDO           -0.0096%   -0.0559%   -0.0024%    0.0100%    0.0659%       72%/yr  SIGN SPLIT
ARC             0.0672%          -    0.0230%    0.0100%    0.0572%       63%/yr
AVNT           -0.0848%   -0.0292%   -0.0334%   -0.0339%    0.0556%       61%/yr
S              -0.0416%   -0.0089%   -0.0031%    0.0100%    0.0516%       57%/yr  SIGN SPLIT
XPD             0.0480%    0.0218%    0.0513%    0.0000%    0.0513%       56%/yr
DIA                   -          -   -0.1862%   -0.2370%    0.0509%       56%/yr
ZRO             0.0096%    0.0595%    0.0100%    0.0100%    0.0499%       55%/yr
1000BONK        0.0096%   -0.0396%    0.0100%   -0.0037%    0.0496%       54%/yr  SIGN SPLIT
1000SHIB        0.0096%   -0.0350%   -0.0120%   -0.0043%    0.0446%       49%/yr  SIGN SPLIT
NET             0.0040%          -    0.0407%    0.0000%    0.0407%       45%/yr
HOOD            0.0520%    0.0323%    0.0215%    0.0119%    0.0401%       44%/yr
MON            -0.0296%    0.0100%    0.0100%    0.0084%    0.0396%       43%/yr  SIGN SPLIT
PAXG           -0.0288%    0.0100%    0.0100%    0.0094%    0.0388%       42%/yr  SIGN SPLIT
SOXX                  -          -    0.0558%    0.0171%    0.0387%       42%/yr
SYRUP           0.0096%    0.0474%    0.0100%    0.0100%    0.0378%       41%/yr
CRCL            0.0168%    0.0286%    0.0368%    0.0000%    0.0368%       40%/yr

30 symbols where one venue pays longs while another pays shorts:
  ONDO, S, 1000BONK, 1000SHIB, MON, PAXG, DYDX, KAITO, HYPE, IBM, WLFI, LTC, PENGU, SPY, 1000PEPE, FIL, XRP, FF, ADA, AVAX, PLTR, VIRTUAL, UNI, XLM, TRUMP, APT, AAVE, AZTEC, DOT, SUI
```

## Builder-deployed markets
```
hl:xyz        172 mkts  OI $ 4,288,226,094  24h $ 2,079,169,274
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          40 mkts  OI $    76,390,776  24h $    45,188,216
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $     9,763,250  24h $     4,041,414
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
hl:mkts        24 mkts  OI $             0  24h $             0
             US500, BABA, EUR, USBOND, SMALL2000, USTECH, USENERGY, USOIL, TSLA, SILVER, GOLD, AAPL, GOOGL, SEMI, GLDMINE, NVDA, TENCENT, JPN225

total 374 builder markets across 10 dexs
```

## Offchain reference rates (FRED)
```
OFFCHAIN REFERENCE RATES (FRED)

  SOFR      4.21%  2026-12-29     -1bp   Secured Overnight Financing Rate (what a desk funds at)
  DFF       4.14%  2026-12-29     +0bp   Effective fed funds
  IORB      4.15%  2026-12-31     +0bp   Interest on reserve balances
  DGS3MO    4.47%  2026-12-29     -3bp   3-month Treasury
  DGS10     5.07%  2026-12-29     +3bp   10-year Treasury
```

## Carry: funding vs borrow
```
PERP FUNDING (annualized from 8h feed) vs ONCHAIN BORROW

asset        lighter  hyperliq   binance     bybit  aave brw  aave sup
----------------------------------------------------------------------
BTC            10.5%     10.9%      3.3%      7.5%     0.00%     0.00%
ETH             0.9%     10.9%      9.0%     10.9%     0.00%     0.00%
SOL            10.5%     10.9%     10.9%      5.2%         -         -
ENA            10.5%     10.9%     10.9%     10.9%         -         -
HYPE           10.5%    -25.3%     10.9%     -4.9%         -         -
LINK           10.5%     10.9%     10.9%      7.8%     0.00%     0.00%
AVAX            1.8%    -19.1%     -6.7%      3.6%         -         -
DOGE            6.1%      5.9%     10.7%      1.4%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   GHO      borrow  2.62%  supply  1.22%
  aave   USDT     borrow  2.81%  supply  1.43%
  aave   RLUSD    borrow  3.66%  supply  2.89%
  aave   RLUSD    borrow  3.75%  supply  2.19%
  aave   USDC     borrow  3.96%  supply  2.82%
  aave   GHO      borrow  4.06%  supply  3.26%
  aave   GHO      borrow  4.08%  supply  3.30%
  morpho    cbBTC/USDC    borrow  4.15%  lltv 0.86  $237,725,636
  morpho     kBTC/PYUSD   borrow  4.20%  lltv 0.86  $138,504,237
  morpho   wstETH/USDT    borrow  2.45%  lltv 0.86  $113,628,071
  morpho     WETH/USDC    borrow  0.00%  lltv 0.92  $101,970,092
  morpho     WBTC/USDC    borrow  4.26%  lltv 0.86  $79,379,869
  morpho      PST/PYUSD   borrow  7.92%  lltv 0.86  $71,757,532

OFFCHAIN BENCHMARK: SOFR 4.21% (2026-12-29)
  BTC perp funding 10.51% vs SOFR 4.21%: spread +6.30pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 374 markets, 220 with volume today
  xyz:ANT          OI $  676,683,718  funding    -17.3%/yr
  xyz:XYZ100       OI $  633,984,031  funding      5.5%/yr
  xyz:SP500        OI $  554,579,369  funding     -7.9%/yr
  xyz:GOLD         OI $  275,903,314  funding     30.3%/yr
  xyz:NVDA         OI $  271,353,323  funding      6.0%/yr
  xyz:GOOGL        OI $  210,980,240  funding      5.5%/yr
  xyz:SKHX         OI $  167,820,406  funding    -80.6%/yr
  xyz:SPCX         OI $  135,772,945  funding      6.5%/yr
  xyz:SILVER       OI $  101,050,207  funding     16.2%/yr
  xyz:CL           OI $   96,633,129  funding      6.6%/yr
```
