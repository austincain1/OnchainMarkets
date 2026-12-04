# 2026-12-04

## Market list changes
```
2026-12-03.json -> 2026-12-04.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: no change (27 markets)
hl:km: no change (23 markets)
hl:mkts: no change (24 markets)
hl:para: no change (41 markets)
hl:vntl: no change (15 markets)
hl:xyz: 151 -> 152
  NEW     (1): xyz:COHR

hyperliquid: no change (235 markets)
lighter: 235 -> 235
  NEW     (6): EVAA, NET, NFLX, NIGHT, PURRDAT, TQQQ
  REMOVED (6): ANTHROPIC, BYD, NOK, OURA, POPMART, USDHKD

variational: 599 -> 600
  NEW     (1): LRCX

```

## Funding dispersion
```
207 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
EVAA            0.0096%          -    0.3993%    0.5897%    0.5801%      635%/yr
XTEN            0.0784%    0.4438%          -          -    0.3654%      400%/yr
STABLE         -0.4232%   -0.3925%   -0.1908%   -0.4070%    0.2324%      254%/yr
MNT             0.0096%   -0.1369%          -   -0.0428%    0.1465%      160%/yr  SIGN SPLIT
SKHYNIX               -    0.1309%    0.0064%    0.0464%    0.1245%      136%/yr
FOLKS           0.0096%          -    0.1318%    0.0598%    0.1222%      134%/yr
STRK           -0.0840%   -0.1082%   -0.0486%    0.0100%    0.1182%      129%/yr  SIGN SPLIT
SOXS            0.1072%          -   -0.0057%    0.0000%    0.1129%      124%/yr  SIGN SPLIT
SAMSUNG               -    0.1072%    0.0000%    0.0162%    0.1072%      117%/yr
NATGAS         -0.2464%   -0.3283%   -0.2224%          -    0.1059%      116%/yr
0G              0.0096%   -0.0758%    0.0100%    0.0100%    0.0858%       94%/yr  SIGN SPLIT
CAP             0.0096%          -    0.0853%    0.0100%    0.0757%       83%/yr
1000BONK       -0.0352%   -0.1083%   -0.0674%   -0.0383%    0.0731%       80%/yr
ROBO            0.0096%          -    0.0100%   -0.0625%    0.0725%       79%/yr  SIGN SPLIT
WLFI           -0.0448%   -0.0753%   -0.0845%   -0.1150%    0.0702%       77%/yr
ZK             -0.0024%   -0.0618%   -0.0042%    0.0069%    0.0687%       75%/yr  SIGN SPLIT
PRL            -0.0576%          -    0.0100%   -0.0159%    0.0676%       74%/yr  SIGN SPLIT
LIT             0.0072%   -0.0544%    0.0100%    0.0100%    0.0644%       71%/yr  SIGN SPLIT
BERA           -0.0384%    0.0100%   -0.0530%   -0.0433%    0.0630%       69%/yr  SIGN SPLIT
NIGHT          -0.0480%          -    0.0100%    0.0100%    0.0580%       64%/yr  SIGN SPLIT
DRV             0.1240%          -          -    0.0684%    0.0556%       61%/yr
CHIP           -0.0264%   -0.0780%   -0.0356%   -0.0237%    0.0543%       59%/yr
XMR             0.0864%    0.0324%    0.0816%    0.0574%    0.0540%       59%/yr
VVV             0.0608%    0.0354%    0.0419%    0.0100%    0.0508%       56%/yr
PENDLE         -0.0392%    0.0100%   -0.0010%   -0.0134%    0.0492%       54%/yr  SIGN SPLIT

54 symbols where one venue pays longs while another pays shorts:
  MNT, STRK, SOXS, 0G, ROBO, ZK, PRL, LIT, BERA, NIGHT, PENDLE, AVNT, VIRTUAL, CRO, AERO, AXS, MON, LTC, ONDO, 1000PEPE, TAO, S, ADA, XPD, PYTH, ETHFI, UNI, CRV, TRUMP, LDO, BIO, BCH, ICP, BB, TIA, PENGU, 1000SHIB, FIL, LINK, PAXG
```

