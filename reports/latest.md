# 2026-12-08

## Market list changes
```
2026-12-06.json -> 2026-12-08.json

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
lighter: 235 -> 235
  NEW     (1): ALGO
  REMOVED (1): ADI

variational: 600 -> 601
  NEW     (1): EURUSDS

```

## Funding dispersion
```
208 symbols quoted on 2+ venues. Top 25 by dispersion.

sym             lighter  hyperliqu    binance      bybit     spread      ann  flag
----------------------------------------------------------------------------------
ARC             0.1000%          -    0.0100%    0.3004%    0.2904%      318%/yr
EVAA            0.0096%          -    0.0100%    0.2364%    0.2268%      248%/yr
WLFI           -0.2672%   -0.3616%   -0.1438%   -0.2323%    0.2178%      239%/yr
CXMT            0.0224%          -    0.0000%    0.2171%    0.2171%      238%/yr
NATGAS         -0.4352%   -0.4181%   -0.6044%          -    0.1863%      204%/yr
STRC            0.0360%          -    0.2098%          -    0.1738%      190%/yr
RIVER          -0.1400%          -    0.0100%   -0.0702%    0.1500%      164%/yr  SIGN SPLIT
STABLE         -0.2144%   -0.0647%   -0.1098%   -0.1362%    0.1497%      164%/yr
AZTEC          -1.0208%   -0.8800%   -1.0243%   -1.0173%    0.1444%      158%/yr
1000BONK        0.0096%   -0.0268%   -0.0607%   -0.1226%    0.1322%      145%/yr  SIGN SPLIT
UNITREE        -0.0688%          -   -0.0064%   -0.1312%    0.1248%      137%/yr
AVNT           -0.1144%   -0.0686%    0.0100%    0.0100%    0.1244%      136%/yr  SIGN SPLIT
S              -0.1136%   -0.0211%   -0.0108%   -0.0144%    0.1028%      113%/yr
MINIMAX         0.0032%          -    0.0000%    0.1009%    0.1009%      111%/yr
HYUNDAI               -    0.0941%    0.0000%    0.0476%    0.0941%      103%/yr
LIT            -0.0120%   -0.0061%    0.0041%   -0.0854%    0.0895%       98%/yr  SIGN SPLIT
NIGHT          -0.1184%          -   -0.0353%   -0.0422%    0.0831%       91%/yr
ZK             -0.0888%   -0.0991%   -0.0208%   -0.0810%    0.0783%       86%/yr
CHIP           -0.0336%   -0.0691%   -0.0015%   -0.0318%    0.0675%       74%/yr
SEI             0.0072%   -0.0394%   -0.0212%   -0.0603%    0.0675%       74%/yr  SIGN SPLIT
BRENTOIL       -0.0160%   -0.0795%   -0.0537%          -    0.0635%       70%/yr
KORU            0.0032%          -    0.0616%    0.0288%    0.0584%       64%/yr
XPL            -0.0032%    0.0100%    0.0100%   -0.0454%    0.0554%       61%/yr  SIGN SPLIT
STRK           -0.0448%    0.0100%   -0.0058%    0.0100%    0.0548%       60%/yr  SIGN SPLIT
MNT             0.0096%    0.0100%          -   -0.0430%    0.0530%       58%/yr  SIGN SPLIT

67 symbols where one venue pays longs while another pays shorts:
  RIVER, 1000BONK, AVNT, LIT, SEI, XPL, STRK, MNT, ALGO, CRV, CTR, 1000PEPE, MET, LINEA, TRX, APT, BB, XLM, GRAM, VIRTUAL, ONDO, DASH, WIF, PUMP, TIA, POPCAT, FIL, TTWO, AAVE, AERO, GRASS, ARB, OP, 1000SHIB, HYPE, JUP, ETHFI, ASTER, LINK, BNB
```

