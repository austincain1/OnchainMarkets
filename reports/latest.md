# 2026-12-19

## Market list changes
```
2026-12-18.json -> 2026-12-19.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: no change (31 markets)
hl:km: no change (23 markets)
hl:mkts: no change (24 markets)
hl:para: no change (41 markets)
hl:vntl: no change (15 markets)
hl:xyz: 157 -> 158
  NEW     (1): xyz:U

hyperliquid: no change (235 markets)
lighter: no change (235 markets)
variational: 603 -> 600
  REMOVED (3): AIOZ, SOPHON, SOSO

```

## Funding dispersion
```
208 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
STONK           0.3112%          -          -    0.0167%    0.2945%      323%/yr
CASHCAT         0.0392%    0.2676%          -    0.0100%    0.2576%      282%/yr
XTEN            0.2520%    0.0100%          -          -    0.2420%      265%/yr
DATA            0.1536%          -          -    0.0100%    0.1436%      157%/yr
EVAA            0.1384%          -    0.0198%    0.0355%    0.1186%      130%/yr
FOLKS           0.0096%          -    0.1233%    0.0347%    0.1137%      124%/yr
IREN            0.0752%          -    0.0000%   -0.0325%    0.1077%      118%/yr  SIGN SPLIT
CTR             0.0096%          -    0.1123%    0.0100%    0.1027%      112%/yr
ANT             0.1016%          -    0.0000%    0.0000%    0.1016%      111%/yr
NIGHT          -0.0032%          -   -0.0847%    0.0100%    0.0947%      104%/yr  SIGN SPLIT
STBL            0.1024%    0.0247%    0.0100%    0.0100%    0.0924%      101%/yr
S              -0.0784%   -0.0088%   -0.0108%    0.0100%    0.0884%       97%/yr  SIGN SPLIT
WLFI           -0.0544%   -0.0591%   -0.1109%   -0.0355%    0.0754%       83%/yr
MEGA            0.0824%    0.0100%    0.0100%    0.0100%    0.0724%       79%/yr
ROBO            0.0784%          -    0.0317%    0.0100%    0.0684%       75%/yr
CAP             0.0096%          -    0.0729%    0.0100%    0.0633%       69%/yr
CC             -0.0304%   -0.0427%   -0.0201%   -0.0826%    0.0625%       68%/yr
FF              0.0096%          -    0.0691%    0.0100%    0.0595%       65%/yr
STABLE         -0.0464%    0.0100%    0.0100%    0.0100%    0.0564%       62%/yr  SIGN SPLIT
STRK           -0.0280%    0.0008%   -0.0534%   -0.0336%    0.0543%       59%/yr  SIGN SPLIT
TRUMP          -0.0536%   -0.0425%   -0.0212%    0.0000%    0.0536%       59%/yr
APEX            0.0096%   -0.0398%          -    0.0100%    0.0498%       55%/yr  SIGN SPLIT
MSTR            0.0176%    0.0401%    0.0000%    0.0479%    0.0479%       52%/yr
MON             0.0088%    0.0100%   -0.0372%    0.0100%    0.0472%       52%/yr  SIGN SPLIT
AAOI            0.0032%          -    0.0000%   -0.0411%    0.0443%       49%/yr  SIGN SPLIT

35 symbols where one venue pays longs while another pays shorts:
  IREN, NIGHT, S, STABLE, STRK, APEX, MON, AAOI, POL, DYDX, AERO, ALGO, WLD, ARB, AXS, EIGEN, MNT, AZTEC, BERA, JUP, QQQ, SKR, DOT, AAVE, DRV, PAXG, PONS, PENDLE, ICP, BCH, MORPHO, AVAX, VIRTUAL, OP, UNI
```

## Builder-deployed markets
```
hl:xyz        158 mkts  OI $ 4,537,364,957  24h $ 1,835,405,914
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          31 mkts  OI $    86,827,894  24h $    51,800,167
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $    10,116,717  24h $     4,790,651
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $       173,657  24h $       124,971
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

total 351 builder markets across 10 dexs
```

## Offchain reference rates (FRED)
```
OFFCHAIN REFERENCE RATES (FRED)

  SOFR      4.17%  2026-12-17     -1bp   Secured Overnight Financing Rate (what a desk funds at)
  DFF       4.14%  2026-12-17     +0bp   Effective fed funds
  IORB      4.15%  2026-12-21     +0bp   Interest on reserve balances
  DGS3MO    4.40%  2026-12-17     +1bp   3-month Treasury
  DGS10     4.99%  2026-12-17     +9bp   10-year Treasury
```

## Carry: funding vs borrow
```
PERP FUNDING (annualized from 8h feed) vs ONCHAIN BORROW

asset        lighter  hyperliq   binance     bybit  aave brw  aave sup
----------------------------------------------------------------------
BTC            10.5%     10.9%      4.8%     10.9%     0.00%     0.00%
ETH            10.5%     10.9%     10.8%      3.3%     0.00%     0.00%
SOL            10.5%      5.8%     10.9%     10.9%         -         -
ENA            10.5%     10.9%     10.9%     10.9%         -         -
HYPE           10.5%     10.9%     10.9%     10.9%         -         -
LINK           10.5%     10.9%     10.9%      0.8%     0.00%     0.00%
AVAX           10.5%     10.9%     -2.4%      7.1%         -         -
DOGE           10.5%     10.9%     10.9%     10.9%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   GHO      borrow  2.40%  supply  1.02%
  aave   RLUSD    borrow  2.78%  supply  1.21%
  aave   USDT     borrow  2.81%  supply  1.43%
  aave   USDT     borrow  3.23%  supply  1.80%
  aave   USDC     borrow  3.72%  supply  2.49%
  aave   RLUSD    borrow  3.73%  supply  2.95%
  aave   GHO      borrow  3.76%  supply  2.80%
  morpho    cbBTC/USDC    borrow  4.13%  lltv 0.86  $243,198,592
  morpho     kBTC/PYUSD   borrow  4.20%  lltv 0.86  $127,854,067
  morpho   wstETH/USDT    borrow  2.85%  lltv 0.86  $106,379,613
  morpho     WETH/USDC    borrow  0.00%  lltv 0.92  $101,975,232
  morpho     WBTC/USDC    borrow  4.13%  lltv 0.86  $79,189,650
  morpho      PST/PYUSD   borrow  7.69%  lltv 0.86  $70,540,049

OFFCHAIN BENCHMARK: SOFR 4.17% (2026-12-17)
  BTC perp funding 10.51% vs SOFR 4.17%: spread +6.34pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 351 markets, 194 with volume today
  xyz:ANT          OI $  809,621,911  funding    124.9%/yr
  xyz:XYZ100       OI $  508,780,851  funding      5.5%/yr
  xyz:SP500        OI $  459,723,401  funding      5.5%/yr
  xyz:NVDA         OI $  417,985,208  funding      5.5%/yr
  xyz:GOOGL        OI $  250,513,907  funding      5.5%/yr
  xyz:GOLD         OI $  214,303,887  funding      5.5%/yr
  xyz:SKHX         OI $  179,068,343  funding      5.5%/yr
  xyz:SPCX         OI $  146,567,253  funding     31.1%/yr
  xyz:CL           OI $  108,638,974  funding      5.5%/yr
  xyz:MU           OI $  102,125,309  funding      5.5%/yr
```
