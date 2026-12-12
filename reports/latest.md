# 2026-12-12

## Market list changes
```
2026-12-11.json -> 2026-12-12.json

hl:abcd: no change (1 markets)
hl:cash: no change (17 markets)
hl:flx: no change (16 markets)
hl:hyna: no change (25 markets)
hl:io: no change (28 markets)
hl:km: no change (23 markets)
hl:mkts: no change (24 markets)
hl:para: no change (41 markets)
hl:vntl: no change (15 markets)
hl:xyz: 154 -> 155
  NEW     (1): xyz:DEEPSEEK

hyperliquid: no change (235 markets)
lighter: 235 -> 235
  NEW     (1): PFG
  REMOVED (1): SOXS_DELISTED

variational: 605 -> 600
  REMOVED (5): CTC, DRIFT, MAVIA, PUFFER, SNT

```

## Funding dispersion
```
208 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
XMR            -0.2552%    0.0065%   -0.0179%   -0.0497%    0.2617%      287%/yr  SIGN SPLIT
XTEN            0.2408%    0.0100%          -          -    0.2308%      253%/yr
EWY             0.0032%          -    0.0000%   -0.1998%    0.2030%      222%/yr  SIGN SPLIT
BERA           -0.3968%   -0.5007%   -0.5487%   -0.3650%    0.1837%      201%/yr
EVAA            0.0352%          -    0.2073%    0.0713%    0.1721%      188%/yr
AZTEC          -0.1280%   -0.1631%   -0.0150%   -0.0589%    0.1481%      162%/yr
NATGAS         -0.0648%   -0.1043%   -0.0025%          -    0.1018%      111%/yr
WLFI           -0.1272%   -0.0777%   -0.1787%   -0.1485%    0.1010%      111%/yr
AVNT           -0.0904%   -0.0304%    0.0100%   -0.0175%    0.1004%      110%/yr  SIGN SPLIT
ALGO            0.0096%   -0.0834%   -0.0178%   -0.0055%    0.0930%      102%/yr  SIGN SPLIT
AAVE           -0.0984%   -0.0575%   -0.0208%   -0.0117%    0.0867%       95%/yr
STABLE         -0.0736%    0.0100%    0.0100%   -0.0231%    0.0836%       92%/yr  SIGN SPLIT
2Z             -0.0728%   -0.0464%    0.0100%   -0.0661%    0.0828%       91%/yr  SIGN SPLIT
ZK              0.0072%   -0.0719%    0.0100%   -0.0146%    0.0819%       90%/yr  SIGN SPLIT
CAP             0.0096%          -    0.0796%    0.0100%    0.0701%       77%/yr
MSTR            0.0336%    0.0623%    0.0000%    0.0697%    0.0697%       76%/yr
NMR            -0.1112%          -   -0.0459%   -0.1141%    0.0681%       75%/yr
MNT             0.0096%    0.0100%          -   -0.0555%    0.0655%       72%/yr  SIGN SPLIT
UNITREE         0.0624%          -    0.0000%    0.0000%    0.0624%       68%/yr
NIGHT          -0.0448%          -   -0.0050%    0.0100%    0.0548%       60%/yr  SIGN SPLIT
LINEA           0.0096%   -0.0417%    0.0069%    0.0100%    0.0517%       57%/yr  SIGN SPLIT
POL            -0.0416%    0.0097%   -0.0128%   -0.0071%    0.0513%       56%/yr  SIGN SPLIT
KAITO          -0.0152%    0.0100%    0.0100%   -0.0405%    0.0505%       55%/yr  SIGN SPLIT
TRUMP          -0.0392%   -0.0591%   -0.0087%   -0.0285%    0.0504%       55%/yr
HYUNDAI               -   -0.0501%    0.0000%    0.0000%    0.0501%       55%/yr

66 symbols where one venue pays longs while another pays shorts:
  XMR, EWY, AVNT, ALGO, STABLE, 2Z, ZK, MNT, NIGHT, LINEA, POL, KAITO, CC, XPL, EIGEN, VIRTUAL, CHIP, SEI, GMX, PENGU, ICP, AERO, SKR, PONS, APT, LTC, AVAX, DYDX, FIL, 1000FLOKI, JTO, NEAR, MORPHO, CRV, TIA, UNI, BIRB, ADA, ARB, WIF
```

