# 2026-12-05

## Market list changes
```
2026-12-04.json -> 2026-12-05.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: no change (27 markets)
hl:km: no change (23 markets)
hl:mkts: no change (24 markets)
hl:para: no change (41 markets)
hl:vntl: no change (15 markets)
hl:xyz: 152 -> 153
  NEW     (1): xyz:APP

hyperliquid: no change (235 markets)
lighter: no change (235 markets)
variational: no change (600 markets)
```

## Funding dispersion
```
207 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
EVAA            1.7136%          -    1.4465%    2.4660%    1.0194%     1116%/yr
MSTR           -0.4216%   -0.4976%    0.0000%    0.1772%    0.6748%      739%/yr  SIGN SPLIT
CRCL           -0.4176%   -0.4400%    0.0000%    0.2319%    0.6719%      736%/yr  SIGN SPLIT
COIN           -0.2560%   -0.2894%    0.0000%    0.1799%    0.4693%      514%/yr  SIGN SPLIT
XTEN            0.0096%    0.3342%          -          -    0.3246%      355%/yr
BMNR            0.0032%          -    0.0000%    0.3119%    0.3119%      341%/yr
SNDK           -0.1984%   -0.2238%    0.0000%    0.0491%    0.2729%      299%/yr  SIGN SPLIT
SOXL           -0.1848%          -    0.0000%    0.0822%    0.2670%      292%/yr  SIGN SPLIT
HOOD           -0.1016%   -0.1458%    0.0000%    0.1141%    0.2600%      285%/yr  SIGN SPLIT
AZTEC          -0.2080%   -0.1780%    0.0100%    0.0100%    0.2180%      239%/yr  SIGN SPLIT
NBIS           -0.2128%          -    0.0000%    0.0000%    0.2128%      233%/yr
STABLE         -0.1488%   -0.1902%    0.0100%   -0.0471%    0.2002%      219%/yr  SIGN SPLIT
CRWV           -0.0848%          -    0.0000%    0.1146%    0.1994%      218%/yr  SIGN SPLIT
KORU           -0.0176%          -    0.0072%    0.1791%    0.1967%      215%/yr  SIGN SPLIT
WLFI           -0.4072%   -0.4561%   -0.2786%   -0.2709%    0.1852%      203%/yr
AAOI           -0.0696%          -    0.0000%    0.1121%    0.1817%      199%/yr  SIGN SPLIT
TQQQ           -0.0808%          -    0.0000%    0.0842%    0.1650%      181%/yr  SIGN SPLIT
SKHY           -0.0736%          -    0.0000%    0.0853%    0.1589%      174%/yr  SIGN SPLIT
RIVER          -0.2440%          -   -0.0960%   -0.1673%    0.1480%      162%/yr
IREN            0.0032%          -    0.0000%    0.1470%    0.1470%      161%/yr
NIGHT          -0.1336%          -    0.0100%    0.0093%    0.1436%      157%/yr  SIGN SPLIT
SOXS            0.1336%          -    0.0000%   -0.0078%    0.1414%      155%/yr  SIGN SPLIT
CBRS           -0.0584%          -    0.0000%    0.0809%    0.1393%      152%/yr  SIGN SPLIT
SAMSUNG               -   -0.0759%    0.0000%    0.0625%    0.1383%      151%/yr  SIGN SPLIT
ROBO           -0.1224%          -    0.0100%   -0.0137%    0.1324%      145%/yr  SIGN SPLIT

83 symbols where one venue pays longs while another pays shorts:
  MSTR, CRCL, COIN, SNDK, SOXL, HOOD, AZTEC, STABLE, CRWV, KORU, AAOI, TQQQ, SKHY, NIGHT, SOXS, CBRS, SAMSUNG, ROBO, SKHYNIX, STRK, MNT, 1000PEPE, CC, INTC, POPCAT, GRAM, MU, DRAM, 1000BONK, WLD, SPX, MET, PLTR, INJ, MORPHO, MRVL, APT, XPL, PRL, NVDA
```

