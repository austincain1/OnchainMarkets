# 2026-12-03

## Market list changes
```
2026-12-02.json -> 2026-12-03.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: no change (27 markets)
hl:km: no change (23 markets)
hl:mkts: no change (24 markets)
hl:para: no change (41 markets)
hl:vntl: no change (15 markets)
hl:xyz: no change (151 markets)
hyperliquid: no change (235 markets)
lighter: no change (235 markets)
variational: 597 -> 599
  NEW     (2): OKLO, STM

```

## Funding dispersion
```
205 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
DRV             0.2360%          -          -    0.5096%    0.2736%      300%/yr
STONK           0.4032%          -          -    0.1449%    0.2583%      283%/yr
SKHYNIX               -    0.1467%    0.0000%   -0.0695%    0.2162%      237%/yr  SIGN SPLIT
BOT             0.0032%          -   -0.1571%   -0.0028%    0.1603%      176%/yr  SIGN SPLIT
WLFI           -0.2216%   -0.1913%   -0.1904%   -0.0747%    0.1469%      161%/yr
SAMSUNG               -    0.1025%    0.0000%   -0.0409%    0.1433%      157%/yr  SIGN SPLIT
ZHIPU           0.0320%          -    0.0000%   -0.0954%    0.1274%      140%/yr  SIGN SPLIT
MINIMAX         0.1272%          -    0.0001%    0.0000%    0.1272%      139%/yr
HYUNDAI               -    0.0196%    0.0000%   -0.0838%    0.1034%      113%/yr  SIGN SPLIT
1000BONK       -0.0040%   -0.1067%   -0.0645%   -0.0143%    0.1027%      112%/yr
ARC             0.0528%          -    0.0100%    0.1074%    0.0974%      107%/yr
CC             -0.0184%   -0.0976%   -0.0070%   -0.0768%    0.0907%       99%/yr
XMR             0.0096%    0.0175%    0.0993%    0.0882%    0.0897%       98%/yr
LIT             0.0096%    0.0091%    0.0029%   -0.0795%    0.0891%       98%/yr  SIGN SPLIT
WEN            -0.0080%          -    0.0796%          -    0.0876%       96%/yr  SIGN SPLIT
SOL            -0.0816%    0.0042%   -0.0207%   -0.0039%    0.0858%       94%/yr  SIGN SPLIT
EIGEN          -0.0256%   -0.0813%   -0.0062%    0.0039%    0.0852%       93%/yr  SIGN SPLIT
CASHCAT         0.0096%    0.0100%          -   -0.0719%    0.0819%       90%/yr  SIGN SPLIT
ZK             -0.0584%    0.0100%   -0.0138%   -0.0127%    0.0684%       75%/yr  SIGN SPLIT
CBRS            0.0032%          -   -0.0643%   -0.0330%    0.0675%       74%/yr  SIGN SPLIT
RIVER          -0.0128%          -    0.0528%    0.0237%    0.0656%       72%/yr  SIGN SPLIT
PIPPIN                -          -    0.0249%    0.0864%    0.0616%       67%/yr
1000PEPE        0.0088%   -0.0207%   -0.0507%    0.0042%    0.0595%       65%/yr  SIGN SPLIT
TTWO            0.0032%          -   -0.0514%   -0.0231%    0.0546%       60%/yr  SIGN SPLIT
BERA            0.0016%    0.0100%   -0.0437%   -0.0392%    0.0537%       59%/yr  SIGN SPLIT

62 symbols where one venue pays longs while another pays shorts:
  SKHYNIX, BOT, SAMSUNG, ZHIPU, HYUNDAI, LIT, WEN, SOL, EIGEN, CASHCAT, ZK, CBRS, RIVER, 1000PEPE, TTWO, BERA, XPD, FIL, S, VIRTUAL, JUP, ZORA, AERO, ASTER, XLM, CXMT, ADA, GEV, TIA, ROBO, UNI, ICP, LTC, QQQ, STRK, HBAR, NATGAS, APT, ENA, PENGU
```

