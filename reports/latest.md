# 2027-01-01

## Market list changes
```
2026-12-31.json -> 2027-01-01.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: no change (40 markets)
hl:km: no change (23 markets)
hl:mkts: no change (24 markets)
hl:para: no change (41 markets)
hl:vntl: no change (15 markets)
hl:xyz: 172 -> 173
  NEW     (1): xyz:US10Y

hyperliquid: no change (235 markets)
lighter: no change (235 markets)
variational: 600 -> 598
  REMOVED (2): ALPINE, STO

```

## Funding dispersion
```
208 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
PRL             0.0128%          -    0.3519%    0.0100%    0.3419%      374%/yr
WTI             0.1736%    0.1888%    0.0053%    0.1240%    0.1834%      201%/yr
TAO             0.0096%    0.0100%    0.0100%   -0.1568%    0.1668%      183%/yr  SIGN SPLIT
VVV             0.0872%    0.1621%    0.0442%    0.0100%    0.1521%      167%/yr
BRENTOIL        0.1144%    0.1316%    0.0000%          -    0.1316%      144%/yr
MET            -0.0936%    0.0100%    0.0017%    0.0100%    0.1036%      113%/yr  SIGN SPLIT
MEGA            0.0096%    0.1023%    0.0100%    0.0100%    0.0927%      102%/yr
POPCAT          0.0928%    0.0218%    0.0100%    0.0100%    0.0828%       91%/yr
CTR             0.0080%          -   -0.0709%    0.0100%    0.0809%       89%/yr  SIGN SPLIT
MSTR           -0.0376%   -0.0737%    0.0000%    0.0000%    0.0737%       81%/yr
EVAA            0.0912%          -    0.0181%    0.0419%    0.0731%       80%/yr
S              -0.0544%    0.0100%   -0.0072%    0.0100%    0.0644%       71%/yr  SIGN SPLIT
ZORA           -0.0496%    0.0100%    0.0004%    0.0100%    0.0596%       65%/yr  SIGN SPLIT
COIN           -0.0416%   -0.0562%    0.0000%    0.0000%    0.0562%       61%/yr
USDJPY          0.0000%    0.0000%    0.0000%   -0.0551%    0.0551%       60%/yr
SKHYNIX               -   -0.0070%    0.0000%    0.0436%    0.0506%       55%/yr  SIGN SPLIT
SYRUP           0.0096%    0.0578%    0.0100%    0.0100%    0.0482%       53%/yr
CC              0.0080%   -0.0049%   -0.0386%   -0.0182%    0.0466%       51%/yr  SIGN SPLIT
ALGO           -0.0360%    0.0100%    0.0074%    0.0100%    0.0460%       50%/yr  SIGN SPLIT
CASHCAT         0.0992%    0.0578%          -    0.0564%    0.0428%       47%/yr
AVNT           -0.0328%   -0.0324%   -0.0033%    0.0100%    0.0428%       47%/yr  SIGN SPLIT
WLD            -0.0304%    0.0100%   -0.0184%   -0.0111%    0.0404%       44%/yr  SIGN SPLIT
CRCL           -0.0184%   -0.0401%    0.0000%    0.0000%    0.0401%       44%/yr
AVAX           -0.0048%    0.0100%    0.0060%   -0.0253%    0.0353%       39%/yr  SIGN SPLIT
AERO           -0.0240%    0.0100%    0.0068%    0.0100%    0.0340%       37%/yr  SIGN SPLIT

39 symbols where one venue pays longs while another pays shorts:
  TAO, MET, CTR, S, ZORA, SKHYNIX, CC, ALGO, AVNT, WLD, AVAX, AERO, GRAM, XLM, DRV, AAVE, DOT, HYPE, FIL, DOGE, AXS, ETHFI, SNDK, 1000SHIB, MON, UNI, TRX, XRP, NEAR, MORPHO, LDO, ONDO, BCH, BERA, JTO, 1000FLOKI, NIGHT, 1000BONK, XAG
```

