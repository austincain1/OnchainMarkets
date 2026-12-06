# 2026-12-06

## Market list changes
```
2026-12-05.json -> 2026-12-06.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: no change (27 markets)
hl:km: no change (23 markets)
hl:mkts: no change (24 markets)
hl:para: no change (41 markets)
hl:vntl: no change (15 markets)
hl:xyz: no change (153 markets)
hyperliquid: no change (235 markets)
lighter: no change (235 markets)
variational: no change (600 markets)
```

## Funding dispersion
```
207 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
KORU            1.5912%          -    0.0537%    0.1676%    1.5375%     1684%/yr
EVAA            0.1112%          -    0.3823%    0.0552%    0.3271%      358%/yr
STABLE         -0.4144%   -0.3134%   -0.1329%   -0.2035%    0.2815%      308%/yr
SNDK            0.0904%    0.1141%    0.0528%    0.2984%    0.2456%      269%/yr
CBRS            0.2520%          -    0.0382%    0.2759%    0.2377%      260%/yr
SOXL            0.2760%          -    0.0577%    0.2717%    0.2183%      239%/yr
LINEA           0.0096%   -0.1837%    0.0027%    0.0059%    0.1933%      212%/yr  SIGN SPLIT
SOXS           -0.2472%          -   -0.0583%   -0.1933%    0.1889%      207%/yr
STONK           0.1904%          -          -    0.0100%    0.1804%      198%/yr
MSTR           -0.0400%   -0.0976%    0.0000%   -0.1712%    0.1712%      188%/yr
IREN            0.0032%          -    0.0000%    0.1702%    0.1702%      186%/yr
CRCL            0.0304%    0.0423%    0.0000%   -0.1262%    0.1685%      184%/yr  SIGN SPLIT
NBIS            0.1304%          -    0.0010%    0.0769%    0.1294%      142%/yr
INTC            0.0936%    0.1287%    0.0000%    0.0712%    0.1287%      141%/yr
ZHIPU           0.1224%          -    0.0000%    0.1270%    0.1270%      139%/yr
AZTEC          -0.1032%   -0.1617%   -0.0843%   -0.0476%    0.1140%      125%/yr
COIN            0.0032%    0.0050%    0.0000%   -0.0965%    0.1015%      111%/yr  SIGN SPLIT
AVNT           -0.0888%   -0.0168%    0.0100%    0.0100%    0.0988%      108%/yr  SIGN SPLIT
NIGHT          -0.0944%          -   -0.0223%    0.0023%    0.0967%      106%/yr  SIGN SPLIT
MET            -0.0096%   -0.1048%   -0.0282%   -0.0349%    0.0952%      104%/yr
UNITREE         0.0032%          -    0.0000%    0.0930%    0.0930%      102%/yr
NVDA            0.1296%    0.1555%    0.0638%    0.0943%    0.0916%      100%/yr
MRVL            0.0616%          -    0.0000%    0.0880%    0.0880%       96%/yr
DRV             0.0096%          -          -   -0.0775%    0.0871%       95%/yr  SIGN SPLIT
GOOGL           0.0728%    0.0860%    0.0000%    0.0000%    0.0860%       94%/yr

72 symbols where one venue pays longs while another pays shorts:
  LINEA, CRCL, COIN, AVNT, NIGHT, DRV, EIGEN, 1000BONK, STRK, 1000PEPE, WIF, PENDLE, GRAM, DYDX, POPCAT, HOOD, ONDO, RIVER, FIL, 1000FLOKI, MNT, BMNR, 0G, XPL, S, CC, SPX, WLD, ICP, BCH, MORPHO, TAO, 2Z, 1000SHIB, ETHFI, JUP, DOT, TRUMP, PUMP, SEI
```

## Builder-deployed markets
```
hl:xyz        153 mkts  OI $ 3,976,122,272  24h $   723,319,618
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          27 mkts  OI $    83,420,744  24h $    25,038,527
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $    11,553,316  24h $     2,056,564
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $       330,078  24h $       236,385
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
BTC            10.5%     10.9%     -6.4%     -3.0%     0.00%     0.00%
ETH            10.5%     -7.3%     -0.5%     -9.9%     0.00%     0.00%
SOL            10.5%      4.9%      6.8%     -5.3%         -         -
ENA            10.5%     10.9%     10.7%      0.5%         -         -
HYPE           10.5%     10.9%     10.9%      2.5%         -         -
LINK          -19.3%    -14.9%     -5.4%     -7.8%     0.00%     0.00%
AVAX           10.5%    -12.2%     -3.5%     10.9%         -         -
DOGE           10.5%      3.5%      5.9%      7.0%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   RLUSD    borrow  1.44%  supply  0.33%
  aave   USDT     borrow  2.71%  supply  1.34%
  aave   GHO      borrow  2.99%  supply  1.58%
  aave   GHO      borrow  3.29%  supply  2.15%
  aave   RLUSD    borrow  3.70%  supply  2.93%
  aave   USDC     borrow  3.91%  supply  2.75%
  aave   USDT     borrow  4.08%  supply  2.65%
  morpho    cbBTC/USDC    borrow  3.03%  lltv 0.86  $195,996,728
  morpho    PRIME/PYUSD   borrow  7.50%  lltv 0.86  $121,653,776
  morpho PT-reUSD-10DEC2026/USDC    borrow  8.77%  lltv 0.92  $115,558,177
  morpho   wstETH/USDT    borrow  3.44%  lltv 0.86  $102,203,281
  morpho     WETH/USDC    borrow  0.00%  lltv 0.92  $101,975,737
  morpho     WBTC/USDC    borrow  3.03%  lltv 0.86  $97,091,143

OFFCHAIN BENCHMARK: SOFR 3.93% (2026-12-03)
  BTC perp funding 10.51% vs SOFR 3.93%: spread +6.58pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 342 markets, 185 with volume today
  xyz:SP500        OI $  493,734,086  funding      5.5%/yr
  xyz:ANT          OI $  468,489,905  funding    -32.4%/yr
  xyz:XYZ100       OI $  350,026,187  funding     18.0%/yr
  xyz:NVDA         OI $  299,515,554  funding    168.5%/yr
  xyz:GOLD         OI $  238,712,647  funding      5.5%/yr
  xyz:GOOGL        OI $  201,973,580  funding     92.7%/yr
  xyz:SKHX         OI $  176,777,026  funding     33.3%/yr
  xyz:MU           OI $  164,694,814  funding     54.4%/yr
  xyz:BRENTOIL     OI $  125,665,754  funding      5.5%/yr
  xyz:CL           OI $  124,802,479  funding      5.5%/yr
```
