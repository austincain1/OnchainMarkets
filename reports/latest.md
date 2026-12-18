# 2026-12-18

## Market list changes
```
2026-12-17.json -> 2026-12-18.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: no change (31 markets)
hl:km: no change (23 markets)
hl:mkts: no change (24 markets)
hl:para: no change (41 markets)
hl:vntl: no change (15 markets)
hl:xyz: 156 -> 157
  NEW     (1): xyz:OPENAI

hyperliquid: no change (235 markets)
lighter: no change (235 markets)
variational: no change (603 markets)
```

## Funding dispersion
```
208 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
FOLKS           0.0096%          -    0.2422%    0.4557%    0.4461%      489%/yr
SKHYNIX               -    0.1932%    0.0000%    0.2495%    0.2495%      273%/yr
SAMSUNG               -    0.2122%    0.0000%    0.1837%    0.2122%      232%/yr
DATA            0.1728%          -          -    0.0100%    0.1628%      178%/yr
BOT             0.0032%          -   -0.1529%   -0.0198%    0.1561%      171%/yr  SIGN SPLIT
UNITREE         0.0928%          -    0.0073%    0.1626%    0.1554%      170%/yr
1000FLOKI      -0.1408%   -0.0554%   -0.1243%   -0.0062%    0.1346%      147%/yr
CXMT            0.1272%          -    0.0000%    0.1127%    0.1272%      139%/yr
HYUNDAI               -    0.1225%    0.0000%    0.0324%    0.1225%      134%/yr
CTR             0.0096%          -    0.0952%    0.0100%    0.0856%       94%/yr
XTEN            0.0240%    0.1009%          -          -    0.0769%       84%/yr
XPT             0.0688%    0.0594%    0.0184%    0.0000%    0.0688%       75%/yr
PRL             0.0784%          -    0.0100%    0.0100%    0.0684%       75%/yr
ROBO            0.0768%          -    0.0100%    0.0100%    0.0668%       73%/yr
S              -0.0560%    0.0100%   -0.0195%    0.0100%    0.0660%       72%/yr  SIGN SPLIT
ARC             0.0096%          -    0.0720%    0.0101%    0.0624%       68%/yr
AVNT           -0.0520%    0.0100%   -0.0285%    0.0100%    0.0620%       68%/yr  SIGN SPLIT
NIGHT          -0.0520%          -    0.0047%    0.0100%    0.0620%       68%/yr  SIGN SPLIT
CC             -0.0256%   -0.0126%    0.0100%   -0.0475%    0.0575%       63%/yr  SIGN SPLIT
CAP             0.0096%          -    0.0662%    0.0100%    0.0566%       62%/yr
ALGO           -0.0464%    0.0100%   -0.0047%   -0.0164%    0.0564%       62%/yr  SIGN SPLIT
PIPPIN                -          -    0.0614%    0.0100%    0.0514%       56%/yr
ONDO           -0.0360%    0.0100%   -0.0133%   -0.0117%    0.0460%       50%/yr  SIGN SPLIT
USDJPY         -0.0160%   -0.0091%   -0.0450%    0.0000%    0.0450%       49%/yr
STRK           -0.0480%   -0.0734%   -0.0285%   -0.0315%    0.0449%       49%/yr

45 symbols where one venue pays longs while another pays shorts:
  BOT, S, AVNT, NIGHT, CC, ALGO, ONDO, DYDX, EVAA, MON, FIL, APT, TTWO, 1000SHIB, WLFI, POL, ETHFI, AERO, ADA, 1000PEPE, AVGO, DASH, WLD, MORPHO, AAVE, XRP, LTC, LDO, AVAX, SKR, VIRTUAL, TSLA, PLTR, PYTH, LINK, PENGU, BRENTOIL, DOT, BERA, NATGAS
```

## Builder-deployed markets
```
hl:xyz        157 mkts  OI $ 4,335,289,713  24h $ 3,581,745,432
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          31 mkts  OI $    84,881,624  24h $   105,837,821
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $    10,310,372  24h $     6,752,111
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $       195,554  24h $        58,797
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

total 350 builder markets across 10 dexs
```

## Offchain reference rates (FRED)
```
OFFCHAIN REFERENCE RATES (FRED)

  SOFR      4.17%  2026-12-17     -1bp   Secured Overnight Financing Rate (what a desk funds at)
  DFF       4.14%  2026-12-16     +0bp   Effective fed funds
  IORB      4.15%  2026-12-18     +0bp   Interest on reserve balances
  DGS3MO    4.39%  2026-12-16     +0bp   3-month Treasury
  DGS10     4.90%  2026-12-16     +6bp   10-year Treasury
```

## Carry: funding vs borrow
```
PERP FUNDING (annualized from 8h feed) vs ONCHAIN BORROW

asset        lighter  hyperliq   binance     bybit  aave brw  aave sup
----------------------------------------------------------------------
BTC            10.5%     10.9%      5.1%      3.2%     0.00%     0.00%
ETH            10.5%     10.9%      3.3%     10.9%     0.00%     0.00%
SOL            10.5%     10.9%      0.2%     10.9%         -         -
ENA            10.5%     10.9%     10.9%     10.9%         -         -
HYPE           10.5%     10.9%     10.9%     10.9%         -         -
LINK           10.5%     10.9%     10.9%     -2.7%     0.00%     0.00%
AVAX           10.5%     -0.2%      4.7%     -8.5%         -         -
DOGE            8.8%     10.6%     10.9%     10.9%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   GHO      borrow  2.38%  supply  1.00%
  aave   USDT     borrow  2.81%  supply  1.43%
  aave   USDC     borrow  3.53%  supply  2.25%
  aave   RLUSD    borrow  3.63%  supply  2.82%
  aave   GHO      borrow  3.75%  supply  2.78%
  aave   USDC     borrow  3.87%  supply  2.70%
  aave   GHO      borrow  4.08%  supply  3.30%
  morpho    cbBTC/USDC    borrow  4.36%  lltv 0.86  $242,781,383
  morpho     kBTC/PYUSD   borrow  4.20%  lltv 0.86  $127,826,310
  morpho   wstETH/USDT    borrow  2.83%  lltv 0.86  $107,973,238
  morpho     WETH/USDC    borrow  0.00%  lltv 0.92  $101,960,406
  morpho     WBTC/USDC    borrow  4.23%  lltv 0.86  $79,119,462
  morpho    PRIME/PYUSD   borrow  5.63%  lltv 0.86  $70,458,491

OFFCHAIN BENCHMARK: SOFR 4.17% (2026-12-17)
  BTC perp funding 10.51% vs SOFR 4.17%: spread +6.34pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 350 markets, 193 with volume today
  xyz:ANT          OI $  640,175,608  funding    -40.7%/yr
  xyz:XYZ100       OI $  487,021,886  funding     -5.3%/yr
  xyz:SP500        OI $  466,723,503  funding     -1.1%/yr
  xyz:NVDA         OI $  429,996,909  funding      5.5%/yr
  xyz:GOOGL        OI $  240,439,800  funding     10.8%/yr
  xyz:GOLD         OI $  216,311,428  funding      5.5%/yr
  xyz:SKHX         OI $  171,465,690  funding    212.0%/yr
  xyz:SPCX         OI $  145,338,246  funding     -3.8%/yr
  xyz:MU           OI $  120,685,139  funding      6.9%/yr
  xyz:CL           OI $  107,800,801  funding     -3.9%/yr
```
