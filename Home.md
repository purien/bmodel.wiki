# A Simple Bitcoin Market Model
### The network fixes the production price c(t) of the bitcoin (BTC)

![](https://github.com/purien/bmodel/blob/master/img/image008.png)

### HR is the quantity of hashes needed for the production of BR bitcoins (the block reward is 12,5 BTC in 2017). Typically, given a hash rate h(t), 10 minutes (∆T= 600 seconds) are needed to release HR, i.e. HR= ∆T x h(t). 
* BR = Block Reward (in BTC):	12,5
* HR = HashRate x 600s = 12 10^6 x 600 (in TeraHash - TH): 7,2 10^9
* HR/BR = 576.000.000 = 576 10^6 TH/BTC

### µ is a physical factor (in $/TH) relying on the rig technology.

![](https://github.com/purien/bmodel/blob/master/img/image010.png)

For clarity purposes, the notation THs is used in spite of TH/s (Tera Hash per second).

* RA = Rig Amortization (in $/year/rig): 600
* PE = Power Efficiency (in Joule per Giga Hash); 0,1
* EC = Energy Cost (in $/KWh): 0,15
* β = The number of hashes produced by a rig per second (in THs): 14
* µ = 5,52 10^-6 $/TH
* c = 3183 $/BTC = µ HR/BR
* m = The _Market Valorization Factor_: 1
* 1/λ = The _Market Time Constant_: 174 days (the price doubles every 144 days, 4 months)
* RC = rig cost = β µ (in $/rig/s) = 6,68 $/rig/day
* RP = rig profit = m β µ (in $/rig/s) = 6,68 $/rig/day
* 1/k = 1/(_Market Incitement Factor_) = m β µ 1/λ = profit / λ: 1163 $

![](https://github.com/purien/bmodel/blob/master/img/image012.png)

### where r(t) is the number of rigs, h(t) the hashrate i.e. the number of hashes produced by the rigs' park every second.

![](https://github.com/purien/bmodel/blob/master/img/techno.jpg)

### RC= βµ is the rig cost in $ per second($/rig/s). Remarking that RE= β PE is the energy (in KW) consummed by a rig, RC is the sum of rig amortization (RA) and rig electricity cost (24 x 365 x RE x EC) per year, divided by the number of seconds per year:

![](https://github.com/purien/bmodel/blob/master/img/image072d.png)

### The market valorization v(t) is defined as:

![](https://github.com/purien/bmodel/blob/master/img/image014.png)

### Where m is the market valorization factor. The market price is:

![](https://github.com/purien/bmodel/blob/master/img/image016.png) ![](https://github.com/purien/bmodel/blob/master/img/image018.png)

![](https://github.com/purien/bmodel/blob/master/img/arch01.jpg)

### The rigs make money if the market valorization factor (m) is positive. The profit RP in $, per rig and per second is:

![](https://github.com/purien/bmodel/blob/master/img/image020.png)

### i.e RP = m RC

### The miner's gain g(t) (in $) relies on the valorization v(t) and on the number b(t) of bitcoins, according to the relation:

![](https://github.com/purien/bmodel/blob/master/img/image090a.png)

### We assume that the number of rigs r(t) increases with the miners' gain g(t) according to a constant k ≥ 0 factor.

![](https://github.com/purien/bmodel/blob/master/img/image024.png)

### Where k is the market incitement factor. One rig is added every 1/k $ profit. We deduce from these hypothesizes that the number of rigs increases/decreases exponentially according to the sign of m.
![](https://github.com/purien/bmodel/blob/master/img/image028.png)
### 1/λ is the market constant time.
![](https://github.com/purien/bmodel/blob/master/img/image030.png)

### And therefore:

![](https://github.com/purien/bmodel/blob/master/img/image032a.png)

![](https://github.com/purien/bmodel/blob/master/img/image032.png)

![](https://github.com/purien/bmodel/blob/master/img/image036.png)

![](https://github.com/purien/bmodel/blob/master/img/image034.png)

![](https://github.com/purien/bmodel/blob/master/img/btcpricea.jpg)

## Positive valorization

### When the valorization m is positive, λ is positive. The hashrate h(t), the cost c(t), the market price p(t), and the valorization v(t) increase exponentially.
### The number of rigs is proportional to the hashrate, with is proportional to the difficulty parameter.

![](https://github.com/purien/bmodel/blob/master/img/btcpricedifficulty.jpg)

## Negative valorization

### When the valorization m is negative, the rigs lose money, their number decreases; λ is negative, and consequently the hashrate decreases. The network lowers the production price c(t). The market price p(t) decreases until the valorization becomes positive again.

## Null valorization

### The growth limit could be induced by the energy consumption, which relies on the rigs number. At this point the k factor will be null, implying a null value of λ, and therefore :

![](https://github.com/purien/bmodel/blob/master/img/image038.png)

![](https://github.com/purien/bmodel/blob/master/img/image040.png)

![](https://github.com/purien/bmodel/blob/master/img/image042.png)

![](https://github.com/purien/bmodel/blob/master/img/image044.png)

![](https://github.com/purien/bmodel/blob/master/img/image046.png)

## Non constant valorization
### If the valorization m(t) is non constant (k(t) could be also non constant)
![](https://github.com/purien/bmodel/blob/master/img/image136b.png)

### βµ is the cost in $/rig/s, βµk is the profit in $/rig/s

![](https://github.com/purien/bmodel/blob/master/img/strategy.jpg)

## Short demonstration
### h(t) is the hashrate in TH/s
### ∆T is the mining time per block (600s)
### α = db/dt = number of bitcoins produced per second (BTC/s)
### α  ≈ BR/∆T
### HR ≈ h(t) ∆T
### c(t) = μ HR/BR
### c(t) = µ/α h(t)
### v(t) = m c(t) 
### h(t) = β r(t) 
### profit is the profit in $ per rig and per second
### profit = v(t) α / r(t) =  m µ/α h(t) α / r(t) = m µ β
### dg = v(t) db  
### dg = α v(t) dt = α m c(t) dt = α m h(t) µ / α dt = m µ β r(t) dt
### dr = k dg  
### dr = k m µ β r(t) dt = λ r(t) dt

