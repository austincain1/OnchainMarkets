# 2026-12-11

## Market list changes
```
2026-12-10.json -> 2026-12-11.json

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
variational: 606 -> 605
  REMOVED (1): CYPH

```

## Funding dispersion
```
208 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
CXMT           -0.0488%          -   -0.5279%   -0.4851%    0.4791%      525%/yr
WEN            -0.2056%          -    0.0398%          -    0.2454%      269%/yr  SIGN SPLIT
WLFI           -0.1832%   -0.2670%   -0.1871%   -0.1553%    0.1117%      122%/yr
BOT             0.0032%          -   -0.1071%   -0.0335%    0.1103%      121%/yr  SIGN SPLIT
NATGAS         -0.5536%   -0.5500%   -0.6587%          -    0.1088%      119%/yr
SAMSUNG               -   -0.0053%    0.1017%    0.0385%    0.1070%      117%/yr  SIGN SPLIT
CAP            -0.0280%          -    0.0771%    0.0100%    0.1051%      115%/yr  SIGN SPLIT
ALGO            0.0096%   -0.0943%   -0.0267%   -0.0281%    0.1039%      114%/yr  SIGN SPLIT
XTEN            0.0456%    0.1478%          -          -    0.1022%      112%/yr
AVNT           -0.0824%    0.0001%    0.0100%    0.0100%    0.0924%      101%/yr  SIGN SPLIT
UNITREE         0.0032%          -   -0.0837%   -0.0636%    0.0869%       95%/yr  SIGN SPLIT
SMIC           -0.0848%          -          -   -0.0014%    0.0834%       91%/yr
S              -0.0728%   -0.0002%    0.0100%    0.0070%    0.0828%       91%/yr  SIGN SPLIT
AAVE           -0.0712%   -0.0162%    0.0048%    0.0003%    0.0760%       83%/yr  SIGN SPLIT
EIGEN          -0.0096%   -0.0567%   -0.0654%    0.0100%    0.0754%       83%/yr  SIGN SPLIT
STBL            0.0784%    0.0100%    0.0100%    0.0101%    0.0684%       75%/yr
RAY            -0.0616%          -    0.0000%          -    0.0616%       67%/yr
STRK           -0.1288%   -0.0675%   -0.1035%   -0.0977%    0.0613%       67%/yr
XPL            -0.0088%   -0.0689%   -0.0419%   -0.0464%    0.0601%       66%/yr
ENA             0.0096%   -0.0470%    0.0008%   -0.0025%    0.0566%       62%/yr  SIGN SPLIT
MNT             0.0096%   -0.0178%          -   -0.0450%    0.0546%       60%/yr  SIGN SPLIT
1000BONK        0.0096%   -0.0419%   -0.0433%    0.0100%    0.0533%       58%/yr  SIGN SPLIT
NET             0.0032%          -    0.0000%   -0.0499%    0.0531%       58%/yr  SIGN SPLIT
TTWO            0.0032%          -    0.0000%    0.0508%    0.0508%       56%/yr
CHIP           -0.0496%   -0.0170%   -0.0013%   -0.0093%    0.0483%       53%/yr

75 symbols where one venue pays longs while another pays shorts:
  WEN, BOT, SAMSUNG, CAP, ALGO, AVNT, UNITREE, S, AAVE, EIGEN, ENA, MNT, 1000BONK, NET, XCU, GMX, ARC, NIGHT, ZEC, TRX, VIRTUAL, XMR, OP, ADA, CASHCAT, INJ, TRUMP, TAO, DIA, HYPE, BIRB, MORPHO, XLM, ARB, STABLE, BERA, GRAM, SOL, SEI, ETHFI
```

## Builder-deployed markets
```
hl:xyz        154 mkts  OI $ 3,905,475,236  24h $ 3,601,676,215
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          28 mkts  OI $    76,110,397  24h $    50,749,756
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $     9,567,982  24h $     3,736,290
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $       226,119  24h $       119,494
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

  SOFR      3.91%  2026-12-09     +0bp   Secured Overnight Financing Rate (what a desk funds at)
  DFF       3.89%  2026-12-09     +0bp   Effective fed funds
  IORB      4.15%  2026-12-11     +0bp   Interest on reserve balances
  DGS3MO    4.38%  2026-12-09     +1bp   3-month Treasury
  DGS10     4.92%  2026-12-09     -9bp   10-year Treasury
```

## Carry: funding vs borrow
```
PERP FUNDING (annualized from 8h feed) vs ONCHAIN BORROW

asset        lighter  hyperliq   binance     bybit  aave brw  aave sup
----------------------------------------------------------------------
BTC             3.5%      7.0%      6.9%      7.0%     0.00%     0.00%
ETH             3.5%     10.9%      1.2%     -1.5%     0.00%     0.00%
SOL             7.0%     -6.2%     -0.5%    -17.2%         -         -
ENA            10.5%    -51.5%      0.9%     -2.7%         -         -
HYPE          -14.0%     10.9%    -16.0%    -11.4%         -         -
LINK           -8.8%      0.2%      7.7%     -2.5%     0.00%     0.00%
AVAX           -3.5%    -14.1%      0.3%     -5.3%         -         -
DOGE            8.8%      1.6%      6.9%    -11.1%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   USDT     borrow  2.72%  supply  1.34%
  aave   RLUSD    borrow  2.96%  supply  1.37%
  aave   GHO      borrow  2.99%  supply  1.58%
  aave   GHO      borrow  3.81%  supply  2.87%
  aave   USDC     borrow  3.91%  supply  2.75%
  aave   RLUSD    borrow  3.98%  supply  3.36%
  aave   USDT     borrow  4.23%  supply  2.85%
  morpho    cbBTC/USDC    borrow  3.46%  lltv 0.86  $236,108,708
  morpho     WETH/USDC    borrow  0.00%  lltv 0.92  $101,973,186
  morpho   wstETH/USDT    borrow  3.41%  lltv 0.86  $101,492,786
  morpho     kBTC/PYUSD   borrow  4.20%  lltv 0.86  $97,923,316
  morpho    PRIME/PYUSD   borrow  5.38%  lltv 0.86  $86,125,654
  morpho     WBTC/USDC    borrow  3.46%  lltv 0.86  $77,458,955

OFFCHAIN BENCHMARK: SOFR 3.91% (2026-12-09)
  BTC perp funding 3.50% vs SOFR 3.91%: spread -0.41pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 344 markets, 190 with volume today
  xyz:SP500        OI $  494,232,635  funding      5.5%/yr
  xyz:ANT          OI $  425,535,529  funding      2.3%/yr
  xyz:NVDA         OI $  419,241,897  funding     10.4%/yr
  xyz:XYZ100       OI $  343,625,164  funding      0.9%/yr
  xyz:GOLD         OI $  221,442,040  funding      2.8%/yr
  xyz:GOOGL        OI $  214,159,424  funding     11.1%/yr
  xyz:SKHX         OI $  158,706,867  funding     60.0%/yr
  xyz:BRENTOIL     OI $  133,231,808  funding    -68.2%/yr
  xyz:MU           OI $  127,595,243  funding      5.5%/yr
  xyz:AAPL         OI $  118,816,850  funding     -9.7%/yr
```