## Builder-deployed markets
```
hl:xyz        153 mkts  OI $ 3,859,477,393  24h $ 2,040,832,033
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          27 mkts  OI $    81,597,519  24h $    50,790,820
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $    11,356,908  24h $     8,004,966
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $       306,335  24h $     1,395,978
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

total 342 builder markets across 10 dexs
```

## Offchain reference rates (FRED)
```
OFFCHAIN REFERENCE RATES (FRED)

  SOFR      3.93%  2026-12-03     -6bp   Secured Overnight Financing Rate (what a desk funds at)
  DFF       3.89%  2026-12-03     +0bp   Effective fed funds
  IORB      3.90%  2026-12-07     +0bp   Interest on reserve balances
  DGS3MO    4.34%  2026-12-03     +1bp   3-month Treasury
  DGS10     5.08%  2026-12-03     +1bp   10-year Treasury
```

## Carry: funding vs borrow
```
PERP FUNDING (annualized from 8h feed) vs ONCHAIN BORROW

asset        lighter  hyperliq   binance     bybit  aave brw  aave sup
----------------------------------------------------------------------
BTC            10.5%     10.9%     10.0%      5.6%     0.00%     0.00%
ETH            10.5%     10.9%      5.4%      7.6%     0.00%     0.00%
SOL            10.5%     10.9%      8.5%     10.9%         -         -
ENA            10.5%     10.9%      4.8%     10.4%         -         -
HYPE           10.5%     24.6%     10.9%     10.9%         -         -
LINK           -2.6%      8.8%     10.9%     10.9%     0.00%     0.00%
AVAX           10.5%     -5.3%      5.7%     -9.7%         -         -
DOGE           10.5%    -12.3%      0.0%      0.0%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   USDT     borrow  2.71%  supply  1.34%
  aave   USDT     borrow  2.81%  supply  1.26%
  aave   GHO      borrow  2.99%  supply  1.58%
  aave   GHO      borrow  3.29%  supply  2.14%
  aave   USDT     borrow  3.59%  supply  2.22%
  aave   RLUSD    borrow  3.66%  supply  2.09%
  aave   USDC     borrow  3.91%  supply  2.75%
  morpho    cbBTC/USDC    borrow  3.14%  lltv 0.86  $196,951,667
  morpho    PRIME/PYUSD   borrow  9.34%  lltv 0.86  $120,277,199
  morpho PT-reUSD-10DEC2026/USDC    borrow 11.36%  lltv 0.92  $113,627,182
  morpho   wstETH/USDT    borrow  3.38%  lltv 0.86  $105,515,919
  morpho     WETH/USDC    borrow  0.00%  lltv 0.92  $101,979,217
  morpho     WBTC/USDC    borrow  3.07%  lltv 0.86  $100,624,411

OFFCHAIN BENCHMARK: SOFR 3.93% (2026-12-03)
  BTC perp funding 10.51% vs SOFR 3.93%: spread +6.58pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 342 markets, 185 with volume today
  xyz:SP500        OI $  473,946,693  funding    -18.2%/yr
  xyz:ANT          OI $  467,974,001  funding    -24.9%/yr
  xyz:XYZ100       OI $  341,969,413  funding    -23.6%/yr
  xyz:NVDA         OI $  278,058,403  funding    -51.3%/yr
  xyz:GOLD         OI $  234,051,743  funding      5.5%/yr
  xyz:GOOGL        OI $  194,098,549  funding     -8.6%/yr
  xyz:SKHX         OI $  165,841,125  funding    -72.6%/yr
  xyz:MU           OI $  163,107,435  funding    -82.6%/yr
  xyz:CL           OI $  122,390,172  funding    -14.0%/yr
  xyz:BRENTOIL     OI $  122,266,668  funding      2.4%/yr
```
