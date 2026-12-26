# 2026-12-26

## Market list changes
```
2026-12-25.json -> 2026-12-26.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: 34 -> 37
  NEW     (3): io:KLSH, io:KRAK, io:POLY

hl:km: no change (23 markets)
hl:mkts: no change (24 markets)
hl:para: no change (41 markets)
hl:vntl: no change (15 markets)
hl:xyz: no change (165 markets)
hyperliquid: no change (235 markets)
lighter: no change (235 markets)
variational: no change (600 markets)
```

## Funding dispersion
```
208 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
DIA                   -          -   -0.3348%   -0.5537%    0.2189%      240%/yr
FOLKS           0.2824%          -    0.1635%    0.3442%    0.1808%      198%/yr
BERA           -0.0216%   -0.0483%   -0.1513%    0.0048%    0.1561%      171%/yr  SIGN SPLIT
STBL            0.1656%    0.0700%    0.0711%    0.0100%    0.1556%      170%/yr
NIGHT          -0.1184%          -   -0.0076%    0.0100%    0.1284%      141%/yr  SIGN SPLIT
ZORA           -0.1472%   -0.1104%   -0.0846%   -0.0334%    0.1138%      125%/yr
CAP             0.0096%          -    0.1118%    0.0100%    0.1022%      112%/yr
EVAA            0.0592%          -    0.0100%    0.1093%    0.0993%      109%/yr
CTR             0.0096%          -    0.1046%    0.0100%    0.0950%      104%/yr
AVNT           -0.0768%    0.0100%    0.0100%    0.0100%    0.0868%       95%/yr  SIGN SPLIT
AAOI            0.0032%          -    0.0000%    0.0790%    0.0790%       87%/yr
EIGEN           0.0096%   -0.0669%    0.0075%    0.0100%    0.0769%       84%/yr  SIGN SPLIT
BB             -0.0648%          -    0.0100%    0.0100%    0.0748%       82%/yr  SIGN SPLIT
WLFI           -0.0872%   -0.0861%   -0.0575%   -0.1278%    0.0703%       77%/yr
2Z             -0.0584%    0.0100%   -0.0025%    0.0100%    0.0684%       75%/yr  SIGN SPLIT
IREN            0.0032%          -    0.0000%    0.0662%    0.0662%       72%/yr
XMR            -0.0504%    0.0028%    0.0100%    0.0100%    0.0604%       66%/yr  SIGN SPLIT
ADA             0.0000%   -0.0602%   -0.0210%   -0.0293%    0.0602%       66%/yr
ALGO           -0.0656%   -0.0207%   -0.0086%   -0.0141%    0.0570%       62%/yr
PRL             0.0648%          -    0.0100%    0.0100%    0.0548%       60%/yr
AZTEC          -0.0384%    0.0100%    0.0077%    0.0100%    0.0484%       53%/yr  SIGN SPLIT
1000PEPE       -0.0040%   -0.0326%   -0.0523%   -0.0162%    0.0483%       53%/yr
ARC             0.0096%          -    0.0100%    0.0541%    0.0445%       49%/yr
BOT             0.0032%          -    0.0000%   -0.0411%    0.0443%       49%/yr  SIGN SPLIT
DATA            0.0488%          -          -    0.0100%    0.0388%       42%/yr

45 symbols where one venue pays longs while another pays shorts:
  BERA, NIGHT, AVNT, EIGEN, BB, 2Z, XMR, AZTEC, BOT, AERO, POPCAT, PENGU, DRV, KAITO, OP, ARM, ARB, CRV, AXS, WIF, 1000SHIB, XRP, CC, VIRTUAL, TRX, AVAX, SEI, PYTH, FIL, APT, DASH, JUP, SOL, TIA, 1000FLOKI, STRK, AAVE, SUI, AMZN, BTC
```

