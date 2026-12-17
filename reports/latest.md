# 2026-12-17

## Market list changes
```
2026-12-16.json -> 2026-12-17.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: no change (31 markets)
hl:km: no change (23 markets)
hl:mkts: no change (24 markets)
hl:para: no change (41 markets)
hl:vntl: no change (15 markets)
hl:xyz: no change (156 markets)
hyperliquid: no change (235 markets)
lighter: no change (235 markets)
variational: 603 -> 603
  NEW     (2): GBPUSDS, IBIT
  REMOVED (2): GUA, PNUT

```

## Funding dispersion
```
208 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
MINIMAX         0.3040%          -    0.0160%    0.2725%    0.2880%      315%/yr
ROBO            0.2560%          -    0.0150%    0.0100%    0.2460%      269%/yr
SKHYNIX               -    0.2548%    0.0770%    0.2952%    0.2182%      239%/yr
DATA            0.1952%          -          -    0.0100%    0.1852%      203%/yr
EVAA           -0.1752%          -    0.0100%    0.0100%    0.1852%      203%/yr  SIGN SPLIT
BOT             0.0272%          -    0.0000%   -0.1285%    0.1557%      171%/yr  SIGN SPLIT
HYUNDAI               -    0.1557%    0.0000%    0.0852%    0.1557%      170%/yr
SAMSUNG               -    0.2214%    0.0745%    0.2292%    0.1547%      169%/yr
STBL            0.1480%    0.1375%    0.0793%    0.0100%    0.1380%      151%/yr
CXMT            0.0904%          -    0.1481%    0.2269%    0.1365%      149%/yr
PRL             0.1448%          -    0.0100%    0.0100%    0.1348%      148%/yr
FOLKS           0.0096%          -    0.1420%    0.0343%    0.1324%      145%/yr
AVNT           -0.0904%    0.0100%    0.0005%    0.0100%    0.1004%      110%/yr  SIGN SPLIT
FIL            -0.0680%   -0.0471%    0.0076%   -0.0215%    0.0756%       83%/yr  SIGN SPLIT
ZHIPU           0.0032%          -    0.0000%    0.0697%    0.0697%       76%/yr
BERA           -0.0120%    0.0048%   -0.0037%   -0.0642%    0.0690%       76%/yr  SIGN SPLIT
SPY            -0.0088%    0.0050%    0.0000%   -0.0576%    0.0626%       69%/yr  SIGN SPLIT
WLD            -0.0352%   -0.0477%   -0.0198%    0.0100%    0.0577%       63%/yr  SIGN SPLIT
USDJPY         -0.0248%   -0.0040%    0.0000%   -0.0534%    0.0534%       58%/yr
DRV             0.0584%          -          -    0.0100%    0.0484%       53%/yr
UNITREE         0.0088%          -    0.0011%    0.0451%    0.0440%       48%/yr
STRK           -0.0088%   -0.0115%   -0.0314%    0.0100%    0.0414%       45%/yr  SIGN SPLIT
AAVE           -0.0296%    0.0036%    0.0100%   -0.0056%    0.0396%       43%/yr  SIGN SPLIT
1000FLOKI      -0.0376%   -0.0103%   -0.0003%   -0.0305%    0.0373%       41%/yr
CASHCAT         0.0096%    0.0460%          -    0.0100%    0.0364%       40%/yr

31 symbols where one venue pays longs while another pays shorts:
  EVAA, BOT, AVNT, FIL, BERA, SPY, WLD, STRK, AAVE, NMR, ARB, CRV, S, APT, DIA, 1000PEPE, STABLE, OP, NIGHT, TRUMP, ALGO, XMR, WLFI, LTC, BCH, POL, INJ, SPX, MSTR, BRENTOIL, PLTR
```

## Builder-deployed markets
```
hl:xyz        156 mkts  OI $ 4,155,288,124  24h $ 3,507,765,441
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          31 mkts  OI $    87,037,328  24h $    66,361,494
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $     9,629,261  24h $     3,707,327
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $       187,180  24h $        90,049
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

  SOFR      4.18%  2026-12-16     -2bp   Secured Overnight Financing Rate (what a desk funds at)
  DFF       4.14%  2026-12-15     +0bp   Effective fed funds
  IORB      4.15%  2026-12-17     +0bp   Interest on reserve balances
  DGS3MO    4.39%  2026-12-15     +0bp   3-month Treasury
  DGS10     4.84%  2026-12-15     -2bp   10-year Treasury
```

## Carry: funding vs borrow
```
PERP FUNDING (annualized from 8h feed) vs ONCHAIN BORROW

asset        lighter  hyperliq   binance     bybit  aave brw  aave sup
----------------------------------------------------------------------
BTC            10.5%     10.9%      5.7%      6.8%     0.00%     0.00%
ETH            10.5%     10.9%     10.9%     10.9%     0.00%     0.00%
SOL            10.5%     10.9%     10.9%     10.9%         -         -
ENA            10.5%     10.9%     10.9%     10.9%         -         -
HYPE           10.5%     10.9%     10.9%     10.9%         -         -
LINK           10.5%     10.9%     10.9%      0.9%     0.00%     0.00%
AVAX           10.5%     10.9%     10.9%      6.3%         -         -
DOGE           10.5%     10.9%     10.9%     10.9%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   USDT     borrow  2.71%  supply  1.33%
  aave   GHO      borrow  3.00%  supply  1.58%
  aave   USDC     borrow  3.41%  supply  2.10%
  aave   RLUSD    borrow  3.63%  supply  2.81%
  aave   GHO      borrow  3.73%  supply  2.76%
  aave   USDC     borrow  3.87%  supply  2.70%
  aave   USDT     borrow  4.25%  supply  3.26%
  morpho    cbBTC/USDC    borrow  4.83%  lltv 0.86  $230,388,037
  morpho     kBTC/PYUSD   borrow 12.29%  lltv 0.86  $119,710,929
  morpho   wstETH/USDT    borrow  2.88%  lltv 0.86  $108,001,474
  morpho     WETH/USDC    borrow  0.00%  lltv 0.92  $101,973,660
  morpho     WBTC/USDC    borrow  4.43%  lltv 0.86  $78,857,352
  morpho    PRIME/PYUSD   borrow  5.82%  lltv 0.86  $70,687,605

OFFCHAIN BENCHMARK: SOFR 4.18% (2026-12-16)
  BTC perp funding 10.51% vs SOFR 4.18%: spread +6.33pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 349 markets, 193 with volume today
  xyz:ANT          OI $  555,154,037  funding    -12.8%/yr
  xyz:SP500        OI $  452,626,029  funding      5.5%/yr
  xyz:NVDA         OI $  444,800,027  funding      5.5%/yr
  xyz:XYZ100       OI $  375,798,934  funding      5.5%/yr
  xyz:GOOGL        OI $  235,661,970  funding     17.7%/yr
  xyz:GOLD         OI $  213,848,163  funding      5.5%/yr
  xyz:SKHX         OI $  185,663,412  funding    273.3%/yr
  xyz:SPCX         OI $  139,397,716  funding      0.8%/yr
  xyz:CL           OI $  110,549,602  funding      5.5%/yr
  xyz:SILVER       OI $  109,511,435  funding      8.6%/yr
```
