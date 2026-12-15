# 2026-12-15

## Market list changes
```
2026-12-14.json -> 2026-12-15.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: 29 -> 30
  NEW     (1): io:MSFT

hl:km: no change (23 markets)
hl:mkts: no change (24 markets)
hl:para: no change (41 markets)
hl:vntl: no change (15 markets)
hl:xyz: no change (156 markets)
hyperliquid: no change (235 markets)
lighter: no change (235 markets)
variational: 600 -> 602
  NEW     (2): CEG, JNJ

```

## Funding dispersion
```
208 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
MINIMAX         0.3632%          -    0.0742%    0.6022%    0.5280%      578%/yr
FOLKS           0.1808%          -    0.0100%    0.0100%    0.1708%      187%/yr
WLFI           -0.1992%   -0.1706%   -0.0812%   -0.2513%    0.1701%      186%/yr
DATA            0.1608%          -          -    0.0100%    0.1508%      165%/yr
SKHYNIX               -    0.1040%    0.0262%    0.1324%    0.1061%      116%/yr
EVAA            0.1000%          -    0.0100%    0.0145%    0.0900%       99%/yr
BOT             0.0032%          -   -0.0812%   -0.0032%    0.0844%       92%/yr  SIGN SPLIT
BERA           -0.0624%    0.0029%   -0.0229%    0.0100%    0.0724%       79%/yr  SIGN SPLIT
CXMT            0.0032%          -   -0.0668%    0.0000%    0.0700%       77%/yr  SIGN SPLIT
LIT            -0.0008%   -0.0540%    0.0100%    0.0100%    0.0640%       70%/yr  SIGN SPLIT
1000BONK        0.0096%   -0.0351%   -0.0225%   -0.0543%    0.0639%       70%/yr  SIGN SPLIT
DYDX           -0.0512%    0.0100%    0.0040%    0.0100%    0.0612%       67%/yr  SIGN SPLIT
CAP             0.0096%          -    0.0683%    0.0404%    0.0587%       64%/yr
IREN            0.0560%          -    0.0000%    0.0000%    0.0560%       61%/yr
1000PEPE        0.0040%   -0.0449%   -0.0047%    0.0100%    0.0549%       60%/yr  SIGN SPLIT
FARTCOIN       -0.0448%   -0.0156%   -0.0121%    0.0100%    0.0548%       60%/yr  SIGN SPLIT
ONDO            0.0000%   -0.0463%    0.0050%    0.0072%    0.0535%       59%/yr  SIGN SPLIT
VVV            -0.0432%    0.0100%    0.0100%    0.0100%    0.0532%       58%/yr  SIGN SPLIT
ARB            -0.0416%    0.0040%   -0.0004%    0.0100%    0.0516%       57%/yr  SIGN SPLIT
TRX            -0.0032%    0.0100%   -0.0135%   -0.0415%    0.0515%       56%/yr  SIGN SPLIT
PENGU          -0.0408%   -0.0002%    0.0092%    0.0100%    0.0508%       56%/yr  SIGN SPLIT
RIVER           0.0576%          -    0.0469%    0.0100%    0.0476%       52%/yr
IBM             0.0032%          -    0.0465%    0.0000%    0.0465%       51%/yr
SHEIN           0.0032%          -          -   -0.0428%    0.0460%       50%/yr  SIGN SPLIT
CHIP            0.0096%    0.0100%    0.0100%   -0.0346%    0.0446%       49%/yr  SIGN SPLIT

52 symbols where one venue pays longs while another pays shorts:
  BOT, BERA, CXMT, LIT, 1000BONK, DYDX, 1000PEPE, FARTCOIN, ONDO, VVV, ARB, TRX, PENGU, SHEIN, CHIP, AAVE, STABLE, TIA, XLM, JUP, IWM, ALGO, PYTH, AZTEC, CC, ICP, XMR, ADA, NMR, APT, PENDLE, WLD, INJ, UNITREE, SEI, DOT, TAO, ETH, SPX, BTC
```

