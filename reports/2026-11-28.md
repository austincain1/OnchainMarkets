# 2026-11-28

## Market list changes
```
2026-11-27.json -> 2026-11-28.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: no change (26 markets)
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
WLFI           -0.0288%   -0.1803%   -0.0132%    0.0100%    0.1903%      208%/yr  SIGN SPLIT
XMR             0.0432%   -0.0765%    0.0772%   -0.0660%    0.1537%      168%/yr  SIGN SPLIT
MNT             0.0096%   -0.1282%          -   -0.0332%    0.1378%      151%/yr  SIGN SPLIT
PRL             0.1288%          -    0.0100%    0.0100%    0.1188%      130%/yr
CRO            -0.1080%          -          -    0.0020%    0.1100%      120%/yr  SIGN SPLIT
DRV            -0.0088%          -          -   -0.1152%    0.1064%      116%/yr
SKR             0.0096%    0.0100%   -0.0191%   -0.0903%    0.1003%      110%/yr  SIGN SPLIT
STONK           0.1024%          -          -    0.0100%    0.0924%      101%/yr
ZORA           -0.0928%   -0.0327%   -0.0164%   -0.0017%    0.0911%      100%/yr
1000PEPE        0.0096%   -0.0063%   -0.0732%   -0.0271%    0.0828%       91%/yr  SIGN SPLIT
SKY             0.0096%   -0.0407%   -0.0666%   -0.0464%    0.0762%       83%/yr  SIGN SPLIT
TRUMP          -0.0672%   -0.1166%   -0.0843%   -0.0465%    0.0700%       77%/yr
AZTEC          -0.0536%    0.0100%    0.0100%    0.0100%    0.0636%       70%/yr  SIGN SPLIT
MON             0.0064%    0.0100%   -0.0487%   -0.0135%    0.0587%       64%/yr  SIGN SPLIT
SNDK            0.0440%    0.0573%    0.0000%    0.0039%    0.0573%       63%/yr
CHIP           -0.0008%   -0.0568%   -0.0071%   -0.0064%    0.0560%       61%/yr
1000FLOKI       0.0056%    0.0100%   -0.0403%    0.0100%    0.0503%       55%/yr  SIGN SPLIT
SKHY            0.0192%          -    0.0000%    0.0499%    0.0499%       55%/yr
SOXL            0.0496%          -    0.0000%    0.0000%    0.0496%       54%/yr
KAITO          -0.0408%   -0.0253%    0.0085%   -0.0121%    0.0493%       54%/yr  SIGN SPLIT
FIL            -0.0032%   -0.0514%   -0.0234%   -0.0109%    0.0482%       53%/yr
ROBO           -0.0272%          -   -0.0426%    0.0045%    0.0471%       52%/yr  SIGN SPLIT
XLM             0.0096%   -0.0207%   -0.0253%   -0.0373%    0.0469%       51%/yr  SIGN SPLIT
S              -0.0032%   -0.0352%   -0.0104%    0.0100%    0.0452%       50%/yr  SIGN SPLIT
1000BONK        0.0096%   -0.0318%   -0.0327%   -0.0029%    0.0423%       46%/yr  SIGN SPLIT

69 symbols where one venue pays longs while another pays shorts:
  WLFI, XMR, MNT, CRO, SKR, 1000PEPE, SKY, AZTEC, MON, 1000FLOKI, KAITO, ROBO, XLM, S, 1000BONK, BERA, TIA, LIT, SEI, MEGA, MORPHO, DYDX, XPL, OP, BB, MET, BCH, AERO, PUMP, ADA, EIGEN, PYTH, JTO, VVV, APT, AVNT, 1000SHIB, CTR, BNB, VIRTUAL
```

## Builder-deployed markets
```
hl:xyz        150 mkts  OI $ 4,077,022,634  24h $   611,750,716
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          26 mkts  OI $   105,664,951  24h $    19,686,578
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $    12,681,217  24h $     2,372,265
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $       124,221  24h $        60,575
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

total 338 builder markets across 10 dexs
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
BTC            10.5%      4.8%      0.4%      2.8%     0.00%     0.00%
ETH            10.5%      9.7%      5.2%     -1.7%     0.00%     0.00%
SOL            10.5%      6.5%      3.5%     -5.5%         -         -
ENA            10.5%     -0.6%     -3.1%     -8.1%         -         -
HYPE           10.5%      1.1%     10.9%      2.7%         -         -
LINK           10.5%     10.9%      5.9%     -2.8%     0.00%     0.00%
AVAX           -3.5%    -15.5%    -15.0%    -16.2%         -         -
DOGE           10.5%     -4.7%     -4.2%     -4.9%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   RLUSD    borrow  3.61%  supply  2.03%
  aave   RLUSD    borrow  3.74%  supply  2.99%
  aave   USDC     borrow  3.90%  supply  2.73%
  aave   GHO      borrow  4.03%  supply  3.22%
  aave   USDC     borrow  4.27%  supply  3.28%
  aave   GHO      borrow  4.36%  supply  3.33%
  aave   USDC     borrow  4.68%  supply  3.48%
  morpho    cbBTC/USDC    borrow  3.88%  lltv 0.86  $216,058,518
  morpho     kBTC/RLUSD   borrow  3.30%  lltv 0.86  $158,576,663
  morpho PT-reUSD-10DEC2026/USDC    borrow  8.45%  lltv 0.92  $129,919,628
  morpho    PRIME/PYUSD   borrow  6.02%  lltv 0.86  $128,561,239
  morpho     WBTC/USDC    borrow  3.89%  lltv 0.86  $124,104,865
  morpho     kBTC/PYUSD   borrow  4.20%  lltv 0.86  $119,329,787

OFFCHAIN BENCHMARK: SOFR 3.95% (2026-11-25)
  BTC perp funding 10.51% vs SOFR 3.95%: spread +6.56pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 338 markets, 178 with volume today
  xyz:SP500        OI $  439,523,991  funding      5.5%/yr
  xyz:XYZ100       OI $  365,858,432  funding      5.5%/yr
  xyz:NVDA         OI $  359,568,205  funding     13.7%/yr
  xyz:GOLD         OI $  267,623,955  funding      5.5%/yr
  xyz:ANT          OI $  260,523,391  funding      5.5%/yr
  xyz:SKHX         OI $  238,321,249  funding     29.7%/yr
  xyz:GOOGL        OI $  186,507,280  funding      5.5%/yr
  xyz:MU           OI $  154,212,600  funding     33.0%/yr
  xyz:SKHY         OI $  149,107,808  funding     35.0%/yr
  xyz:SILVER       OI $  137,085,188  funding      5.5%/yr
```
