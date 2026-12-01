# 2026-12-01

## Market list changes
```
2026-11-29.json -> 2026-12-01.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: no change (27 markets)
hl:km: no change (23 markets)
hl:mkts: no change (24 markets)
hl:para: no change (41 markets)
hl:vntl: no change (15 markets)
hl:xyz: no change (150 markets)
hyperliquid: no change (235 markets)
lighter: 235 -> 234
  NEW     (1): INJ
  REMOVED (2): EDGE, WHEAT

variational: 595 -> 596
  NEW     (1): SNPS

```

## Funding dispersion
```
205 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
BOT            -0.0112%          -    0.1068%   -0.7639%    0.8707%      953%/yr  SIGN SPLIT
FOLKS          -0.5704%          -    0.1735%    0.0105%    0.7439%      815%/yr  SIGN SPLIT
PRL             0.5912%          -    0.0100%    0.0100%    0.5812%      636%/yr
WLFI           -0.6336%   -0.6424%   -0.4956%   -0.9829%    0.4873%      534%/yr
CASHCAT        -0.0256%   -0.0039%          -   -0.4475%    0.4435%      486%/yr
SKHYNIX               -   -0.0883%    0.1438%   -0.1032%    0.2469%      270%/yr  SIGN SPLIT
MINIMAX         0.0640%          -    0.0193%    0.1875%    0.1681%      184%/yr
BB              0.0032%          -    0.0100%   -0.1204%    0.1304%      143%/yr  SIGN SPLIT
0G              0.0096%    0.0100%    0.0100%   -0.1165%    0.1265%      139%/yr  SIGN SPLIT
ZORA           -0.2216%   -0.1899%   -0.2311%   -0.1066%    0.1245%      136%/yr
WIF             0.0096%    0.0100%    0.0100%   -0.1101%    0.1201%      132%/yr  SIGN SPLIT
CC              0.0008%   -0.0506%   -0.0408%   -0.1009%    0.1017%      111%/yr  SIGN SPLIT
IREN            0.0952%          -    0.0090%    0.0000%    0.0952%      104%/yr
ZHIPU          -0.0912%          -    0.0000%   -0.0880%    0.0912%      100%/yr
AXTI                  -          -    0.0448%    0.1328%    0.0880%       96%/yr
XTEN            0.0944%    0.0100%          -          -    0.0844%       92%/yr
AAOI            0.0032%          -    0.0080%    0.0869%    0.0837%       92%/yr
SKY            -0.0544%   -0.0441%   -0.0009%   -0.0743%    0.0734%       80%/yr
HYUNDAI               -    0.0717%    0.0000%    0.0000%    0.0717%       79%/yr
UNITREE         0.0008%          -    0.0000%    0.0691%    0.0691%       76%/yr
TRX            -0.0592%   -0.0657%   -0.0353%   -0.0981%    0.0628%       69%/yr
GRAM            0.0096%   -0.0027%   -0.0089%   -0.0514%    0.0610%       67%/yr  SIGN SPLIT
BMNR            0.0032%          -    0.0592%    0.0000%    0.0592%       65%/yr
PONS            0.0528%    0.0100%    0.0650%    0.0100%    0.0550%       60%/yr
POPCAT          0.0096%    0.0100%    0.0642%    0.0100%    0.0546%       60%/yr

47 symbols where one venue pays longs while another pays shorts:
  BOT, FOLKS, SKHYNIX, BB, 0G, WIF, CC, GRAM, TRUMP, ROBO, 2Z, TIA, S, EIGEN, PYTH, VIRTUAL, UNI, 1000SHIB, BCH, DATA, AVNT, ENA, CRO, POL, ICP, BERA, LTC, APT, MEGA, NATGAS, DOT, AVAX, JUP, KAITO, INJ, AXS, 1000BONK, BNB, STRK, SPCX
```

## Builder-deployed markets
```
hl:xyz        150 mkts  OI $ 4,219,995,181  24h $ 4,344,016,431
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          27 mkts  OI $   115,881,364  24h $    75,613,682
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $    13,166,757  24h $     5,434,797
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $       130,378  24h $       100,872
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

  SOFR      3.98%  2026-11-27     +3bp   Secured Overnight Financing Rate (what a desk funds at)
  DFF       3.88%  2026-11-27     +0bp   Effective fed funds
  IORB      3.90%  2026-12-01     +0bp   Interest on reserve balances
  DGS3MO    4.35%  2026-11-27     +1bp   3-month Treasury
  DGS10     4.94%  2026-11-27     +9bp   10-year Treasury
```

## Carry: funding vs borrow
```
PERP FUNDING (annualized from 8h feed) vs ONCHAIN BORROW

asset        lighter  hyperliq   binance     bybit  aave brw  aave sup
----------------------------------------------------------------------
BTC            10.5%      5.5%      9.7%      6.3%     0.00%     0.00%
ETH            10.5%     10.9%      8.8%     10.9%     0.00%     0.00%
SOL            10.5%     10.9%     10.9%     10.9%         -         -
ENA            10.5%     10.9%     10.9%    -18.2%         -         -
HYPE           10.5%     10.9%     10.9%     10.9%         -         -
LINK            7.0%     10.9%     10.9%      4.8%     0.00%     0.00%
AVAX           10.5%     10.9%      6.4%      0.5%         -         -
DOGE           10.5%     10.9%      7.0%      7.7%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   GHO      borrow  2.99%  supply  1.58%
  aave   RLUSD    borrow  3.66%  supply  2.09%
  aave   RLUSD    borrow  3.85%  supply  3.15%
  aave   USDC     borrow  3.90%  supply  2.73%
  aave   GHO      borrow  3.98%  supply  3.14%
  aave   USDC     borrow  4.26%  supply  3.26%
  aave   USDC     borrow  4.79%  supply  3.65%
  morpho    cbBTC/USDC    borrow  4.01%  lltv 0.86  $208,003,844
  morpho     kBTC/RLUSD   borrow  3.30%  lltv 0.86  $157,575,208
  morpho PT-reUSD-10DEC2026/USDC    borrow  7.85%  lltv 0.92  $134,544,277
  morpho    PRIME/PYUSD   borrow  6.03%  lltv 0.86  $133,571,268
  morpho     kBTC/PYUSD   borrow  4.20%  lltv 0.86  $119,377,871
  morpho     WBTC/USDC    borrow  4.01%  lltv 0.86  $117,309,542

OFFCHAIN BENCHMARK: SOFR 3.98% (2026-11-27)
  BTC perp funding 10.51% vs SOFR 3.98%: spread +6.53pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 339 markets, 179 with volume today
  xyz:SP500        OI $  500,003,157  funding      0.6%/yr
  xyz:ANT          OI $  379,190,981  funding    -33.7%/yr
  xyz:NVDA         OI $  342,335,553  funding      5.5%/yr
  xyz:XYZ100       OI $  326,043,322  funding      5.5%/yr
  xyz:SKHX         OI $  258,860,276  funding    -96.4%/yr
  xyz:GOLD         OI $  252,285,152  funding      5.5%/yr
  xyz:GOOGL        OI $  234,445,205  funding     20.7%/yr
  xyz:MU           OI $  168,466,918  funding      5.7%/yr
  xyz:SILVER       OI $  141,004,831  funding     20.0%/yr
  xyz:CL           OI $  128,754,353  funding      5.5%/yr
```
