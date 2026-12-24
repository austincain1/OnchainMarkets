# 2026-12-24

## Market list changes
```
2026-12-23.json -> 2026-12-24.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: no change (34 markets)
hl:km: no change (23 markets)
hl:mkts: no change (24 markets)
hl:para: no change (41 markets)
hl:vntl: no change (15 markets)
hl:xyz: 159 -> 160
  NEW     (1): xyz:ANDURIL

hyperliquid: no change (235 markets)
lighter: no change (235 markets)
variational: 603 -> 600
  REMOVED (3): BOBA, HEI, MOVR

```

## Funding dispersion
```
208 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
DIA                   -          -   -0.8929%   -1.5419%    0.6491%      711%/yr
ZORA           -0.3080%   -0.1822%   -0.1369%   -0.0042%    0.3038%      333%/yr
ARC             0.0184%          -    0.0129%    0.2961%    0.2832%      310%/yr
XTEN            0.0696%    0.3372%          -          -    0.2676%      293%/yr
EVAA            0.0536%          -    0.0304%    0.2644%    0.2340%      256%/yr
KORU           -0.3248%          -   -0.3785%   -0.5521%    0.2273%      249%/yr
1000TOSHI             -          -   -0.6129%   -0.3899%    0.2229%      244%/yr
SAMSUNG               -   -0.0380%    0.0000%   -0.1625%    0.1625%      178%/yr
NIGHT          -0.0904%          -    0.0100%    0.0100%    0.1004%      110%/yr  SIGN SPLIT
CTR             0.0096%          -    0.0897%    0.0100%    0.0801%       88%/yr
STRC           -0.1008%          -   -0.0567%   -0.1293%    0.0725%       79%/yr
SKHYNIX               -   -0.0693%    0.0000%   -0.0720%    0.0720%       79%/yr
RIVER           0.0840%          -    0.0600%    0.0146%    0.0694%       76%/yr
MINIMAX        -0.0624%          -    0.0000%   -0.0672%    0.0672%       74%/yr
PRL             0.0736%          -    0.0100%    0.0100%    0.0636%       70%/yr
EIGEN           0.0096%   -0.0474%    0.0100%    0.0100%    0.0574%       63%/yr  SIGN SPLIT
1000PEPE        0.0096%   -0.0029%   -0.0441%   -0.0087%    0.0537%       59%/yr  SIGN SPLIT
ADA             0.0096%   -0.0090%    0.0100%   -0.0437%    0.0537%       59%/yr  SIGN SPLIT
XPD             0.0032%    0.0163%    0.0536%    0.0000%    0.0536%       59%/yr
JUP            -0.0208%   -0.0420%   -0.0011%    0.0100%    0.0520%       57%/yr  SIGN SPLIT
ALGO           -0.0408%    0.0095%    0.0046%    0.0100%    0.0508%       56%/yr  SIGN SPLIT
ANT            -0.0304%          -   -0.0081%   -0.0555%    0.0474%       52%/yr
CAP             0.0096%          -    0.0533%    0.0100%    0.0437%       48%/yr
FOLKS           0.2072%          -    0.1856%    0.2278%    0.0421%       46%/yr
HYUNDAI               -   -0.0378%    0.0000%    0.0000%    0.0378%       41%/yr

29 symbols where one venue pays longs while another pays shorts:
  NIGHT, EIGEN, 1000PEPE, ADA, JUP, ALGO, ONDO, APT, AERO, PENDLE, MON, KAITO, WLFI, WLD, DOT, VIRTUAL, FIL, CHIP, BCH, ARB, AZTEC, SUI, MORPHO, NATGAS, AAPL, POPCAT, MSTR, META, BRENTOIL
```

## Builder-deployed markets
```
hl:xyz        160 mkts  OI $ 4,546,581,498  24h $ 2,203,684,942
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          34 mkts  OI $    72,482,803  24h $    51,721,170
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $    10,387,395  24h $     8,765,657
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $       163,933  24h $       136,286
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

total 356 builder markets across 10 dexs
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
BTC            10.5%     10.9%     10.9%     10.9%     0.00%     0.00%
ETH            10.5%     10.9%     10.9%      7.1%     0.00%     0.00%
SOL            10.5%     10.9%     10.9%      7.8%         -         -
ENA            10.5%     10.9%     10.9%     10.9%         -         -
HYPE           10.5%     10.9%     10.9%      2.1%         -         -
LINK           10.5%     10.9%     10.4%      7.4%     0.00%     0.00%
AVAX           10.5%     10.9%     10.9%     10.9%         -         -
DOGE           10.5%     10.9%     10.9%     10.1%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   USDT     borrow  2.81%  supply  1.43%
  aave   RLUSD    borrow  3.24%  supply  1.64%
  aave   RLUSD    borrow  3.81%  supply  3.15%
  aave   USDT     borrow  3.85%  supply  2.67%
  aave   GHO      borrow  3.94%  supply  3.08%
  aave   USDC     borrow  3.99%  supply  2.86%
  aave   USDT     borrow  4.00%  supply  2.75%
  morpho    cbBTC/USDC    borrow  3.51%  lltv 0.86  $250,739,754
  morpho     kBTC/PYUSD   borrow  4.20%  lltv 0.86  $137,915,126
  morpho     WETH/USDC    borrow  0.00%  lltv 0.92  $101,961,479
  morpho   wstETH/USDT    borrow  2.78%  lltv 0.86  $101,504,868
  morpho     WBTC/USDC    borrow  3.54%  lltv 0.86  $84,606,867
  morpho      PST/PYUSD   borrow  7.64%  lltv 0.86  $70,670,175

OFFCHAIN BENCHMARK: SOFR 4.19% (2026-12-23)
  BTC perp funding 10.51% vs SOFR 4.19%: spread +6.32pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 356 markets, 206 with volume today
  xyz:ANT          OI $  727,268,618  funding    -27.3%/yr
  xyz:XYZ100       OI $  706,976,317  funding    -22.4%/yr
  xyz:SP500        OI $  508,191,915  funding    -15.7%/yr
  xyz:NVDA         OI $  344,777,029  funding      5.5%/yr
  xyz:GOOGL        OI $  252,568,438  funding      5.5%/yr
  xyz:GOLD         OI $  231,395,380  funding     12.5%/yr
  xyz:SKHX         OI $  177,729,488  funding    -77.1%/yr
  xyz:SPCX         OI $  145,804,698  funding      3.5%/yr
  xyz:CL           OI $   91,395,861  funding      0.4%/yr
  xyz:SILVER       OI $   88,695,139  funding      5.5%/yr
```
