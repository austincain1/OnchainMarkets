# 2026-12-25

## Market list changes
```
2026-12-24.json -> 2026-12-25.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: no change (34 markets)
hl:km: no change (23 markets)
hl:mkts: no change (24 markets)
hl:para: no change (41 markets)
hl:vntl: no change (15 markets)
hl:xyz: 160 -> 165
  NEW     (5): xyz:KALSHI, xyz:KRAKEN, xyz:POLY, xyz:RAMP, xyz:STRIPE

hyperliquid: no change (235 markets)
lighter: no change (235 markets)
variational: no change (600 markets)
```

## Funding dispersion
```
208 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
DIA                   -          -   -0.8921%   -1.1056%    0.2135%      234%/yr
COIN           -0.2496%   -0.2680%   -0.0661%   -0.2252%    0.2019%      221%/yr
STBL            0.1960%    0.0986%    0.0194%    0.0100%    0.1860%      204%/yr
1000TOSHI             -          -   -0.1924%   -0.0130%    0.1794%      196%/yr
ARC             0.0096%          -    0.0100%    0.1534%    0.1438%      157%/yr
FOLKS           0.1904%          -    0.1303%    0.2557%    0.1253%      137%/yr
BB             -0.1128%          -    0.0100%    0.0100%    0.1228%      134%/yr  SIGN SPLIT
RIVER           0.1608%          -    0.0623%    0.0502%    0.1106%      121%/yr
SPX            -0.0880%    0.0100%    0.0100%    0.0100%    0.0980%      107%/yr  SIGN SPLIT
DRV             0.0096%          -          -   -0.0865%    0.0961%      105%/yr  SIGN SPLIT
SKHY            0.0056%          -    0.0000%    0.0958%    0.0958%      105%/yr
PRL             0.1032%          -    0.0100%    0.0100%    0.0932%      102%/yr
WLFI           -0.0216%   -0.0800%    0.0117%    0.0100%    0.0917%      100%/yr  SIGN SPLIT
CAP             0.0096%          -    0.0958%    0.0100%    0.0862%       94%/yr
AERO           -0.0872%   -0.0195%   -0.0136%   -0.0059%    0.0813%       89%/yr
AI             -0.0776%    0.0000%    0.0000%          -    0.0776%       85%/yr
EVAA            0.0832%          -    0.0100%    0.0184%    0.0732%       80%/yr
XMR            -0.0624%    0.0100%    0.0100%    0.0100%    0.0724%       79%/yr  SIGN SPLIT
EWY             0.0032%          -    0.0000%    0.0724%    0.0724%       79%/yr
PIPPIN                -          -    0.0100%    0.0768%    0.0668%       73%/yr
AAVE           -0.0640%   -0.0227%    0.0015%   -0.0122%    0.0655%       72%/yr  SIGN SPLIT
ALGO           -0.0712%   -0.0491%   -0.0139%   -0.0101%    0.0611%       67%/yr
ARB            -0.0184%    0.0100%   -0.0158%   -0.0428%    0.0528%       58%/yr  SIGN SPLIT
TRUMP          -0.0016%   -0.0527%   -0.0268%   -0.0445%    0.0511%       56%/yr
SOXL            0.0440%          -    0.0000%    0.0490%    0.0490%       54%/yr

47 symbols where one venue pays longs while another pays shorts:
  BB, SPX, DRV, WLFI, XMR, AAVE, ARB, CRO, OP, BERA, NIGHT, ICP, 1000BONK, APT, PENDLE, SAMSUNG, STRK, TRX, BCH, DOT, QNT, HBAR, JUP, 1000SHIB, STABLE, ADA, PENGU, ENA, EIGEN, MORPHO, LTC, POL, SOL, LINK, XLM, CRV, MSTR, AZTEC, INJ, ETH
```

## Builder-deployed markets
```
hl:xyz        165 mkts  OI $ 4,548,701,974  24h $   665,351,917
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          34 mkts  OI $    72,983,505  24h $    33,689,573
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $     9,810,955  24h $     5,280,109
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $       126,250  24h $        45,629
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

total 361 builder markets across 10 dexs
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
BTC            10.5%     10.9%     10.9%     -0.5%     0.00%     0.00%
ETH            10.5%      0.5%      5.0%     -2.5%     0.00%     0.00%
SOL             8.8%     -6.3%      9.9%     -2.1%         -         -
ENA            10.5%     10.9%      9.1%     -8.1%         -         -
HYPE           10.5%     10.9%     10.9%      9.6%         -         -
LINK           10.5%     10.9%      6.9%     -5.0%     0.00%     0.00%
AVAX           10.5%     10.9%     10.9%     10.9%         -         -
DOGE           10.5%     10.9%     10.9%     10.9%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   USDT     borrow  2.81%  supply  1.43%
  aave   RLUSD    borrow  3.24%  supply  1.64%
  aave   GHO      borrow  3.71%  supply  2.42%
  aave   RLUSD    borrow  3.80%  supply  3.13%
  aave   USDT     borrow  3.96%  supply  2.82%
  aave   USDC     borrow  3.99%  supply  2.86%
  aave   GHO      borrow  4.02%  supply  3.20%
  morpho    cbBTC/USDC    borrow  8.72%  lltv 0.86  $239,026,587
  morpho     kBTC/PYUSD   borrow  4.20%  lltv 0.86  $137,935,077
  morpho   wstETH/USDT    borrow  2.74%  lltv 0.86  $102,818,807
  morpho     WETH/USDC    borrow  0.00%  lltv 0.92  $101,963,049
  morpho     WBTC/USDC    borrow  8.86%  lltv 0.86  $79,960,593
  morpho      PST/PYUSD   borrow 10.73%  lltv 0.86  $69,660,899

OFFCHAIN BENCHMARK: SOFR 4.19% (2026-12-23)
  BTC perp funding 10.51% vs SOFR 4.19%: spread +6.32pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 361 markets, 207 with volume today
  xyz:XYZ100       OI $  720,863,464  funding      5.5%/yr
  xyz:ANT          OI $  711,594,191  funding    -17.3%/yr
  xyz:SP500        OI $  522,396,174  funding      5.5%/yr
  xyz:NVDA         OI $  335,602,328  funding      5.5%/yr
  xyz:GOOGL        OI $  248,294,426  funding      5.5%/yr
  xyz:GOLD         OI $  235,938,343  funding      5.5%/yr
  xyz:SKHX         OI $  178,944,816  funding     15.7%/yr
  xyz:SPCX         OI $  142,156,603  funding      5.5%/yr
  xyz:SILVER       OI $   93,544,123  funding      3.2%/yr
  xyz:CL           OI $   91,816,674  funding      5.5%/yr
```