## Builder-deployed markets
```
hl:xyz        173 mkts  OI $ 4,214,763,795  24h $   703,726,878
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          40 mkts  OI $    69,983,979  24h $    18,740,846
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $    10,220,540  24h $       833,377
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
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
hl:mkts        24 mkts  OI $             0  24h $             0
             US500, BABA, EUR, USBOND, SMALL2000, USTECH, USENERGY, USOIL, TSLA, SILVER, GOLD, AAPL, GOOGL, SEMI, GLDMINE, NVDA, TENCENT, JPN225

total 375 builder markets across 10 dexs
```

## Offchain reference rates (FRED)
```
OFFCHAIN REFERENCE RATES (FRED)

  SOFR      4.20%  2026-12-30     -1bp   Secured Overnight Financing Rate (what a desk funds at)
  DFF       4.14%  2026-12-30     +0bp   Effective fed funds
  IORB      4.15%  2027-01-04     +0bp   Interest on reserve balances
  DGS3MO    4.46%  2026-12-30     -1bp   3-month Treasury
  DGS10     5.06%  2026-12-30     -1bp   10-year Treasury
```

## Carry: funding vs borrow
```
PERP FUNDING (annualized from 8h feed) vs ONCHAIN BORROW

asset        lighter  hyperliq   binance     bybit  aave brw  aave sup
----------------------------------------------------------------------
BTC            10.5%      4.5%      1.8%      2.9%     0.00%     0.00%
ETH             2.6%      1.1%      6.4%      5.4%     0.00%     0.00%
SOL            10.5%     10.1%     10.9%     10.9%         -         -
ENA            23.7%     10.9%     10.9%     10.9%         -         -
HYPE           10.5%    -11.7%     10.9%    -14.2%         -         -
LINK           10.5%     10.9%     10.9%     10.9%     0.00%     0.00%
AVAX           -5.3%     10.9%      6.5%    -27.7%         -         -
DOGE           -2.6%     -3.2%      0.4%    -20.8%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   GHO      borrow  2.65%  supply  1.24%
  aave   USDT     borrow  2.81%  supply  1.43%
  aave   RLUSD    borrow  3.75%  supply  3.03%
  aave   RLUSD    borrow  3.75%  supply  2.19%
  aave   USDC     borrow  3.96%  supply  2.82%
  aave   GHO      borrow  4.05%  supply  3.26%
  aave   GHO      borrow  4.06%  supply  3.26%
  morpho    cbBTC/USDC    borrow  4.01%  lltv 0.86  $243,021,430
  morpho     kBTC/PYUSD   borrow  4.20%  lltv 0.86  $138,559,577
  morpho   wstETH/USDT    borrow  2.42%  lltv 0.86  $113,605,927
  morpho     WETH/USDC    borrow  0.00%  lltv 0.92  $101,962,412
  morpho     WBTC/USDC    borrow  4.10%  lltv 0.86  $79,117,950
  morpho      PST/PYUSD   borrow  7.82%  lltv 0.86  $72,123,869

OFFCHAIN BENCHMARK: SOFR 4.20% (2026-12-30)
  BTC perp funding 10.51% vs SOFR 4.20%: spread +6.31pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 375 markets, 217 with volume today
  xyz:ANT          OI $  566,045,953  funding      5.5%/yr
  xyz:XYZ100       OI $  535,954,782  funding      5.5%/yr
  xyz:SP500        OI $  528,262,903  funding      5.5%/yr
  xyz:NVDA         OI $  285,250,997  funding      5.5%/yr
  xyz:GOLD         OI $  274,479,825  funding      5.5%/yr
  xyz:GOOGL        OI $  210,289,359  funding      5.5%/yr
  xyz:SKHX         OI $  176,155,231  funding     -7.3%/yr
  xyz:SPCX         OI $  162,988,853  funding     11.0%/yr
  xyz:CL           OI $  138,582,352  funding    205.9%/yr
  xyz:BRENTOIL     OI $  112,886,942  funding    143.4%/yr
```
