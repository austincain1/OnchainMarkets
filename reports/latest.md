# 2026-12-13

## Market list changes
```
2026-12-12.json -> 2026-12-13.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: 28 -> 29
  NEW     (1): io:TSLA

hl:km: no change (23 markets)
hl:mkts: no change (24 markets)
hl:para: no change (41 markets)
hl:vntl: no change (15 markets)
hl:xyz: no change (155 markets)
hyperliquid: no change (235 markets)
lighter: no change (235 markets)
variational: no change (600 markets)
```

## Funding dispersion
```
208 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
DATA           -1.1912%          -          -   -0.9263%    0.2649%      290%/yr
XMR            -0.1960%    0.0100%   -0.0136%   -0.1559%    0.2060%      226%/yr  SIGN SPLIT
WLFI           -0.1000%   -0.2176%   -0.0519%   -0.0823%    0.1657%      181%/yr
STONK           0.2040%          -          -    0.0422%    0.1618%      177%/yr
IREN            0.0032%          -    0.0000%    0.1152%    0.1152%      126%/yr
CAP             0.0096%          -    0.1202%    0.0393%    0.1106%      121%/yr
EVAA            0.0600%          -    0.0100%    0.1156%    0.1056%      116%/yr
NMR             0.0096%          -   -0.0756%   -0.0591%    0.0852%       93%/yr  SIGN SPLIT
MSTR            0.0608%    0.0806%    0.0000%    0.0774%    0.0806%       88%/yr
DASH            0.0096%   -0.0685%    0.0017%    0.0100%    0.0785%       86%/yr  SIGN SPLIT
TRUMP          -0.0024%   -0.0672%    0.0037%   -0.0286%    0.0709%       78%/yr  SIGN SPLIT
SPX             0.0096%   -0.0553%    0.0100%    0.0100%    0.0653%       72%/yr  SIGN SPLIT
EIGEN           0.0032%   -0.0553%    0.0100%    0.0100%    0.0653%       72%/yr  SIGN SPLIT
FOLKS           0.0744%          -    0.0100%    0.0100%    0.0644%       71%/yr
MON             0.0096%    0.0100%    0.0020%   -0.0531%    0.0631%       69%/yr  SIGN SPLIT
STBL            0.0720%    0.0100%    0.0100%    0.0312%    0.0620%       68%/yr
EWY             0.0032%          -    0.0000%    0.0603%    0.0603%       66%/yr
CRCL            0.0376%    0.0562%    0.0000%    0.0501%    0.0562%       62%/yr
ADA            -0.0080%   -0.0342%   -0.0227%   -0.0629%    0.0549%       60%/yr
SEI             0.0096%   -0.0436%   -0.0152%   -0.0342%    0.0532%       58%/yr  SIGN SPLIT
S              -0.0392%   -0.0046%   -0.0104%    0.0100%    0.0492%       54%/yr  SIGN SPLIT
NBIS            0.0368%          -    0.0000%    0.0486%    0.0486%       53%/yr
CTR             0.0096%          -    0.0561%    0.0100%    0.0465%       51%/yr
HOOD            0.0208%    0.0440%    0.0000%    0.0243%    0.0440%       48%/yr
COIN            0.0240%    0.0405%    0.0000%    0.0000%    0.0405%       44%/yr

49 symbols where one venue pays longs while another pays shorts:
  XMR, NMR, DASH, TRUMP, SPX, EIGEN, MON, SEI, S, POL, PONS, ICP, STABLE, FIL, GMX, TRX, 1000PEPE, MNT, DYDX, PYTH, BCH, ENA, WIF, AAVE, ARB, CRV, ZK, AVNT, NIGHT, SOXS, GRAM, UNI, 1000FLOKI, AVAX, 1000BONK, ALGO, APT, FF, PENGU, XRP
```

## Builder-deployed markets
```
hl:xyz        155 mkts  OI $ 4,182,474,472  24h $   344,573,198
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          29 mkts  OI $    77,966,972  24h $    17,391,816
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $    10,601,763  24h $     2,050,306
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $       187,343  24h $        75,816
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

total 346 builder markets across 10 dexs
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
BTC            10.5%     10.9%      2.2%      5.3%     0.00%     0.00%
ETH             5.3%      1.7%      1.7%      1.5%     0.00%     0.00%
SOL            10.5%     10.9%      8.2%     -0.2%         -         -
ENA            10.5%     10.9%     -1.9%    -17.8%         -         -
HYPE           10.5%     10.9%     10.9%     10.9%         -         -
LINK           -3.5%      8.8%      0.7%      3.0%     0.00%     0.00%
AVAX          -14.0%    -10.0%    -15.1%      4.9%         -         -
DOGE           10.5%      1.5%      8.6%      2.6%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   USDT     borrow  2.72%  supply  1.34%
  aave   RLUSD    borrow  2.96%  supply  1.37%
  aave   GHO      borrow  2.99%  supply  1.58%
  aave   USDC     borrow  3.59%  supply  2.32%
  aave   GHO      borrow  3.81%  supply  2.87%
  aave   USDC     borrow  3.81%  supply  2.61%
  aave   RLUSD    borrow  3.88%  supply  3.25%
  morpho    cbBTC/USDC    borrow  3.33%  lltv 0.86  $239,611,250
  morpho   wstETH/USDT    borrow  3.11%  lltv 0.86  $111,889,071
  morpho     WETH/USDC    borrow  0.00%  lltv 0.92  $101,973,744
  morpho     kBTC/PYUSD   borrow  4.20%  lltv 0.86  $97,979,392
  morpho    PRIME/PYUSD   borrow  5.23%  lltv 0.86  $85,757,420
  morpho     WBTC/USDC    borrow  3.33%  lltv 0.86  $79,984,404

OFFCHAIN BENCHMARK: SOFR 4.15% (2026-12-10)
  BTC perp funding 10.51% vs SOFR 4.15%: spread +6.36pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 346 markets, 191 with volume today
  xyz:ANT          OI $  494,355,043  funding      5.5%/yr
  xyz:SP500        OI $  476,517,858  funding      5.5%/yr
  xyz:XYZ100       OI $  472,947,791  funding      5.5%/yr
  xyz:NVDA         OI $  397,577,209  funding     36.8%/yr
  xyz:GOLD         OI $  205,453,358  funding      5.5%/yr
  xyz:GOOGL        OI $  193,378,433  funding      5.5%/yr
  xyz:SKHX         OI $  173,908,501  funding     32.0%/yr
  xyz:MU           OI $  136,910,173  funding     35.2%/yr
  xyz:BRENTOIL     OI $  131,423,090  funding      5.5%/yr
  xyz:SPCX         OI $  123,814,538  funding      5.5%/yr
```
