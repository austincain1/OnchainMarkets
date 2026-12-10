# 2026-12-10

## Market list changes
```
2026-12-08.json -> 2026-12-10.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: no change (28 markets)
hl:km: no change (23 markets)
hl:mkts: no change (24 markets)
hl:para: no change (41 markets)
hl:vntl: no change (15 markets)
hl:xyz: no change (154 markets)
hyperliquid: no change (235 markets)
lighter: no change (235 markets)
variational: 605 -> 606
  NEW     (1): NET

```

## Funding dispersion
```
208 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
EVAA            0.0096%          -    0.0211%    0.7105%    0.7009%      768%/yr
ZHIPU          -0.5376%          -   -0.0959%   -0.5363%    0.4417%      484%/yr
CXMT           -0.2448%          -   -0.0523%   -0.3809%    0.3286%      360%/yr
MINIMAX        -0.2552%          -    0.0000%   -0.2862%    0.2862%      313%/yr
KORU           -0.3624%          -   -0.1100%   -0.2332%    0.2524%      276%/yr
NMR            -0.3952%          -   -0.6347%   -0.4144%    0.2395%      262%/yr
SOXS            0.2864%          -    0.1754%    0.4090%    0.2336%      256%/yr
SOXL           -0.3488%          -   -0.1239%   -0.2453%    0.2249%      246%/yr
HANMI                 -          -   -0.1749%   -0.3465%    0.1716%      188%/yr
AZTEC          -0.1664%   -0.0224%   -0.0796%   -0.0465%    0.1440%      158%/yr
STRC           -0.0480%          -    0.0927%          -    0.1407%      154%/yr  SIGN SPLIT
S              -0.1200%   -0.0269%   -0.0299%    0.0100%    0.1300%      142%/yr  SIGN SPLIT
FOLKS           0.1304%          -    0.0100%    0.0100%    0.1204%      132%/yr
MRNA           -0.1184%          -    0.0000%    0.0000%    0.1184%      130%/yr
RAY            -0.1064%          -    0.0000%          -    0.1064%      117%/yr
ENA             0.0096%    0.0100%   -0.0206%   -0.0867%    0.0967%      106%/yr  SIGN SPLIT
BOT             0.0392%          -    0.0962%    0.0000%    0.0962%      105%/yr
SAMSUNG               -    0.0762%    0.1513%    0.1604%    0.0842%       92%/yr
NIGHT          -0.0728%          -   -0.0045%    0.0024%    0.0752%       82%/yr  SIGN SPLIT
CC             -0.0192%    0.0100%   -0.0153%   -0.0651%    0.0751%       82%/yr  SIGN SPLIT
UNITREE        -0.0640%          -    0.0000%   -0.0748%    0.0748%       82%/yr
WLFI            0.0040%   -0.0152%   -0.0693%   -0.0164%    0.0733%       80%/yr  SIGN SPLIT
WLD            -0.1072%   -0.0364%   -0.0524%   -0.0515%    0.0708%       78%/yr
BERA            0.0096%    0.0012%   -0.0608%   -0.0174%    0.0704%       77%/yr  SIGN SPLIT
GMX            -0.0600%    0.0100%   -0.0078%   -0.0554%    0.0700%       77%/yr  SIGN SPLIT

71 symbols where one venue pays longs while another pays shorts:
  STRC, S, ENA, NIGHT, CC, WLFI, BERA, GMX, ALGO, AVNT, STABLE, XPL, 1000PEPE, BIO, EIGEN, ZK, 2Z, SKY, USELESS, NEAR, CAP, APT, PENDLE, MNT, DOGE, DYDX, PYTH, LDO, LINEA, POL, MSTR, FIL, FARTCOIN, MET, MORPHO, 1000FLOKI, JTO, ZORA, MEGA, VIRTUAL
```

## Builder-deployed markets
```
hl:xyz        154 mkts  OI $ 3,896,657,390  24h $ 4,468,631,918
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          28 mkts  OI $    79,247,295  24h $    60,035,433
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $     9,594,988  24h $     4,597,469
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $       166,217  24h $       166,481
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

  SOFR      3.91%  2026-12-08     +0bp   Secured Overnight Financing Rate (what a desk funds at)
  DFF       3.89%  2026-12-08     +0bp   Effective fed funds
  IORB      4.15%  2026-12-10    +25bp   Interest on reserve balances
  DGS3MO    4.37%  2026-12-08     +0bp   3-month Treasury
  DGS10     5.01%  2026-12-08     +0bp   10-year Treasury
```

## Carry: funding vs borrow
```
PERP FUNDING (annualized from 8h feed) vs ONCHAIN BORROW

asset        lighter  hyperliq   binance     bybit  aave brw  aave sup
----------------------------------------------------------------------
BTC             5.3%     -1.7%     -5.5%     -5.7%     0.00%     0.00%
ETH             9.6%    -12.3%     -4.0%     -0.7%     0.00%     0.00%
SOL            10.5%      0.4%      8.2%     10.9%         -         -
ENA            10.5%     10.9%    -22.5%    -94.9%         -         -
HYPE           10.5%     10.9%     10.9%     10.9%         -         -
LINK          -10.5%      5.7%      1.6%      6.6%     0.00%     0.00%
AVAX            2.6%    -11.2%     -6.7%    -17.2%         -         -
DOGE           10.5%      2.2%      3.5%    -29.8%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   USDT     borrow  2.71%  supply  1.34%
  aave   RLUSD    borrow  2.95%  supply  1.36%
  aave   GHO      borrow  2.99%  supply  1.58%
  aave   USDT     borrow  3.73%  supply  2.22%
  aave   USDC     borrow  3.77%  supply  2.56%
  aave   GHO      borrow  3.81%  supply  2.87%
  aave   USDC     borrow  3.81%  supply  2.61%
  morpho    cbBTC/USDC    borrow  4.26%  lltv 0.86  $231,848,547
  morpho PT-reUSD-10DEC2026/USDC    borrow  7.85%  lltv 0.92  $104,809,691
  morpho     WETH/USDC    borrow  0.00%  lltv 0.92  $101,978,852
  morpho   wstETH/USDT    borrow  4.33%  lltv 0.86  $97,558,511
  morpho    PRIME/PYUSD   borrow  5.64%  lltv 0.86  $95,888,001
  morpho      PST/PYUSD   borrow  8.51%  lltv 0.86  $73,398,103

OFFCHAIN BENCHMARK: SOFR 3.91% (2026-12-08)
  BTC perp funding 5.26% vs SOFR 3.91%: spread +1.35pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 344 markets, 190 with volume today
  xyz:SP500        OI $  454,479,409  funding      5.5%/yr
  xyz:ANT          OI $  391,272,314  funding    -24.3%/yr
  xyz:NVDA         OI $  382,784,788  funding      5.5%/yr
  xyz:XYZ100       OI $  344,454,252  funding      5.5%/yr
  xyz:GOLD         OI $  237,048,973  funding      5.5%/yr
  xyz:GOOGL        OI $  210,708,609  funding     20.3%/yr
  xyz:SKHX         OI $  178,375,918  funding      5.5%/yr
  xyz:MU           OI $  145,521,513  funding    -15.6%/yr
  xyz:BRENTOIL     OI $  136,549,167  funding    -68.5%/yr
  xyz:CL           OI $  132,625,574  funding    -31.7%/yr
```
