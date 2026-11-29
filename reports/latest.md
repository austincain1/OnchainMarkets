# 2026-11-29

## Market list changes
```
2026-11-28.json -> 2026-11-29.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: 26 -> 27
  NEW     (1): io:GOLD

hl:km: no change (23 markets)
hl:mkts: no change (24 markets)
hl:para: no change (41 markets)
hl:vntl: no change (15 markets)
hl:xyz: no change (150 markets)
hyperliquid: no change (235 markets)
lighter: no change (235 markets)
variational: no change (595 markets)
```

## Funding dispersion
```
205 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
KORU            0.2432%          -    0.1188%    0.0061%    0.2371%      260%/yr
WLFI           -0.3960%   -0.4256%   -0.2256%   -0.2560%    0.2000%      219%/yr
ROBO           -0.1272%          -   -0.0491%   -0.2453%    0.1962%      215%/yr
BMNR            0.0032%          -    0.0502%    0.1868%    0.1836%      201%/yr
1000FLOKI      -0.1192%    0.0100%   -0.0274%    0.0010%    0.1292%      141%/yr  SIGN SPLIT
MSTR            0.0280%    0.0628%    0.0865%    0.1489%    0.1209%      132%/yr
AZTEC          -0.0888%    0.0100%    0.0100%    0.0100%    0.0988%      108%/yr  SIGN SPLIT
AAOI            0.0032%          -    0.0081%    0.0947%    0.0915%      100%/yr
FOLKS           0.0096%          -    0.0894%    0.0100%    0.0798%       87%/yr
SKY             0.0096%   -0.0698%    0.0100%    0.0100%    0.0798%       87%/yr  SIGN SPLIT
IREN            0.0104%          -    0.0218%    0.0886%    0.0782%       86%/yr
SKHY           -0.0112%          -    0.0181%    0.0657%    0.0769%       84%/yr  SIGN SPLIT
MINIMAX         0.1360%          -    0.0592%    0.1320%    0.0768%       84%/yr
CXMT            0.0032%          -    0.0414%    0.0778%    0.0746%       82%/yr
TRUMP          -0.0552%   -0.1255%   -0.0570%   -0.0527%    0.0728%       80%/yr
XMR             0.0600%   -0.0114%    0.0181%    0.0100%    0.0714%       78%/yr  SIGN SPLIT
SOXS                  -          -   -0.0750%   -0.0060%    0.0690%       76%/yr
SOXL            0.0032%          -    0.0717%    0.0288%    0.0685%       75%/yr
CC             -0.0288%   -0.0968%   -0.0538%   -0.0795%    0.0680%       75%/yr
2Z             -0.0512%    0.0100%    0.0100%    0.0060%    0.0612%       67%/yr  SIGN SPLIT
1000BONK        0.0096%   -0.0110%   -0.0455%   -0.0181%    0.0551%       60%/yr  SIGN SPLIT
HOOD            0.0120%    0.0341%    0.0168%    0.0664%    0.0544%       60%/yr
ZHIPU           0.0032%          -    0.0149%    0.0544%    0.0512%       56%/yr
CRCL            0.0400%    0.0647%    0.0567%    0.0905%    0.0505%       55%/yr
BRENTOIL        0.0400%    0.0493%    0.0000%          -    0.0493%       54%/yr

46 symbols where one venue pays longs while another pays shorts:
  1000FLOKI, AZTEC, SKY, SKHY, XMR, 2Z, 1000BONK, MORPHO, EIGEN, WLD, AERO, ZORA, DOT, DASH, ARB, 1000PEPE, SEI, ONDO, XLM, BERA, OP, BCH, APT, WIF, PUMP, DYDX, NMR, ZK, S, TRX, TIA, SKHYNIX, CRV, PYTH, CRO, TAO, ADA, AVAX, DOGE, JUP
```

## Builder-deployed markets
```
hl:xyz        150 mkts  OI $ 4,232,992,182  24h $   718,975,295
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          27 mkts  OI $   108,454,227  24h $    18,099,486
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $    13,516,378  24h $     1,630,894
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $       142,246  24h $       136,753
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

total 339 builder markets across 10 dexs
```

## Offchain reference rates (FRED)
```
OFFCHAIN REFERENCE RATES (FRED)

  SOFR      3.95%  2026-11-25     +1bp   Secured Overnight Financing Rate (what a desk funds at)
  DFF       3.88%  2026-11-26     +0bp   Effective fed funds
  IORB      3.90%  2026-11-30     +0bp   Interest on reserve balances
  DGS3MO    4.34%  2026-11-25     -2bp   3-month Treasury
  DGS10     4.85%  2026-11-25     -6bp   10-year Treasury
```

## Carry: funding vs borrow
```
PERP FUNDING (annualized from 8h feed) vs ONCHAIN BORROW

asset        lighter  hyperliq   binance     bybit  aave brw  aave sup
----------------------------------------------------------------------
BTC            10.5%     10.9%      8.2%      8.6%     0.00%     0.00%
ETH             0.0%     10.9%      2.8%      6.9%     0.00%     0.00%
SOL            10.5%      7.4%     10.9%     10.9%         -         -
ENA            10.5%     10.9%      2.4%      5.4%         -         -
HYPE           -1.8%     10.9%     10.9%      9.1%         -         -
LINK            6.1%     10.9%      6.6%      6.0%     0.00%     0.00%
AVAX           10.5%     -2.7%     -5.6%      9.1%         -         -
DOGE           10.5%      1.8%      6.6%     -3.4%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   GHO      borrow  2.99%  supply  1.58%
  aave   RLUSD    borrow  3.61%  supply  2.03%
  aave   RLUSD    borrow  3.70%  supply  2.93%
  aave   USDC     borrow  3.90%  supply  2.73%
  aave   GHO      borrow  4.03%  supply  3.22%
  aave   USDC     borrow  4.26%  supply  3.25%
  aave   USDC     borrow  4.86%  supply  3.75%
  morpho    cbBTC/USDC    borrow  3.87%  lltv 0.86  $214,599,738
  morpho     kBTC/RLUSD   borrow  3.30%  lltv 0.86  $158,136,134
  morpho PT-reUSD-10DEC2026/USDC    borrow  8.07%  lltv 0.92  $134,366,871
  morpho    PRIME/PYUSD   borrow  6.00%  lltv 0.86  $128,587,784
  morpho     WBTC/USDC    borrow  3.87%  lltv 0.86  $123,783,800
  morpho     kBTC/PYUSD   borrow  4.20%  lltv 0.86  $119,354,971

OFFCHAIN BENCHMARK: SOFR 3.95% (2026-11-25)
  BTC perp funding 10.51% vs SOFR 3.95%: spread +6.56pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 339 markets, 178 with volume today
  xyz:SP500        OI $  450,687,742  funding      5.5%/yr
  xyz:XYZ100       OI $  379,902,532  funding      5.5%/yr
  xyz:NVDA         OI $  371,279,808  funding     53.2%/yr
  xyz:ANT          OI $  267,492,189  funding     66.9%/yr
  xyz:GOLD         OI $  263,592,767  funding     16.6%/yr
  xyz:SKHX         OI $  256,996,530  funding     -8.2%/yr
  xyz:GOOGL        OI $  202,670,257  funding      5.5%/yr
  xyz:MU           OI $  162,213,906  funding      5.5%/yr
  xyz:SKHY         OI $  153,411,031  funding    -39.8%/yr
  xyz:SILVER       OI $  140,554,914  funding      5.5%/yr
```
