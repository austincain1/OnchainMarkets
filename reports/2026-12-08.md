# 2026-12-08

## Market list changes
```
2026-12-06.json -> 2026-12-08.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: 27 -> 28
  NEW     (1): io:U

hl:km: no change (23 markets)
hl:mkts: no change (24 markets)
hl:para: no change (41 markets)
hl:vntl: no change (15 markets)
hl:xyz: 153 -> 154
  NEW     (1): xyz:ADVANTEST

hyperliquid: no change (235 markets)
lighter: 235 -> 235
  NEW     (1): ALGO
  REMOVED (1): ADI

variational: 600 -> 605
  NEW     (5): CYPH, DDOG, EQT, EURUSDS, OXY

```

## Funding dispersion
```
208 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
BRENTOIL       -0.2944%   -0.1818%   -0.3834%          -    0.2015%      221%/yr
NMR            -0.6816%          -   -0.7433%   -0.5454%    0.1979%      217%/yr
STABLE         -0.2376%   -0.0756%   -0.0560%   -0.1979%    0.1816%      199%/yr
S              -0.1272%   -0.0373%   -0.0032%    0.0100%    0.1372%      150%/yr  SIGN SPLIT
AVNT           -0.1232%   -0.0550%   -0.0173%    0.0100%    0.1332%      146%/yr  SIGN SPLIT
AZTEC          -0.3080%   -0.3978%   -0.4253%   -0.3625%    0.1173%      128%/yr
STRC            0.0000%          -   -0.1041%          -    0.1041%      114%/yr
NATGAS         -1.0696%   -1.1034%   -1.0000%          -    0.1034%      113%/yr
WTI            -0.0680%   -0.0692%   -0.1694%   -0.1314%    0.1014%      111%/yr
FOLKS           0.0096%          -    0.0853%    0.0499%    0.0757%       83%/yr
KAITO          -0.0584%   -0.0207%    0.0093%    0.0100%    0.0684%       75%/yr  SIGN SPLIT
XTEN            0.0776%    0.0100%          -          -    0.0676%       74%/yr
MNT             0.0096%    0.0100%          -   -0.0564%    0.0664%       73%/yr  SIGN SPLIT
STRK           -0.0352%   -0.0181%   -0.0829%   -0.0166%    0.0664%       73%/yr
0G              0.0096%   -0.0555%    0.0100%    0.0095%    0.0655%       72%/yr  SIGN SPLIT
EIGEN          -0.0544%    0.0100%   -0.0189%   -0.0277%    0.0644%       71%/yr  SIGN SPLIT
BERA           -0.0112%   -0.0750%   -0.0244%   -0.0535%    0.0638%       70%/yr
EVAA            0.0192%          -    0.0293%    0.0823%    0.0631%       69%/yr
NET             0.0032%          -   -0.0044%   -0.0577%    0.0609%       67%/yr  SIGN SPLIT
XPL            -0.0136%   -0.0075%    0.0004%   -0.0605%    0.0609%       67%/yr  SIGN SPLIT
INJ            -0.0168%   -0.0774%   -0.0222%   -0.0204%    0.0606%       66%/yr
CTR             0.0096%          -    0.0626%    0.0337%    0.0530%       58%/yr
SAMSUNG               -    0.0517%    0.0000%    0.0000%    0.0517%       57%/yr
WLD            -0.0528%   -0.0497%   -0.0404%   -0.0910%    0.0506%       55%/yr
KORU            0.0032%          -    0.0492%    0.0000%    0.0492%       54%/yr

63 symbols where one venue pays longs while another pays shorts:
  S, AVNT, KAITO, MNT, 0G, EIGEN, NET, XPL, ZK, ROBO, APT, BB, PENDLE, CRV, LIT, CC, SPX, VIRTUAL, SEI, CHIP, JUP, ADA, FIL, CRO, 1000SHIB, JTO, AAVE, MEGA, WIF, TRUMP, GMX, DIA, HBAR, XLM, XRP, POL, 1000FLOKI, PENGU, PLTR, BCH
```