## Builder-deployed markets
```
hl:xyz        156 mkts  OI $ 4,145,842,860  24h $ 3,226,159,476
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          30 mkts  OI $    78,139,056  24h $    75,948,598
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $    10,176,516  24h $     4,220,726
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $       181,906  24h $       119,790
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

total 348 builder markets across 10 dexs
```

## Offchain reference rates (FRED)
```
OFFCHAIN REFERENCE RATES (FRED)

  SOFR      4.13%  2026-12-11     -2bp   Secured Overnight Financing Rate (what a desk funds at)
  DFF       4.14%  2026-12-11     +0bp   Effective fed funds
  IORB      4.15%  2026-12-15     +0bp   Interest on reserve balances
  DGS3MO    4.37%  2026-12-11     +1bp   3-month Treasury
  DGS10     4.88%  2026-12-11     -5bp   10-year Treasury
```

## Carry: funding vs borrow
```
PERP FUNDING (annualized from 8h feed) vs ONCHAIN BORROW

asset        lighter  hyperliq   binance     bybit  aave brw  aave sup
----------------------------------------------------------------------
BTC             0.0%     -3.7%     10.9%     -5.1%     0.00%     0.00%
ETH             0.0%     10.2%      5.4%     -7.4%     0.00%     0.00%
SOL            10.5%      2.4%      5.4%      1.3%         -         -
ENA            10.5%     10.9%     10.9%     10.9%         -         -
HYPE           -6.1%      5.8%      4.2%      0.2%         -         -
LINK           -0.9%     -0.3%     10.9%      8.7%     0.00%     0.00%
AVAX           -1.8%     -3.7%      0.0%     10.9%         -         -
DOGE            1.8%      3.4%      7.8%      8.7%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   USDT     borrow  2.72%  supply  1.34%
  aave   GHO      borrow  3.00%  supply  1.58%
  aave   USDC     borrow  3.00%  supply  1.62%
  aave   RLUSD    borrow  3.76%  supply  3.04%
  aave   GHO      borrow  3.81%  supply  2.87%
  aave   USDT     borrow  4.28%  supply  3.29%
  aave   USDC     borrow  4.45%  supply  3.55%
  morpho    cbBTC/USDC    borrow  3.18%  lltv 0.86  $243,246,987
  morpho   wstETH/USDT    borrow  2.85%  lltv 0.86  $107,768,404
  morpho     WETH/USDC    borrow  0.00%  lltv 0.92  $101,963,492
  morpho     kBTC/PYUSD   borrow  4.20%  lltv 0.86  $98,013,552
  morpho     WBTC/USDC    borrow  3.18%  lltv 0.86  $79,425,823
  morpho    PRIME/PYUSD   borrow  5.50%  lltv 0.86  $74,385,039

OFFCHAIN BENCHMARK: SOFR 4.13% (2026-12-11)
  BTC perp funding 0.00% vs SOFR 4.13%: spread -4.13pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 348 markets, 192 with volume today
  xyz:ANT          OI $  531,597,398  funding    -16.4%/yr
  xyz:SP500        OI $  486,943,415  funding      0.6%/yr
  xyz:XYZ100       OI $  481,254,628  funding      1.9%/yr
  xyz:NVDA         OI $  377,527,692  funding      6.5%/yr
  xyz:GOLD         OI $  204,614,939  funding      5.5%/yr
  xyz:GOOGL        OI $  189,724,433  funding      5.5%/yr
  xyz:SKHX         OI $  159,110,417  funding    113.9%/yr
  xyz:MU           OI $  142,466,185  funding      5.5%/yr
  xyz:BRENTOIL     OI $  138,474,135  funding      5.5%/yr
  xyz:SPCX         OI $  135,753,782  funding      5.5%/yr
```