## Builder-deployed markets
```
hl:xyz        152 mkts  OI $ 4,021,332,925  24h $ 5,109,354,893
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          27 mkts  OI $    82,096,679  24h $    94,130,311
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $    11,456,269  24h $     5,652,193
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $       399,976  24h $       749,077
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

total 341 builder markets across 10 dexs
```

## Offchain reference rates (FRED)
```
OFFCHAIN REFERENCE RATES (FRED)

  SOFR      3.93%  2026-12-03     -6bp   Secured Overnight Financing Rate (what a desk funds at)
  DFF       3.89%  2026-12-02     +0bp   Effective fed funds
  IORB      3.90%  2026-12-04     +0bp   Interest on reserve balances
  DGS3MO    4.33%  2026-12-02     +1bp   3-month Treasury
  DGS10     5.07%  2026-12-02     +1bp   10-year Treasury
```

## Carry: funding vs borrow
```
PERP FUNDING (annualized from 8h feed) vs ONCHAIN BORROW

asset        lighter  hyperliq   binance     bybit  aave brw  aave sup
----------------------------------------------------------------------
BTC            10.5%     10.9%     10.9%      4.0%     0.00%     0.00%
ETH            10.5%     10.9%     10.0%      9.2%     0.00%     0.00%
SOL            10.5%     10.9%     10.9%     10.9%         -         -
ENA            10.5%      7.0%     -3.7%     10.9%         -         -
HYPE           10.5%     10.9%     10.9%     -2.2%         -         -
LINK          -10.5%     -2.9%     10.4%      8.3%     0.00%     0.00%
AVAX           -0.9%      2.8%     -3.3%     -8.8%         -         -
DOGE           10.5%      6.4%      7.7%     10.9%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   GHO      borrow  2.99%  supply  1.58%
  aave   USDT     borrow  3.43%  supply  2.12%
  aave   RLUSD    borrow  3.66%  supply  2.09%
  aave   USDT     borrow  3.86%  supply  2.37%
  aave   GHO      borrow  3.87%  supply  2.97%
  aave   RLUSD    borrow  3.96%  supply  3.35%
  aave   USDT     borrow  4.07%  supply  2.85%
  morpho    cbBTC/USDC    borrow  3.42%  lltv 0.86  $204,002,396
  morpho PT-reUSD-10DEC2026/USDC    borrow  8.09%  lltv 0.92  $123,716,792
  morpho    PRIME/PYUSD   borrow  6.01%  lltv 0.86  $122,864,526
  morpho     WBTC/USDC    borrow  3.41%  lltv 0.86  $122,524,854
  morpho   wstETH/USDT    borrow  6.48%  lltv 0.86  $108,700,215
  morpho     WETH/USDC    borrow  0.00%  lltv 0.92  $101,972,046

OFFCHAIN BENCHMARK: SOFR 3.93% (2026-12-03)
  BTC perp funding 10.51% vs SOFR 3.93%: spread +6.58pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 341 markets, 185 with volume today
  xyz:SP500        OI $  502,461,022  funding      5.5%/yr
  xyz:ANT          OI $  440,488,440  funding    -18.6%/yr
  xyz:XYZ100       OI $  358,175,678  funding      0.8%/yr
  xyz:NVDA         OI $  300,527,744  funding      9.6%/yr
  xyz:GOLD         OI $  248,998,630  funding      5.5%/yr
  xyz:GOOGL        OI $  200,394,094  funding      5.5%/yr
  xyz:MU           OI $  183,501,350  funding     11.1%/yr
  xyz:SKHX         OI $  182,780,318  funding    143.3%/yr
  xyz:CL           OI $  124,290,076  funding    -50.2%/yr
  xyz:BRENTOIL     OI $  120,546,661  funding    -95.5%/yr
```
