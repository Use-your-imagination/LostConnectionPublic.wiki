>Final damage = damage * 1 + _more%_ / 100

_More_ is a multiplicative [keyword](). Basicly no matter what it has same effect.

Final multiplier calculation looks like this: 1 + _more%_ / 100. _50% more_ will be 1 + 50% / 100 = 1.5.
Example: you have 500 base damage, 200 added to, 20% increase, another 45% increase and _50% more_. Damage dealed will be calculated like this: (500+200) * (1 + 0.2 + 0.45) * _1.5_ = 1732,5.

All _more_ multipliers get multiplied with each other.
Example: you have 100 base damage, _50% more_, another _250% more_ and _5% more_. Damage dealed will be calculated like this: 100 * _1.5_ * _3.5_ * _1.05_ = 551.25 OR 100 * _5,5125_ = 551.25. 