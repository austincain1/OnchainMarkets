# 2026-12-27

## Market list changes
```
2026-12-26.json -> 2026-12-27.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: no change (37 markets)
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
BB             -0.2624%          -    0.0100%    0.0100%    0.2724%      298%/yr  SIGN SPLIT
PRL             0.2688%          -    0.0100%    0.0100%    0.2588%      283%/yr
ARC             0.0096%          -    0.0353%    0.2437%    0.2341%      256%/yr
STABLE         -0.1344%    0.0100%    0.0100%    0.0100%    0.1444%      158%/yr  SIGN SPLIT
DIA                   -          -   -0.3488%   -0.2121%    0.1367%      150%/yr
AAOI            0.0032%          -    0.0000%    0.1327%    0.1327%      145%/yr
SPX            -0.1120%    0.0100%    0.0100%    0.0100%    0.1220%      134%/yr  SIGN SPLIT
IREN            0.0032%          -    0.0000%    0.0973%    0.0973%      107%/yr
RIVER           0.1640%          -    0.1172%    0.0681%    0.0959%      105%/yr
WLFI           -0.0192%   -0.0292%   -0.0987%   -0.0214%    0.0795%       87%/yr
SOXL           -0.0872%          -   -0.0147%   -0.0857%    0.0725%       79%/yr
EVAA            0.0696%          -    0.0100%    0.0100%    0.0596%       65%/yr
LITE            0.0032%          -    0.0000%   -0.0525%    0.0557%       61%/yr  SIGN SPLIT
SOXS            0.0632%          -    0.0083%    0.0226%    0.0549%       60%/yr
FOLKS           0.1272%          -    0.0912%    0.1441%    0.0529%       58%/yr
NIGHT          -0.0424%          -    0.0100%    0.0100%    0.0524%       57%/yr  SIGN SPLIT
BERA           -0.0416%   -0.0232%   -0.0069%    0.0100%    0.0516%       57%/yr  SIGN SPLIT
CC             -0.0168%   -0.0393%   -0.0358%    0.0100%    0.0493%       54%/yr  SIGN SPLIT
CTR            -0.0040%          -    0.0440%    0.0100%    0.0480%       53%/yr  SIGN SPLIT
INTC           -0.0320%   -0.0463%    0.0000%   -0.0116%    0.0463%       51%/yr
WLD            -0.0136%   -0.0592%   -0.0155%   -0.0383%    0.0456%       50%/yr
AVNT           -0.0352%    0.0100%    0.0100%    0.0100%    0.0452%       49%/yr  SIGN SPLIT
KORU            0.0032%          -   -0.0003%   -0.0412%    0.0444%       49%/yr  SIGN SPLIT
UNI             0.0096%    0.0100%    0.0052%   -0.0285%    0.0385%       42%/yr  SIGN SPLIT
CRCL           -0.0168%   -0.0369%    0.0000%    0.0000%    0.0369%       40%/yr

58 symbols where one venue pays longs while another pays shorts:
  BB, STABLE, SPX, LITE, NIGHT, BERA, CC, CTR, AVNT, KORU, UNI, ALGO, AAVE, CRO, SEI, DYDX, NET, MON, XLM, WDC, EWY, TRX, KAITO, ARB, LTC, TRUMP, SOL, DELL, JUP, XMR, POL, AMD, ZK, ARM, TAO, DOGE, GRAM, INJ, 1000BONK, APT
```

## Builder-deployed markets
```
hl:xyz        165 mkts  OI $ 4,608,871,296  24h $   217,421,142
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          37 mkts  OI $    73,181,149  24h $    41,633,323
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $    10,192,124  24h $       432,092
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $       138,022  24h $        34,306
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
BTC            10.5%     10.9%      1.0%      4.4%     0.00%     0.00%
ETH            10.5%      7.2%      3.5%      6.8%     0.00%     0.00%
SOL           -12.3%     10.9%      3.9%      3.2%         -         -
ENA            10.5%     10.9%      5.2%     10.9%         -         -
HYPE           10.5%     10.9%     10.9%     -0.9%         -         -
LINK           10.5%     10.9%      7.8%     -1.6%     0.00%     0.00%
AVAX           10.5%      1.4%      8.9%     10.9%         -         -
DOGE           10.5%      2.2%     -6.4%     -3.6%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   USDT     borrow  2.81%  supply  1.43%
  aave   RLUSD    borrow  3.44%  supply  1.85%
  aave   GHO      borrow  3.71%  supply  2.42%
  aave   RLUSD    borrow  3.74%  supply  3.01%
  aave   USDC     borrow  3.99%  supply  2.86%
  aave   GHO      borrow  4.02%  supply  3.21%
  aave   GHO      borrow  4.06%  supply  3.26%
  morpho    cbBTC/USDC    borrow  5.62%  lltv 0.86  $234,898,123
  morpho     kBTC/PYUSD   borrow  4.20%  lltv 0.86  $137,973,769
  morpho   wstETH/USDT    borrow  2.52%  lltv 0.86  $114,904,428
  morpho     WETH/USDC    borrow  0.00%  lltv 0.92  $101,966,570
  morpho     WBTC/USDC    borrow  5.74%  lltv 0.86  $82,154,097
  morpho      PST/PYUSD   borrow  9.61%  lltv 0.86  $70,158,013

OFFCHAIN BENCHMARK: SOFR 4.19% (2026-12-23)
  BTC perp funding 10.51% vs SOFR 4.19%: spread +6.32pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 364 markets, 212 with volume today
  xyz:XYZ100       OI $  731,423,390  funding      5.5%/yr
  xyz:ANT          OI $  710,949,874  funding      5.5%/yr
  xyz:SP500        OI $  547,420,070  funding      5.5%/yr
  xyz:NVDA         OI $  344,920,763  funding      4.8%/yr
  xyz:GOOGL        OI $  245,561,163  funding      5.5%/yr
  xyz:GOLD         OI $  242,485,370  funding      5.5%/yr
  xyz:SKHX         OI $  176,718,837  funding    -39.0%/yr
  xyz:SPCX         OI $  146,347,196  funding     -0.3%/yr
  xyz:CL           OI $   93,383,121  funding      1.1%/yr
  xyz:SILVER       OI $   92,592,255  funding      5.5%/yr
```
