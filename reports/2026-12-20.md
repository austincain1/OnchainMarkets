# 2026-12-20

## Market list changes
```
2026-12-19.json -> 2026-12-20.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: 31 -> 32
  NEW     (1): io:LMT

hl:km: no change (23 markets)
hl:mkts: no change (24 markets)
hl:para: no change (41 markets)
hl:vntl: no change (15 markets)
hl:xyz: no change (158 markets)
hyperliquid: no change (235 markets)
lighter: no change (235 markets)
variational: 600 -> 603
  NEW     (3): AGPU, APLD, FRHC

```

## Funding dispersion
```
208 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
DRV             0.0096%          -          -   -0.2327%    0.2423%      265%/yr  SIGN SPLIT
STABLE         -0.1984%    0.0096%   -0.0052%    0.0100%    0.2084%      228%/yr  SIGN SPLIT
ONDO           -0.0992%   -0.1904%   -0.0957%   -0.0617%    0.1287%      141%/yr
CC             -0.1736%   -0.0555%   -0.0885%   -0.1381%    0.1181%      129%/yr
MNT             0.0096%   -0.0887%          -    0.0026%    0.0983%      108%/yr  SIGN SPLIT
XRP             0.0096%    0.0100%    0.0054%   -0.0825%    0.0925%      101%/yr  SIGN SPLIT
CTR             0.0096%          -    0.0966%    0.0100%    0.0870%       95%/yr
STRK           -0.1240%   -0.0604%   -0.0479%   -0.0671%    0.0761%       83%/yr
CAP             0.0096%          -    0.0851%    0.0100%    0.0755%       83%/yr
KAITO          -0.0616%   -0.0132%    0.0086%    0.0100%    0.0716%       78%/yr  SIGN SPLIT
POPCAT          0.0096%    0.0100%   -0.0598%    0.0100%    0.0698%       76%/yr  SIGN SPLIT
MSTR            0.0032%    0.0050%    0.0000%    0.0680%    0.0680%       74%/yr
ANT            -0.0088%          -    0.0000%   -0.0679%    0.0679%       74%/yr
CRWV            0.0032%          -    0.0000%    0.0676%    0.0676%       74%/yr
VVV             0.0096%    0.0100%    0.0751%    0.0100%    0.0655%       72%/yr
S              -0.0472%   -0.0536%   -0.0110%    0.0100%    0.0636%       70%/yr  SIGN SPLIT
WLFI            0.0096%    0.0100%   -0.0509%    0.0079%    0.0609%       67%/yr  SIGN SPLIT
ARC             0.0096%          -    0.0100%    0.0644%    0.0548%       60%/yr
STBL            0.0624%    0.0100%    0.0100%    0.0100%    0.0524%       57%/yr
FOLKS           0.0096%          -    0.0591%    0.0156%    0.0495%       54%/yr
NIGHT          -0.0392%          -    0.0100%    0.0100%    0.0492%       54%/yr  SIGN SPLIT
DYDX           -0.0376%    0.0100%    0.0002%    0.0100%    0.0476%       52%/yr  SIGN SPLIT
XLM            -0.0376%    0.0100%    0.0053%    0.0086%    0.0476%       52%/yr  SIGN SPLIT
TRUMP          -0.0808%   -0.0720%   -0.0460%   -0.0897%    0.0437%       48%/yr
RIVER           0.0520%          -    0.0494%    0.0100%    0.0420%       46%/yr

49 symbols where one venue pays longs while another pays shorts:
  DRV, STABLE, MNT, XRP, KAITO, POPCAT, S, WLFI, NIGHT, DYDX, XLM, MON, 1000SHIB, NEAR, TRX, SEI, ORCL, QQQ, ARB, VIRTUAL, 1000PEPE, AVAX, AVNT, POL, JUP, SPX, IWM, ALGO, CRCL, SKR, WLD, BERA, DOT, CRV, ADA, 1000BONK, HYPE, BNB, QNT, XPT
```

## Builder-deployed markets
```
hl:xyz        158 mkts  OI $ 4,506,408,530  24h $   363,474,635
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          32 mkts  OI $    83,893,805  24h $    14,406,711
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $    10,353,892  24h $     1,030,709
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $       193,391  24h $       122,626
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

total 352 builder markets across 10 dexs
```

## Offchain reference rates (FRED)
```
OFFCHAIN REFERENCE RATES (FRED)

  SOFR      4.17%  2026-12-17     -1bp   Secured Overnight Financing Rate (what a desk funds at)
  DFF       4.14%  2026-12-17     +0bp   Effective fed funds
  IORB      4.15%  2026-12-21     +0bp   Interest on reserve balances
  DGS3MO    4.40%  2026-12-17     +1bp   3-month Treasury
  DGS10     4.99%  2026-12-17     +9bp   10-year Treasury
```

## Carry: funding vs borrow
```
PERP FUNDING (annualized from 8h feed) vs ONCHAIN BORROW

asset        lighter  hyperliq   binance     bybit  aave brw  aave sup
----------------------------------------------------------------------
BTC            10.5%      9.8%     -2.0%     -0.1%     0.00%     0.00%
ETH            10.5%     10.9%      7.1%      2.5%     0.00%     0.00%
SOL            10.5%     10.5%      6.7%      7.1%         -         -
ENA            10.5%     10.9%     10.9%     10.9%         -         -
HYPE           10.5%     -0.7%     10.9%     -3.7%         -         -
LINK           10.5%     10.9%     10.9%     10.9%     0.00%     0.00%
AVAX           10.5%    -14.0%     -2.3%    -15.5%         -         -
DOGE           10.5%     10.9%     10.9%     10.9%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   GHO      borrow  2.40%  supply  1.02%
  aave   USDT     borrow  2.81%  supply  1.43%
  aave   RLUSD    borrow  2.91%  supply  1.32%
  aave   RLUSD    borrow  3.71%  supply  2.92%
  aave   USDC     borrow  3.76%  supply  2.55%
  aave   GHO      borrow  3.82%  supply  2.90%
  aave   USDC     borrow  3.87%  supply  2.70%
  morpho    cbBTC/USDC    borrow  4.31%  lltv 0.86  $242,935,716
  morpho     kBTC/PYUSD   borrow  4.20%  lltv 0.86  $127,889,613
  morpho   wstETH/USDT    borrow  2.79%  lltv 0.86  $107,902,393
  morpho     WETH/USDC    borrow  0.00%  lltv 0.92  $101,965,544
  morpho     WBTC/USDC    borrow  4.31%  lltv 0.86  $79,388,402
  morpho      PST/PYUSD   borrow  7.66%  lltv 0.86  $70,866,838

OFFCHAIN BENCHMARK: SOFR 4.17% (2026-12-17)
  BTC perp funding 10.51% vs SOFR 4.17%: spread +6.34pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 352 markets, 193 with volume today
  xyz:ANT          OI $  789,012,002  funding    -27.3%/yr
  xyz:XYZ100       OI $  520,921,514  funding      5.5%/yr
  xyz:SP500        OI $  459,830,560  funding      5.5%/yr
  xyz:NVDA         OI $  404,583,340  funding      5.5%/yr
  xyz:GOOGL        OI $  253,700,574  funding      5.5%/yr
  xyz:GOLD         OI $  213,926,312  funding      5.5%/yr
  xyz:SKHX         OI $  178,899,948  funding     40.0%/yr
  xyz:SPCX         OI $  143,923,948  funding     10.8%/yr
  xyz:CL           OI $  108,770,169  funding      5.5%/yr
  xyz:SOXL         OI $  101,292,991  funding     14.8%/yr
```
