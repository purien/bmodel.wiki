# Summary

### The network fixes the production price c(t) of the bitcoin (BTC)

![](https://github.com/purien/bmodel/blob/master/img/image008.png)

* BR = Block Reward (in BTC):	12,5
* HR =HashRate x 600s = 12 10^6 x 600 (in Tera Hash): 7,2 10^9

### HR is the quantity of hashes needed for the production of BR (12,5 BTC in 2017) bitcoins.
### µ is a physical factor (in $/hash) relying on the rig technology.

![](https://github.com/purien/bmodel/blob/master/img/image010.png)

* RA =Rig Amortization (in $/year/rig): 600
* PE = Power Efficiency (in Joule per Giga Hash per second); 0,1
* EC = Energy Cost (in $/KWh): 0,15
* β = The number of hashes produced by a rig (in THs): 14
* m = The Market Valorization Factor: 1
* 1/λ = The Market Time Constant:174 days
* 1/k = 1/(Market Incitement Factor) = m β µ 1/λ = profit / λ: 1163 $

![](https://github.com/purien/bmodel/blob/master/img/image012.png)

### where r(t) is the number of rigs, h(t) the hashrate i.e. the number of hashes produced by the rigs' park every second.
### The market valorization v(t) is defined as:

![](https://github.com/purien/bmodel/blob/master/img/image014.png)

### Where m is the market valorization factor. The market price is:

![](https://github.com/purien/bmodel/blob/master/img/image016.png) ![](https://github.com/purien/bmodel/blob/master/img/image018.png)


### The rigs make money if the market valorization factor (m) is positive. The profit in $, per rig and per second is:

![](https://github.com/purien/bmodel/blob/master/img/image020.png)

### We assume that the number of rigs r(t) increases with the miners' gain g(t) (expressed in $) according to a constant k ≥ 0 factor.

![](https://github.com/purien/bmodel/blob/master/img/image024.png)