## Builder-deployed markets
```
hl:xyz        154 mkts  OI $ 3,888,026,849  24h $ 2,822,379,455
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          28 mkts  OI $    73,902,237  24h $    51,962,985
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $     9,814,786  24h $     3,233,673
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $       176,880  24h $       130,453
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

total 344 builder markets across 10 dexs
```

## Offchain reference rates (FRED)
```
OFFCHAIN REFERENCE RATES (FRED)

  SOFR      3.91%  2026-12-07     +0bp   Secured Overnight Financing Rate (what a desk funds at)
  DFF       3.89%  2026-12-07     +0bp   Effective fed funds
  IORB      3.90%  2026-12-09     +0bp   Interest on reserve balances
  DGS3MO    4.37%  2026-12-07     +3bp   3-month Treasury
  DGS10     5.01%  2026-12-07     +0bp   10-year Treasury
```

## Carry: funding vs borrow
```
PERP FUNDING (annualized from 8h feed) vs ONCHAIN BORROW

asset        lighter  hyperliq   binance     bybit  aave brw  aave sup
----------------------------------------------------------------------
BTC            -1.8%     -0.9%      0.9%      0.8%     0.00%     0.00%
ETH             0.9%     10.9%      7.7%      0.7%     0.00%     0.00%
SOL             7.0%      8.3%      9.7%      3.6%         -         -
ENA            10.5%     10.9%     10.9%     10.9%         -         -
HYPE           10.5%     10.9%     10.9%     10.9%         -         -
LINK            1.8%     10.9%      5.2%     10.9%     0.00%     0.00%
AVAX           -0.9%    -12.8%     -4.2%     -6.6%         -         -
DOGE            7.0%     -2.2%      7.0%     10.9%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   USDT     borrow  2.71%  supply  1.34%
  aave   GHO      borrow  2.99%  supply  1.58%
  aave   USDT     borrow  3.73%  supply  2.22%
  aave   USDC     borrow  3.77%  supply  2.27%
  aave   GHO      borrow  3.81%  supply  2.87%
  aave   USDC     borrow  3.87%  supply  2.69%
  aave   USDC     borrow  3.91%  supply  2.75%
  morpho    cbBTC/USDC    borrow  3.45%  lltv 0.86  $249,298,406
  morpho PT-reUSD-10DEC2026/USDC    borrow  7.99%  lltv 0.92  $120,626,583
  morpho    PRIME/PYUSD   borrow  6.02%  lltv 0.86  $107,687,810
  morpho     WETH/USDC    borrow  0.00%  lltv 0.92  $101,972,168
  morpho   wstETH/USDT    borrow  3.42%  lltv 0.86  $101,877,489
  morpho     WBTC/USDC    borrow  3.45%  lltv 0.86  $78,808,143

OFFCHAIN BENCHMARK: SOFR 3.91% (2026-12-07)
  BTC perp funding -1.75% vs SOFR 3.91%: spread -5.66pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 344 markets, 186 with volume today
  xyz:SP500        OI $  457,085,397  funding      5.5%/yr
  xyz:NVDA         OI $  392,178,054  funding     33.3%/yr
  xyz:ANT          OI $  368,935,875  funding    -25.3%/yr
  xyz:XYZ100       OI $  342,557,889  funding      5.5%/yr
  xyz:GOLD         OI $  244,270,045  funding      5.5%/yr
  xyz:GOOGL        OI $  214,752,636  funding      8.4%/yr
  xyz:MU           OI $  157,618,223  funding     24.2%/yr
  xyz:SKHX         OI $  155,614,688  funding     31.0%/yr
  xyz:BRENTOIL     OI $  137,746,274  funding   -197.8%/yr
  xyz:CL           OI $  137,330,263  funding    -75.2%/yr
```
