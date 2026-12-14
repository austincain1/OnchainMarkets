# 2026-12-14

## Market list changes
```
2026-12-13.json -> 2026-12-14.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: no change (29 markets)
hl:km: no change (23 markets)
hl:mkts: no change (24 markets)
hl:para: no change (41 markets)
hl:vntl: no change (15 markets)
hl:xyz: 155 -> 156
  NEW     (1): xyz:KRE

hyperliquid: no change (235 markets)
lighter: no change (235 markets)
variational: no change (600 markets)
```

## Funding dispersion
```
208 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
LINEA           0.0096%   -0.0232%    0.0076%   -0.4999%    0.5095%      558%/yr  SIGN SPLIT
EWY            -0.4904%          -    0.0000%   -0.3000%    0.4904%      537%/yr
SOXS            0.0032%          -   -0.1282%   -0.2779%    0.2811%      308%/yr  SIGN SPLIT
DATA           -0.3136%          -          -   -0.5935%    0.2799%      307%/yr
XMR            -0.0912%   -0.0104%   -0.0303%   -0.2779%    0.2674%      293%/yr
MINIMAX         0.0872%          -    0.0000%   -0.1458%    0.2330%      255%/yr  SIGN SPLIT
HANMI                 -          -   -0.1996%    0.0000%    0.1996%      219%/yr
AZTEC          -0.1472%    0.0100%   -0.1094%   -0.0765%    0.1572%      172%/yr  SIGN SPLIT
IREN            0.1464%          -    0.0000%    0.0000%    0.1464%      160%/yr
STABLE         -0.1928%   -0.1775%   -0.0526%   -0.1164%    0.1402%      154%/yr
CAP            -0.0248%          -    0.0724%    0.0230%    0.0972%      106%/yr  SIGN SPLIT
CRO             0.0096%          -          -   -0.0867%    0.0963%      105%/yr  SIGN SPLIT
WLFI           -0.0368%   -0.1006%   -0.0100%   -0.0658%    0.0907%       99%/yr
CXMT           -0.2776%          -   -0.2130%   -0.2697%    0.0646%       71%/yr
TRUMP          -0.0032%   -0.0676%   -0.0322%   -0.0353%    0.0644%       71%/yr
STRC            0.0576%          -    0.0000%          -    0.0576%       63%/yr
FARTCOIN       -0.0640%   -0.0592%   -0.0442%   -0.0079%    0.0561%       61%/yr
BERA           -0.0216%   -0.0142%   -0.0274%   -0.0682%    0.0540%       59%/yr
NMR             0.0096%          -   -0.0431%   -0.0243%    0.0527%       58%/yr  SIGN SPLIT
STRK           -0.0912%   -0.0400%   -0.0563%   -0.0471%    0.0512%       56%/yr
SHEIN           0.0032%          -          -   -0.0469%    0.0501%       55%/yr  SIGN SPLIT
EVAA            0.0592%          -    0.0100%    0.0101%    0.0492%       54%/yr
WLD             0.0040%    0.0035%   -0.0322%   -0.0421%    0.0461%       51%/yr  SIGN SPLIT
ALGO           -0.0528%   -0.0502%   -0.0067%   -0.0123%    0.0461%       50%/yr
NFLX            0.0032%          -    0.0000%    0.0460%    0.0460%       50%/yr

51 symbols where one venue pays longs while another pays shorts:
  LINEA, SOXS, MINIMAX, AZTEC, CAP, CRO, NMR, SHEIN, WLD, ROBO, ZK, UNITREE, S, PENDLE, XPL, MNT, XCU, APT, TRX, 1000FLOKI, CC, DYDX, 1000SHIB, SUI, TIA, POL, ONDO, INJ, DRV, HBAR, XRP, SOL, VVV, PENGU, AVAX, LTC, 1000BONK, AAVE, VIRTUAL, SEI
```

## Builder-deployed markets
```
hl:xyz        156 mkts  OI $ 4,179,539,014  24h $   859,468,778
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          29 mkts  OI $    78,782,666  24h $    18,180,834
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $     9,934,162  24h $     2,607,068
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $       168,658  24h $       101,653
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

total 347 builder markets across 10 dexs
```

## Offchain reference rates (FRED)
```
OFFCHAIN REFERENCE RATES (FRED)

  SOFR      4.15%  2026-12-10    +24bp   Secured Overnight Financing Rate (what a desk funds at)
  DFF       4.14%  2026-12-10    +25bp   Effective fed funds
  IORB      4.15%  2026-12-14     +0bp   Interest on reserve balances
  DGS3MO    4.36%  2026-12-10     -2bp   3-month Treasury
  DGS10     4.93%  2026-12-10     +1bp   10-year Treasury
```

## Carry: funding vs borrow
```
PERP FUNDING (annualized from 8h feed) vs ONCHAIN BORROW

asset        lighter  hyperliq   binance     bybit  aave brw  aave sup
----------------------------------------------------------------------
BTC            -7.0%     -8.9%     -0.1%     -0.6%     0.00%     0.00%
ETH             0.0%     -6.4%     -0.5%     -1.1%     0.00%     0.00%
SOL            10.5%      5.9%     -1.2%     -8.6%         -         -
ENA            10.5%     10.9%     10.9%     10.9%         -         -
HYPE            0.0%     10.9%     10.9%     10.9%         -         -
LINK           10.5%     10.9%      6.8%      6.6%     0.00%     0.00%
AVAX            7.0%     -9.5%     -6.3%      1.3%         -         -
DOGE           10.5%      1.4%      1.1%      1.0%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   USDT     borrow  2.72%  supply  1.34%
  aave   USDC     borrow  2.95%  supply  1.57%
  aave   GHO      borrow  3.00%  supply  1.58%
  aave   GHO      borrow  3.81%  supply  2.87%
  aave   USDC     borrow  3.81%  supply  2.61%
  aave   RLUSD    borrow  3.87%  supply  3.23%
  aave   GHO      borrow  4.08%  supply  3.30%
  morpho    cbBTC/USDC    borrow  3.27%  lltv 0.86  $241,566,823
  morpho   wstETH/USDT    borrow  3.08%  lltv 0.86  $111,300,781
  morpho     WETH/USDC    borrow  0.00%  lltv 0.92  $101,972,686
  morpho     kBTC/PYUSD   borrow  4.20%  lltv 0.86  $97,989,660
  morpho    PRIME/PYUSD   borrow  5.05%  lltv 0.86  $85,880,645
  morpho     WBTC/USDC    borrow  3.28%  lltv 0.86  $80,383,168

OFFCHAIN BENCHMARK: SOFR 4.15% (2026-12-10)
  BTC perp funding -7.01% vs SOFR 4.15%: spread -11.16pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 347 markets, 191 with volume today
  xyz:XYZ100       OI $  484,735,376  funding     -6.6%/yr
  xyz:ANT          OI $  481,300,556  funding     -9.0%/yr
  xyz:SP500        OI $  478,454,919  funding     -2.6%/yr
  xyz:NVDA         OI $  388,836,237  funding      7.8%/yr
  xyz:GOLD         OI $  204,182,225  funding      5.5%/yr
  xyz:GOOGL        OI $  195,232,658  funding     13.9%/yr
  xyz:SKHX         OI $  171,143,825  funding     17.6%/yr
  xyz:BRENTOIL     OI $  139,693,159  funding      5.5%/yr
  xyz:MU           OI $  136,685,188  funding      5.5%/yr
  xyz:SPCX         OI $  126,119,880  funding      5.5%/yr
```
