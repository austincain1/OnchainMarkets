# 2026-12-16

## Market list changes
```
2026-12-15.json -> 2026-12-16.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: 30 -> 31
  NEW     (1): io:RBLX

hl:km: no change (23 markets)
hl:mkts: no change (24 markets)
hl:para: no change (41 markets)
hl:vntl: no change (15 markets)
hl:xyz: no change (156 markets)
hyperliquid: no change (235 markets)
lighter: no change (235 markets)
variational: 602 -> 603
  NEW     (1): GEV

```

## Funding dispersion
```
208 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
FOLKS           0.6568%          -    0.3533%    0.7990%    0.4458%      488%/yr
WLFI            0.0096%   -0.0150%   -0.2317%   -0.0909%    0.2413%      264%/yr  SIGN SPLIT
SKHYNIX               -    0.2046%    0.0809%    0.2533%    0.1724%      189%/yr
ZHIPU           0.1968%          -    0.0383%    0.1762%    0.1585%      174%/yr
HYUNDAI               -    0.1296%    0.0000%    0.0000%    0.1296%      142%/yr
SAMSUNG               -    0.1851%    0.0646%    0.1846%    0.1205%      132%/yr
MINIMAX         0.1488%          -    0.0288%    0.1239%    0.1200%      131%/yr
STRK           -0.0208%   -0.1191%   -0.0766%   -0.0698%    0.0983%      108%/yr
DATA            0.1040%          -          -    0.0100%    0.0940%      103%/yr
CXMT            0.0512%          -    0.0270%    0.1173%    0.0904%       99%/yr
S              -0.0800%   -0.0177%   -0.0240%    0.0100%    0.0900%       99%/yr  SIGN SPLIT
CAP             0.0096%          -    0.0839%    0.0739%    0.0743%       81%/yr
BERA           -0.0592%   -0.0273%    0.0018%   -0.0399%    0.0610%       67%/yr  SIGN SPLIT
AVNT           -0.0504%    0.0100%   -0.0053%    0.0100%    0.0604%       66%/yr  SIGN SPLIT
AAVE           -0.0440%    0.0053%    0.0095%    0.0100%    0.0540%       59%/yr  SIGN SPLIT
JUP            -0.0152%    0.0093%    0.0061%   -0.0432%    0.0525%       57%/yr  SIGN SPLIT
POPCAT          0.0096%   -0.0401%    0.0100%    0.0100%    0.0501%       55%/yr  SIGN SPLIT
LIT            -0.0400%   -0.0090%    0.0100%    0.0100%    0.0500%       55%/yr  SIGN SPLIT
CASHCAT         0.0096%    0.0425%          -   -0.0060%    0.0485%       53%/yr  SIGN SPLIT
1000FLOKI      -0.0384%    0.0100%    0.0028%    0.0100%    0.0484%       53%/yr  SIGN SPLIT
CTR             0.0096%          -    0.0538%    0.0100%    0.0442%       48%/yr
ARC             0.0320%          -    0.0531%    0.0100%    0.0431%       47%/yr
FIL            -0.0296%    0.0100%   -0.0047%    0.0090%    0.0396%       43%/yr  SIGN SPLIT
DRV             0.0496%          -          -    0.0100%    0.0396%       43%/yr
UNITREE         0.0496%          -    0.0109%    0.0213%    0.0387%       42%/yr

46 symbols where one venue pays longs while another pays shorts:
  WLFI, S, BERA, AVNT, AAVE, JUP, POPCAT, LIT, CASHCAT, 1000FLOKI, FIL, 1000BONK, TIA, USELESS, APT, LTC, MORPHO, ARB, TRUMP, EIGEN, CRO, DYDX, POL, INJ, SEI, ZK, OP, EVAA, DOT, CC, GRAM, PAXG, BCH, ETH, TRX, HYPE, DOGE, ADA, AVAX, PLTR
```

## Builder-deployed markets
```
hl:xyz        156 mkts  OI $ 4,132,677,540  24h $ 3,601,725,878
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          31 mkts  OI $    84,349,310  24h $    69,791,831
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $     9,359,158  24h $     4,014,637
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $       251,090  24h $        91,555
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

total 349 builder markets across 10 dexs
```

## Offchain reference rates (FRED)
```
OFFCHAIN REFERENCE RATES (FRED)

  SOFR      4.20%  2026-12-15     +6bp   Secured Overnight Financing Rate (what a desk funds at)
  DFF       4.14%  2026-12-14     +0bp   Effective fed funds
  IORB      4.15%  2026-12-16     +0bp   Interest on reserve balances
  DGS3MO    4.39%  2026-12-14     +2bp   3-month Treasury
  DGS10     4.86%  2026-12-14     -2bp   10-year Treasury
```

## Carry: funding vs borrow
```
PERP FUNDING (annualized from 8h feed) vs ONCHAIN BORROW

asset        lighter  hyperliq   binance     bybit  aave brw  aave sup
----------------------------------------------------------------------
BTC            10.5%     10.9%      9.1%      5.6%     0.00%     0.00%
ETH            -7.9%     10.9%      0.4%     -3.6%     0.00%     0.00%
SOL            10.5%     10.9%      6.7%      1.8%         -         -
ENA            10.5%     10.9%     10.9%     10.9%         -         -
HYPE           10.5%     10.9%     10.9%     -7.0%         -         -
LINK            5.3%     10.9%     10.4%      3.9%     0.00%     0.00%
AVAX           -5.3%      0.7%      6.0%      9.5%         -         -
DOGE           -2.6%     -6.7%      4.9%    -12.4%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   USDT     borrow  2.71%  supply  1.33%
  aave   GHO      borrow  3.00%  supply  1.58%
  aave   USDC     borrow  3.39%  supply  2.06%
  aave   RLUSD    borrow  3.63%  supply  2.81%
  aave   GHO      borrow  3.72%  supply  2.75%
  aave   USDC     borrow  3.87%  supply  2.70%
  aave   USDT     borrow  4.39%  supply  3.47%
  morpho    cbBTC/USDC    borrow  3.55%  lltv 0.86  $232,974,635
  morpho   wstETH/USDT    borrow  2.88%  lltv 0.86  $107,012,966
  morpho     WETH/USDC    borrow  0.00%  lltv 0.92  $101,971,069
  morpho     kBTC/PYUSD   borrow  4.10%  lltv 0.86  $98,067,814
  morpho     WBTC/USDC    borrow  3.63%  lltv 0.86  $79,486,762
  morpho    PRIME/PYUSD   borrow  5.62%  lltv 0.86  $72,300,352

OFFCHAIN BENCHMARK: SOFR 4.20% (2026-12-15)
  BTC perp funding 10.51% vs SOFR 4.20%: spread +6.31pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 349 markets, 193 with volume today
  xyz:ANT          OI $  556,914,210  funding    -33.3%/yr
  xyz:SP500        OI $  463,605,249  funding     -0.6%/yr
  xyz:NVDA         OI $  442,719,996  funding     26.1%/yr
  xyz:XYZ100       OI $  407,840,701  funding      4.0%/yr
  xyz:GOLD         OI $  209,436,114  funding      5.5%/yr
  xyz:GOOGL        OI $  202,377,969  funding     15.6%/yr
  xyz:SKHX         OI $  176,926,559  funding    228.0%/yr
  xyz:SPCX         OI $  138,156,081  funding      4.8%/yr
  xyz:BRENTOIL     OI $  114,618,399  funding      5.5%/yr
  xyz:CL           OI $  110,754,171  funding      5.5%/yr
```
