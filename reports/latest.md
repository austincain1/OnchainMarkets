# 2026-12-23

## Market list changes
```
2026-12-22.json -> 2026-12-23.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: 32 -> 34
  NEW     (2): io:ANDURIL, io:BA

hl:km: no change (23 markets)
hl:mkts: no change (24 markets)
hl:para: no change (41 markets)
hl:vntl: no change (15 markets)
hl:xyz: no change (159 markets)
hyperliquid: no change (235 markets)
lighter: no change (235 markets)
variational: no change (603 markets)
```

## Funding dispersion
```
208 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
DIA                   -          -   -3.3004%   -3.7292%    0.4288%      469%/yr
SAMSUNG               -    0.1086%    0.0000%    0.1644%    0.1644%      180%/yr
SKHYNIX               -    0.1087%    0.0000%    0.1574%    0.1574%      172%/yr
PRL             0.1536%          -    0.0100%    0.0100%    0.1436%      157%/yr
STABLE         -0.1224%    0.0100%    0.0100%    0.0100%    0.1324%      145%/yr  SIGN SPLIT
ZHIPU           0.1432%          -    0.0212%    0.1475%    0.1264%      138%/yr
FOLKS           0.3008%          -    0.2987%    0.1788%    0.1220%      134%/yr
EVAA            0.1160%          -    0.0100%    0.0670%    0.1060%      116%/yr
XPD             0.0320%    0.0683%    0.1045%    0.0000%    0.1045%      114%/yr
BOT             0.0816%          -    0.0000%    0.0000%    0.0816%       89%/yr
CC             -0.0576%   -0.0076%   -0.0854%   -0.0362%    0.0778%       85%/yr
CTR             0.0096%          -    0.0872%    0.0100%    0.0776%       85%/yr
MINIMAX         0.0992%          -    0.0226%    0.0822%    0.0766%       84%/yr
STRC           -0.0416%          -   -0.0416%   -0.1114%    0.0698%       76%/yr
WLFI           -0.0024%   -0.0713%   -0.0462%   -0.0407%    0.0689%       75%/yr
AAOI            0.0032%          -    0.0000%    0.0517%    0.0517%       57%/yr
VVV             0.0168%    0.0100%    0.0614%    0.0100%    0.0514%       56%/yr
STONK           0.0576%          -          -    0.0100%    0.0476%       52%/yr
NIGHT          -0.0368%          -    0.0100%    0.0100%    0.0468%       51%/yr  SIGN SPLIT
CRO             0.0096%          -          -   -0.0366%    0.0462%       51%/yr  SIGN SPLIT
ZORA           -0.0264%   -0.0066%   -0.0338%    0.0100%    0.0438%       48%/yr  SIGN SPLIT
HYUNDAI               -    0.0418%    0.0000%    0.0083%    0.0418%       46%/yr
WEN            -0.0400%          -    0.0000%          -    0.0400%       44%/yr
CXMT            0.0032%          -    0.0000%    0.0384%    0.0384%       42%/yr
PENDLE         -0.0280%    0.0038%    0.0100%    0.0083%    0.0380%       42%/yr  SIGN SPLIT

31 symbols where one venue pays longs while another pays shorts:
  STABLE, NIGHT, CRO, ZORA, PENDLE, 1000PEPE, OP, STRK, FARTCOIN, XMR, AVNT, SOL, AERO, ONDO, ENA, BCH, ARB, SUI, APT, MNT, ADA, XRP, FIL, 1000BONK, JUP, AVAX, PUMP, HBAR, S, NATGAS, PLTR
```

## Builder-deployed markets
```
hl:xyz        159 mkts  OI $ 4,343,784,232  24h $ 2,427,459,576
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          34 mkts  OI $    75,004,788  24h $    40,055,624
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $     9,640,079  24h $     5,385,067
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $       156,016  24h $        22,408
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

total 355 builder markets across 10 dexs
```

## Offchain reference rates (FRED)
```
OFFCHAIN REFERENCE RATES (FRED)

  SOFR      4.17%  2026-12-22     +0bp   Secured Overnight Financing Rate (what a desk funds at)
  DFF       4.14%  2026-12-21     +0bp   Effective fed funds
  IORB      4.15%  2026-12-23     +0bp   Interest on reserve balances
  DGS3MO    4.45%  2026-12-21     +3bp   3-month Treasury
  DGS10     5.02%  2026-12-21     +4bp   10-year Treasury
```

## Carry: funding vs borrow
```
PERP FUNDING (annualized from 8h feed) vs ONCHAIN BORROW

asset        lighter  hyperliq   binance     bybit  aave brw  aave sup
----------------------------------------------------------------------
BTC            10.5%     10.9%     10.9%     10.9%     0.00%     0.00%
ETH            10.5%     10.7%      6.8%      3.0%     0.00%     0.00%
SOL            10.5%    -13.0%      5.6%     10.1%         -         -
ENA            10.5%     10.9%    -10.2%      4.3%         -         -
HYPE           10.5%     10.9%     10.9%     10.6%         -         -
LINK           10.5%     10.9%     10.9%     10.9%     0.00%     0.00%
AVAX           10.5%     10.9%      8.7%     -3.7%         -         -
DOGE           10.5%     10.9%     10.9%     10.9%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   USDT     borrow  2.81%  supply  1.43%
  aave   RLUSD    borrow  3.21%  supply  1.61%
  aave   RLUSD    borrow  3.85%  supply  3.21%
  aave   USDT     borrow  3.86%  supply  2.56%
  aave   GHO      borrow  3.86%  supply  2.96%
  aave   USDC     borrow  3.99%  supply  2.86%
  aave   USDC     borrow  4.06%  supply  2.97%
  morpho    cbBTC/USDC    borrow  3.50%  lltv 0.86  $251,514,044
  morpho     kBTC/PYUSD   borrow  4.20%  lltv 0.86  $137,893,464
  morpho     WETH/USDC    borrow  0.00%  lltv 0.92  $101,969,050
  morpho   wstETH/USDT    borrow  2.79%  lltv 0.86  $101,691,213
  morpho     WBTC/USDC    borrow  3.57%  lltv 0.86  $79,787,403
  morpho      PST/PYUSD   borrow  7.64%  lltv 0.86  $70,653,437

OFFCHAIN BENCHMARK: SOFR 4.17% (2026-12-22)
  BTC perp funding 10.51% vs SOFR 4.17%: spread +6.34pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 355 markets, 202 with volume today
  xyz:ANT          OI $  692,620,815  funding    -28.9%/yr
  xyz:XYZ100       OI $  619,394,880  funding     -9.0%/yr
  xyz:SP500        OI $  431,366,139  funding      4.6%/yr
  xyz:NVDA         OI $  368,158,048  funding     12.6%/yr
  xyz:GOOGL        OI $  255,531,164  funding     12.5%/yr
  xyz:GOLD         OI $  222,016,154  funding      5.5%/yr
  xyz:SKHX         OI $  174,635,235  funding    119.1%/yr
  xyz:SPCX         OI $  141,829,123  funding      5.5%/yr
  xyz:SILVER       OI $   97,181,606  funding      7.0%/yr
  xyz:CL           OI $   94,097,742  funding      5.5%/yr
```