## Builder-deployed markets
```
hl:xyz        153 mkts  OI $ 3,754,099,496  24h $ 3,815,580,554
             XYZ100, TSLA, NVDA, GOLD, HOOD, INTC, PLTR, COIN, META, AAPL, MSFT, ORCL, GOOGL, AMZN, AMD, MU, SNDK, MSTR
hl:io          27 mkts  OI $    71,304,521  24h $    69,372,224
             OAI, ANTH, SNDK, IONQ, NBIS, EWY, GPRO, SBE, TCNT, DRAM, PRL, XIAOMI, H100, MOONSHOT, NVDA, SKHX, AAPL, CRCL
hl:para        41 mkts  OI $     9,935,675  24h $     3,293,531
             TOTAL2, OTHERS, BTCD, H100, AVGO, COHR, GLW, CRDO, LRCX, NET, STX, IREN, VST, TER, AAOI, 10Y, CIEN, NAVER
hl:mkts        24 mkts  OI $       209,044  24h $       186,415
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

  SOFR      3.91%  2026-12-04     -2bp   Secured Overnight Financing Rate (what a desk funds at)
  DFF       3.89%  2026-12-04     +0bp   Effective fed funds
  IORB      3.90%  2026-12-08     +0bp   Interest on reserve balances
  DGS3MO    4.34%  2026-12-04     +0bp   3-month Treasury
  DGS10     5.01%  2026-12-04     -7bp   10-year Treasury
```

## Carry: funding vs borrow
```
PERP FUNDING (annualized from 8h feed) vs ONCHAIN BORROW

asset        lighter  hyperliq   binance     bybit  aave brw  aave sup
----------------------------------------------------------------------
BTC            -4.4%      7.9%     -1.1%     -5.2%     0.00%     0.00%
ETH             3.5%     10.9%      0.8%     10.9%     0.00%     0.00%
SOL           -14.9%      4.9%      2.6%     -1.0%         -         -
ENA            10.5%      8.5%     -6.4%      2.5%         -         -
HYPE           -0.9%     10.9%    -14.8%    -13.5%         -         -
LINK          -11.4%     10.9%     -0.1%      1.5%     0.00%     0.00%
AVAX           10.5%     -6.0%     -0.5%     -8.5%         -         -
DOGE           10.5%      2.2%      4.4%     -3.5%         -         -

STABLE BORROW COST (the cost of carrying a hedged position)
  aave   USDe     borrow  0.00%  supply  0.00%
  aave   USDT     borrow  2.71%  supply  1.34%
  aave   GHO      borrow  2.99%  supply  1.58%
  aave   GHO      borrow  3.81%  supply  2.87%
  aave   USDC     borrow  3.91%  supply  2.75%
  aave   USDC     borrow  4.03%  supply  2.58%
  aave   USDT     borrow  4.04%  supply  2.59%
  aave   RLUSD    borrow  4.15%  supply  3.62%
  morpho    cbBTC/USDC    borrow  3.59%  lltv 0.86  $238,165,837
  morpho PT-reUSD-10DEC2026/USDC    borrow  8.14%  lltv 0.92  $122,321,602
  morpho    PRIME/PYUSD   borrow  6.24%  lltv 0.86  $122,068,809
  morpho     WETH/USDC    borrow  0.00%  lltv 0.92  $101,985,948
  morpho   wstETH/USDT    borrow  3.46%  lltv 0.86  $100,542,660
  morpho      PST/PYUSD   borrow  7.71%  lltv 0.86  $76,187,720

OFFCHAIN BENCHMARK: SOFR 3.91% (2026-12-04)
  BTC perp funding -4.38% vs SOFR 3.91%: spread -8.29pp over the offchain cost of money

BUILDER-DEPLOYED PERPS: 342 markets, 186 with volume today
  xyz:SP500        OI $  479,644,226  funding      5.5%/yr
  xyz:ANT          OI $  352,443,293  funding      5.5%/yr
  xyz:XYZ100       OI $  332,641,672  funding      5.5%/yr
  xyz:NVDA         OI $  310,868,034  funding      5.8%/yr
  xyz:GOLD         OI $  236,377,721  funding      5.5%/yr
  xyz:GOOGL        OI $  195,529,615  funding      5.5%/yr
  xyz:SKHX         OI $  167,757,716  funding    -12.7%/yr
  xyz:MU           OI $  166,337,346  funding     12.1%/yr
  xyz:BRENTOIL     OI $  129,675,108  funding    -86.9%/yr
  xyz:CL           OI $  129,098,224  funding    -33.6%/yr
```