## Builder-deployed markets
```
hl:xyz        155 mkts  OI $ 4,150,239,630  24h $ 3,169,077,068
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          28 mkts  OI $    78,145,156  24h $    41,055,856
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $    10,022,768  24h $     3,341,261
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $       195,898  24h $       116,195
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

total 345 builder markets across 10 dexs
```

## Offchain reference rates (FRED)
```
OFFCHAIN REFERENCE RATES (FRED)

  SOFR      4.15%  2026-12-10    +24bp   Secured Overnight Financing Rate (what a desk funds at)
  DFF       4.14%  2026-12-10    +25bp   Effective fed funds
  IORB      4.15%  2026-12-14     +0bp   Interest on reserve balances
  DGS3MO    4.36%  2026-12-10     -2bp   3-month Treasury
  DGS10     4.93%  2026-12-10     +1bp   10-year Treasury
```

## Carry: funding vs borrow
```
PERP FUNDING (annualized from 8h feed) vs ONCHAIN BORROW

asset        lighter  hyperliq   binance     bybit  aave brw  aave sup
----------------------------------------------------------------------
BTC            10.5%     10.9%     -1.6%      8.8%     0.00%     0.00%
ETH             7.9%      9.0%     -3.2%     -0.9%     0.00%     0.00%
SOL            10.5%     10.9%      1.2%      7.0%         -         -
ENA             3.5%     10.9%      9.6%      6.8%         -         -
HYPE           10.5%     10.9%     10.9%     10.9%         -         -
LINK           -3.5%     10.9%      1.9%     10.9%     0.00%     0.00%
AVAX           10.5%     -3.3%    -17.5%     -8.5%         -         -
DOGE            0.0%      0.8%     -2.3%     -1.6%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   USDT     borrow  2.72%  supply  1.34%
  aave   RLUSD    borrow  2.96%  supply  1.37%
  aave   GHO      borrow  2.99%  supply  1.58%
  aave   GHO      borrow  3.81%  supply  2.87%
  aave   RLUSD    borrow  3.88%  supply  3.24%
  aave   USDC     borrow  3.91%  supply  2.75%
  aave   USDT     borrow  4.23%  supply  2.85%
  morpho    cbBTC/USDC    borrow  3.42%  lltv 0.86  $234,183,283
  morpho   wstETH/USDT    borrow  3.33%  lltv 0.86  $104,058,082
  morpho     WETH/USDC    borrow  0.00%  lltv 0.92  $101,970,141
  morpho     kBTC/PYUSD   borrow  4.20%  lltv 0.86  $97,947,459
  morpho    PRIME/PYUSD   borrow  5.30%  lltv 0.86  $86,141,950
  morpho     WBTC/USDC    borrow  3.41%  lltv 0.86  $78,174,718

OFFCHAIN BENCHMARK: SOFR 4.15% (2026-12-10)
  BTC perp funding 10.51% vs SOFR 4.15%: spread +6.36pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 345 markets, 191 with volume today
  xyz:ANT          OI $  499,552,073  funding    -11.4%/yr
  xyz:SP500        OI $  475,765,669  funding      5.5%/yr
  xyz:XYZ100       OI $  470,191,473  funding      5.5%/yr
  xyz:NVDA         OI $  395,881,694  funding      5.5%/yr
  xyz:GOLD         OI $  209,840,374  funding      5.5%/yr
  xyz:GOOGL        OI $  193,818,905  funding      5.5%/yr
  xyz:SKHX         OI $  173,593,132  funding      5.5%/yr
  xyz:MU           OI $  136,075,340  funding      3.5%/yr
  xyz:BRENTOIL     OI $  129,941,036  funding      5.5%/yr
  xyz:SPCX         OI $  123,703,297  funding    -10.6%/yr
```
