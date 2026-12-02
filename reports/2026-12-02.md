# 2026-12-02

## Market list changes
```
2026-12-01.json -> 2026-12-02.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: no change (27 markets)
hl:km: no change (23 markets)
hl:mkts: no change (24 markets)
hl:para: no change (41 markets)
hl:vntl: no change (15 markets)
hl:xyz: 150 -> 151
  NEW     (1): xyz:WULF

hyperliquid: no change (235 markets)
lighter: 234 -> 235
  NEW     (1): SOXS_DELISTED

variational: 596 -> 597
  NEW     (1): BYD

```

## Funding dispersion
```
205 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
BOT            -0.3384%          -   -0.0459%   -0.0177%    0.3207%      351%/yr
UNITREE        -0.0136%          -   -0.2994%   -0.0021%    0.2973%      325%/yr
XMR             0.0096%    0.0100%    0.0819%    0.3014%    0.2918%      319%/yr
WEN             0.2112%          -   -0.0206%          -    0.2318%      254%/yr  SIGN SPLIT
WLFI           -0.1472%   -0.2684%   -0.1791%   -0.1081%    0.1603%      176%/yr
BERA           -0.4352%   -0.4647%   -0.3508%   -0.3223%    0.1424%      156%/yr
HANMI                 -          -   -0.0037%   -0.1244%    0.1207%      132%/yr
SHEIN           0.0464%          -          -   -0.0642%    0.1106%      121%/yr  SIGN SPLIT
STONK          -0.0608%          -          -   -0.1673%    0.1065%      117%/yr
BB              0.0032%          -    0.0100%   -0.0949%    0.1049%      115%/yr  SIGN SPLIT
TRUMP          -0.1760%   -0.1561%   -0.1529%   -0.0764%    0.0996%      109%/yr
CBRS           -0.0856%          -    0.0000%    0.0000%    0.0856%       94%/yr
DRV            -0.0744%          -          -    0.0100%    0.0844%       92%/yr  SIGN SPLIT
DUSK                  -          -    0.0100%    0.0875%    0.0775%       85%/yr
1000PEPE        0.0096%   -0.0632%   -0.0613%   -0.0266%    0.0728%       80%/yr  SIGN SPLIT
JUP            -0.0528%   -0.0216%   -0.0132%    0.0100%    0.0628%       69%/yr  SIGN SPLIT
XIAOMI          0.0032%          -    0.0616%    0.0000%    0.0616%       67%/yr
S              -0.0328%   -0.0482%   -0.0040%    0.0100%    0.0582%       64%/yr  SIGN SPLIT
IREN            0.0528%          -    0.0198%    0.0000%    0.0528%       58%/yr
ARC             0.0624%          -    0.0100%    0.0188%    0.0524%       57%/yr
VIRTUAL        -0.0528%   -0.0093%   -0.0023%   -0.0189%    0.0505%       55%/yr
COIN            0.0504%    0.0274%    0.0092%    0.0000%    0.0504%       55%/yr
ROBO           -0.0160%          -    0.0100%   -0.0368%    0.0468%       51%/yr  SIGN SPLIT
1000BONK        0.0096%    0.0100%   -0.0139%   -0.0347%    0.0447%       49%/yr  SIGN SPLIT
MEGA            0.0096%    0.0100%    0.0100%   -0.0344%    0.0444%       49%/yr  SIGN SPLIT

63 symbols where one venue pays longs while another pays shorts:
  WEN, SHEIN, BB, DRV, 1000PEPE, JUP, S, ROBO, 1000BONK, MEGA, TIA, APT, CC, RIVER, SKY, PAXG, VVV, AERO, LINEA, CRCL, HYPE, LIT, MON, TSM, STRK, INJ, PLTR, ZEC, ASTER, TAO, 1000SHIB, DASH, CHIP, SUI, SEI, AVNT, XLM, GMX, DYDX, EIGEN
```

## Builder-deployed markets
```
hl:xyz        151 mkts  OI $ 4,147,792,420  24h $ 3,983,747,930
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          27 mkts  OI $   113,859,029  24h $    79,718,335
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $    12,588,653  24h $     5,259,036
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $        85,849  24h $       193,219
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

  SOFR      4.03%  2026-11-30     +5bp   Secured Overnight Financing Rate (what a desk funds at)
  DFF       3.89%  2026-11-30     +1bp   Effective fed funds
  IORB      3.90%  2026-12-02     +0bp   Interest on reserve balances
  DGS3MO    4.32%  2026-11-30     -3bp   3-month Treasury
  DGS10     4.93%  2026-11-30     -1bp   10-year Treasury
```

## Carry: funding vs borrow
```
PERP FUNDING (annualized from 8h feed) vs ONCHAIN BORROW

asset        lighter  hyperliq   binance     bybit  aave brw  aave sup
----------------------------------------------------------------------
BTC             5.3%     10.9%      3.7%      6.5%     0.00%     0.00%
ETH             5.3%     -3.3%      8.0%      8.2%     0.00%     0.00%
SOL            10.5%     10.9%      0.8%     10.9%         -         -
ENA            10.5%      8.1%      4.2%      4.7%         -         -
HYPE            6.1%     10.9%     -3.3%    -23.0%         -         -
LINK            8.8%     -6.6%      3.5%      3.2%     0.00%     0.00%
AVAX           -9.6%     -6.6%     -6.7%    -14.6%         -         -
DOGE           10.5%      3.5%      4.7%     -1.7%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   GHO      borrow  2.99%  supply  1.58%
  aave   RLUSD    borrow  3.66%  supply  2.09%
  aave   USDC     borrow  3.92%  supply  2.76%
  aave   GHO      borrow  3.93%  supply  3.06%
  aave   RLUSD    borrow  4.06%  supply  3.51%
  aave   USDC     borrow  4.07%  supply  2.63%
  aave   USDC     borrow  4.35%  supply  3.40%
  morpho    cbBTC/USDC    borrow  4.06%  lltv 0.86  $204,940,866
  morpho     kBTC/RLUSD   borrow  3.30%  lltv 0.86  $157,474,001
  morpho    PRIME/PYUSD   borrow  6.07%  lltv 0.86  $137,620,037
  morpho     kBTC/PYUSD   borrow  4.20%  lltv 0.86  $136,653,405
  morpho PT-reUSD-10DEC2026/USDC    borrow  8.34%  lltv 0.92  $131,305,085
  morpho   wstETH/USDT    borrow  3.43%  lltv 0.86  $119,536,604

OFFCHAIN BENCHMARK: SOFR 4.03% (2026-11-30)
  BTC perp funding 5.26% vs SOFR 4.03%: spread +1.23pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 340 markets, 180 with volume today
  xyz:SP500        OI $  481,122,714  funding      0.7%/yr
  xyz:ANT          OI $  415,932,084  funding    -24.5%/yr
  xyz:NVDA         OI $  355,057,960  funding      5.5%/yr
  xyz:XYZ100       OI $  308,976,254  funding      5.0%/yr
  xyz:GOOGL        OI $  246,187,704  funding      5.5%/yr
  xyz:GOLD         OI $  243,396,852  funding      5.5%/yr
  xyz:SKHX         OI $  189,703,011  funding    -23.8%/yr
  xyz:MU           OI $  160,713,394  funding      5.5%/yr
  xyz:SILVER       OI $  137,087,611  funding     16.9%/yr
  xyz:CL           OI $  129,812,167  funding      5.5%/yr
```