## Builder-deployed markets
```
hl:xyz        151 mkts  OI $ 4,171,580,640  24h $ 4,420,840,811
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          27 mkts  OI $    85,012,818  24h $   104,783,698
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $    12,228,984  24h $    10,285,660
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $       404,984  24h $     1,071,398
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

total 340 builder markets across 10 dexs
```

## Offchain reference rates (FRED)
```
OFFCHAIN REFERENCE RATES (FRED)

  SOFR      3.99%  2026-12-02     -3bp   Secured Overnight Financing Rate (what a desk funds at)
  DFF       3.89%  2026-12-01     +0bp   Effective fed funds
  IORB      3.90%  2026-12-03     +0bp   Interest on reserve balances
  DGS3MO    4.32%  2026-12-01     +0bp   3-month Treasury
  DGS10     5.06%  2026-12-01    +13bp   10-year Treasury
```

## Carry: funding vs borrow
```
PERP FUNDING (annualized from 8h feed) vs ONCHAIN BORROW

asset        lighter  hyperliq   binance     bybit  aave brw  aave sup
----------------------------------------------------------------------
BTC            10.5%     10.9%     -2.9%      0.7%     0.00%     0.00%
ETH             6.1%     10.9%      2.5%      3.5%     0.00%     0.00%
SOL           -89.4%      4.6%    -22.9%     -4.4%         -         -
ENA            10.5%    -11.5%     -4.4%     -1.7%         -         -
HYPE           10.5%     53.5%      5.1%     10.9%         -         -
LINK           10.5%     10.9%     10.9%     10.9%     0.00%     0.00%
AVAX           -4.4%     -3.0%    -19.5%     -0.3%         -         -
DOGE           10.5%     -1.1%      9.7%      9.0%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   GHO      borrow  2.99%  supply  1.58%
  aave   USDT     borrow  3.64%  supply  2.38%
  aave   RLUSD    borrow  3.66%  supply  2.09%
  aave   GHO      borrow  3.77%  supply  2.82%
  aave   USDT     borrow  3.89%  supply  2.41%
  aave   USDC     borrow  3.93%  supply  2.77%
  aave   RLUSD    borrow  4.06%  supply  3.52%
  morpho    cbBTC/USDC    borrow  4.07%  lltv 0.86  $171,366,374
  morpho    PRIME/PYUSD   borrow  6.01%  lltv 0.86  $141,967,169
  morpho PT-reUSD-10DEC2026/USDC    borrow 17.06%  lltv 0.92  $117,456,705
  morpho   wstETH/USDT    borrow  3.41%  lltv 0.86  $116,455,851
  morpho     WBTC/USDC    borrow  3.77%  lltv 0.86  $116,421,851
  morpho     WETH/USDC    borrow  0.00%  lltv 0.92  $101,951,319

OFFCHAIN BENCHMARK: SOFR 3.99% (2026-12-02)
  BTC perp funding 10.51% vs SOFR 3.99%: spread +6.52pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 340 markets, 182 with volume today
  xyz:SP500        OI $  512,198,273  funding      0.7%/yr
  xyz:ANT          OI $  449,970,432  funding     -8.5%/yr
  xyz:XYZ100       OI $  367,469,473  funding     -8.8%/yr
  xyz:NVDA         OI $  295,889,999  funding      5.5%/yr
  xyz:GOLD         OI $  292,536,297  funding      7.5%/yr
  xyz:GOOGL        OI $  221,057,629  funding      5.5%/yr
  xyz:MU           OI $  172,087,452  funding      9.0%/yr
  xyz:SKHX         OI $  171,150,539  funding    158.6%/yr
  xyz:CL           OI $  132,623,611  funding      5.5%/yr
  xyz:SPCX         OI $  131,130,716  funding      5.5%/yr
```
