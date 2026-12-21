# 2026-12-21

## Market list changes
```
2026-12-20.json -> 2026-12-21.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: no change (32 markets)
hl:km: no change (23 markets)
hl:mkts: no change (24 markets)
hl:para: no change (41 markets)
hl:vntl: no change (15 markets)
hl:xyz: 158 -> 159
  NEW     (1): xyz:VXX

hyperliquid: no change (235 markets)
lighter: no change (235 markets)
variational: no change (603 markets)
```

## Funding dispersion
```
208 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
STABLE         -0.2368%   -0.0864%   -0.0449%   -0.1497%    0.1919%      210%/yr
MNT             0.0096%   -0.1437%          -    0.0100%    0.1537%      168%/yr  SIGN SPLIT
EVAA           -0.1304%          -    0.0100%    0.0100%    0.1404%      154%/yr  SIGN SPLIT
DRV             0.0096%          -          -   -0.1253%    0.1349%      148%/yr  SIGN SPLIT
RIVER           0.1376%          -    0.0419%    0.0100%    0.1276%      140%/yr
HYUNDAI               -    0.1262%    0.0000%    0.0000%    0.1262%      138%/yr
WLFI           -0.0600%   -0.0880%    0.0100%   -0.0082%    0.0980%      107%/yr  SIGN SPLIT
TRUMP          -0.1848%   -0.1376%   -0.0993%   -0.1480%    0.0855%       94%/yr
ALGO           -0.0776%   -0.0512%   -0.0266%    0.0057%    0.0833%       91%/yr  SIGN SPLIT
CC             -0.0112%   -0.0556%   -0.0326%   -0.0930%    0.0818%       90%/yr
IREN            0.0896%          -    0.0114%    0.0187%    0.0782%       86%/yr
STRC           -0.0744%          -    0.0000%    0.0000%    0.0744%       81%/yr
PRL             0.0808%          -    0.0100%    0.0100%    0.0708%       78%/yr
XLM            -0.0552%   -0.0300%   -0.0272%    0.0085%    0.0637%       70%/yr  SIGN SPLIT
USELESS         0.0136%    0.0749%    0.0483%    0.0378%    0.0613%       67%/yr
CRV             0.0048%   -0.0512%   -0.0180%   -0.0306%    0.0560%       61%/yr  SIGN SPLIT
OP             -0.0040%   -0.0590%   -0.0349%   -0.0294%    0.0550%       60%/yr
S              -0.0400%   -0.0180%   -0.0409%    0.0100%    0.0509%       56%/yr  SIGN SPLIT
JUP            -0.0232%   -0.0161%   -0.0397%    0.0100%    0.0497%       54%/yr  SIGN SPLIT
VVV             0.0096%    0.0100%    0.0579%    0.0100%    0.0483%       53%/yr
HBAR           -0.0376%    0.0100%   -0.0156%   -0.0043%    0.0476%       52%/yr  SIGN SPLIT
LINEA           0.0096%    0.0100%   -0.0361%    0.0100%    0.0461%       50%/yr  SIGN SPLIT
CRO             0.0096%          -          -   -0.0362%    0.0458%       50%/yr  SIGN SPLIT
STBL            0.0544%    0.0100%    0.0264%    0.0100%    0.0444%       49%/yr
FOLKS           0.1840%          -    0.1400%    0.1674%    0.0440%       48%/yr

55 symbols where one venue pays longs while another pays shorts:
  MNT, EVAA, DRV, WLFI, ALGO, XLM, CRV, S, JUP, HBAR, LINEA, CRO, APEX, XMR, ETHFI, AVNT, DOT, KAITO, AAVE, UNI, TRX, BERA, DYDX, PENGU, ICP, ROBO, SEI, ZK, INJ, MORPHO, 0G, EIGEN, ADA, LTC, AVAX, MON, SUI, NEAR, FIL, WLD
```

## Builder-deployed markets
```
hl:xyz        159 mkts  OI $ 4,470,059,421  24h $ 2,921,181,415
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          32 mkts  OI $    77,445,972  24h $    59,091,499
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $    10,382,962  24h $     5,742,143
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $       181,619  24h $        99,534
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

total 353 builder markets across 10 dexs
```

## Offchain reference rates (FRED)
```
OFFCHAIN REFERENCE RATES (FRED)

  SOFR      4.18%  2026-12-18     +1bp   Secured Overnight Financing Rate (what a desk funds at)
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
BTC            10.5%     -1.5%      7.9%     -1.7%     0.00%     0.00%
ETH            10.5%      4.8%      6.4%     -0.4%     0.00%     0.00%
SOL            10.5%     10.9%      9.9%      3.3%         -         -
ENA            10.5%     10.9%     10.9%     10.9%         -         -
HYPE           10.5%     10.9%     10.9%      4.6%         -         -
LINK           10.5%     10.9%     10.9%      0.3%     0.00%     0.00%
AVAX           -1.8%     -8.8%     -6.9%     10.9%         -         -
DOGE            0.0%     -8.2%      1.0%    -11.5%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   GHO      borrow  2.40%  supply  1.02%
  aave   RLUSD    borrow  2.41%  supply  0.91%
  aave   USDT     borrow  2.81%  supply  1.43%
  aave   USDT     borrow  3.61%  supply  2.25%
  aave   RLUSD    borrow  3.76%  supply  3.05%
  aave   USDC     borrow  3.77%  supply  2.55%
  aave   GHO      borrow  3.82%  supply  2.90%
  morpho    cbBTC/USDC    borrow  3.38%  lltv 0.86  $262,990,418
  morpho     kBTC/PYUSD   borrow  4.20%  lltv 0.86  $134,849,876
  morpho   wstETH/USDT    borrow  2.71%  lltv 0.86  $109,860,930
  morpho     WETH/USDC    borrow  0.00%  lltv 0.92  $101,962,455
  morpho     WBTC/USDC    borrow  3.38%  lltv 0.86  $84,677,648
  morpho    PRIME/PYUSD   borrow  5.57%  lltv 0.86  $71,401,077

OFFCHAIN BENCHMARK: SOFR 4.18% (2026-12-18)
  BTC perp funding 10.51% vs SOFR 4.18%: spread +6.33pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 353 markets, 197 with volume today
  xyz:ANT          OI $  691,050,148  funding     -1.9%/yr
  xyz:XYZ100       OI $  645,716,000  funding     -3.0%/yr
  xyz:SP500        OI $  442,128,066  funding      5.4%/yr
  xyz:NVDA         OI $  379,734,124  funding      5.5%/yr
  xyz:GOOGL        OI $  253,947,225  funding      9.0%/yr
  xyz:GOLD         OI $  219,779,341  funding     14.5%/yr
  xyz:SKHX         OI $  163,186,391  funding      5.5%/yr
  xyz:SPCX         OI $  140,716,633  funding      5.5%/yr
  xyz:CL           OI $  109,612,086  funding      5.0%/yr
  xyz:SOXL         OI $  103,178,468  funding      5.5%/yr
```