## Builder-deployed markets
```
hl:xyz        165 mkts  OI $ 4,592,996,333  24h $   248,251,478
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          37 mkts  OI $    72,481,819  24h $     9,452,859
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $    10,073,913  24h $       732,363
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $       136,757  24h $        28,532
             US500, BABA, EUR, USBOND, SMALL2000, USTECH, USENERGY, USOIL, TSLA, SILVER, GOLD, AAPL, GOOGL, SEMI, GLDMINE, NVDA, TENCENT, JPN225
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

total 364 builder markets across 10 dexs
```

## Offchain reference rates (FRED)
```
OFFCHAIN REFERENCE RATES (FRED)

  SOFR      4.19%  2026-12-23     +2bp   Secured Overnight Financing Rate (what a desk funds at)
  DFF       4.14%  2026-12-22     +0bp   Effective fed funds
  IORB      4.15%  2026-12-28     +0bp   Interest on reserve balances
  DGS3MO    4.45%  2026-12-22     +0bp   3-month Treasury
  DGS10     5.02%  2026-12-22     +0bp   10-year Treasury
```

## Carry: funding vs borrow
```
PERP FUNDING (annualized from 8h feed) vs ONCHAIN BORROW

asset        lighter  hyperliq   binance     bybit  aave brw  aave sup
----------------------------------------------------------------------
BTC            10.5%     10.9%      3.7%     -0.6%     0.00%     0.00%
ETH             6.1%      3.0%      2.9%      4.7%     0.00%     0.00%
SOL             3.5%      0.8%      7.5%     -6.7%         -         -
ENA            10.5%     10.9%      7.9%     10.9%         -         -
HYPE           10.5%     10.9%     10.9%      4.6%         -         -
LINK           10.5%     10.9%      2.6%      9.6%     0.00%     0.00%
AVAX            0.9%    -12.9%    -12.1%    -18.8%         -         -
DOGE            7.9%      4.4%     10.9%     10.9%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   USDT     borrow  2.81%  supply  1.43%
  aave   RLUSD    borrow  3.47%  supply  1.88%
  aave   GHO      borrow  3.71%  supply  2.42%
  aave   RLUSD    borrow  3.73%  supply  3.00%
  aave   USDC     borrow  3.99%  supply  2.86%
  aave   USDT     borrow  3.99%  supply  2.87%
  aave   GHO      borrow  4.02%  supply  3.21%
  morpho    cbBTC/USDC    borrow  5.56%  lltv 0.86  $234,695,676
  morpho     kBTC/PYUSD   borrow  4.20%  lltv 0.86  $137,985,063
  morpho   wstETH/USDT    borrow  2.54%  lltv 0.86  $113,825,811
  morpho     WETH/USDC    borrow  0.00%  lltv 0.92  $101,975,222
  morpho     WBTC/USDC    borrow  5.69%  lltv 0.86  $82,101,623
  morpho      PST/PYUSD   borrow 12.23%  lltv 0.86  $69,316,197

OFFCHAIN BENCHMARK: SOFR 4.19% (2026-12-23)
  BTC perp funding 10.51% vs SOFR 4.19%: spread +6.32pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 364 markets, 206 with volume today
  xyz:XYZ100       OI $  726,258,666  funding      5.5%/yr
  xyz:ANT          OI $  710,032,661  funding      5.5%/yr
  xyz:SP500        OI $  550,146,916  funding      5.5%/yr
  xyz:NVDA         OI $  337,842,507  funding      5.5%/yr
  xyz:GOOGL        OI $  246,765,358  funding      5.5%/yr
  xyz:GOLD         OI $  237,959,080  funding      5.5%/yr
  xyz:SKHX         OI $  176,472,284  funding    -10.9%/yr
  xyz:SPCX         OI $  145,595,860  funding      5.5%/yr
  xyz:SILVER       OI $   93,012,353  funding      5.5%/yr
  xyz:CL           OI $   92,423,717  funding      5.5%/yr
```
