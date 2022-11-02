## Basics
WIP
## Shield types

> **Overall**:
>* **Light/Yellow shield** - Low capacity and recharge delay, high recharge rate.
>* **Normal/Blue shield** - Average capacity, recharge delay, recharge rate.
>* **Heavy/Violet shield** - High capacity, extended recharge.

### Light shield
Base stats:
* Recharge delay rate 1.7 sec
* Recharge rate 65%/s 
* Added shield effectiveness 80%
* Hit that cause break of shield won't damage health _(irradiation still will be able to)_.

### Normal shield
Base stats:
* Recharge delay rate 3.6 sec
* Recharge rate 35%/s
* Added shield effectiveness 100%
* Grants increased energy regeneration based of current energy shield %. 0.4% per 1% of current energy shield.

### Heavy shield
Base stats:
* Recharge rate 15%/s
* Added shield effectiveness 130%
* Recharge delay replaced with recharge pool. If any of pool is on shield will recharge. Pool will recharge untill its full or if its fully depleted. If pool gets depleted it goes to recharge delay. Pool recharge delay is affected by recharge delay modifiers. Damage dealed straight to energy shield only lowers pool too. 
* Pool recharge delay rate 5 sec
* Base pool 40%
* Pool recharge rate 35%/s