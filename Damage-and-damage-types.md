Damage is [[straight profit stat|Stat-calculation#Straight-profit-stats]].

### Damage types

There are 6 damage types. Each damage type has its own crushing hit:

* Physical - [crit](#Crit)
* Cold - [shatter](#Shatter)
* Fire - [burn](#Burn)
* Electricity - [arcing current](#Arcing-current)
* Radiation - [irradiation](#Irradiation)
* Nanite - [swarm](#Swarm)

### Crush

Crushing hit is "crit-like" mechanic. It can be triggered by chance or by striking into weak spots (i.e. head, core etc.).

### Crit

Critical hit deal [[additional|Stat-calculation#Raw-formulas]] damage to target equal to 75% of initial crush damage. Also crit applies Crit weakness for 15 second. Crit weakness [[adds|Stat-calculation#Raw-formulas]] 5% to crit multiplier per 1% total life pool taken as initial crush damage. 

### Shatter 

Shatter applies fragility which deal 5% of total life pool damage per 1m travel distance. Duration is 1 second per 5% of total life pool taken as initial crush damage.

### Burn

Target affected by burn has [[additional|Stat-calculation#Raw-formulas]] 35% chance recieve fire crushing hit. Also each burn deal damage equal to 120% of initial crush damage over 7 seconds. Each burn is calculated separately and has its own duration.

### Arcing current

Arcing current deal damage to surrounding targets based on conductivity. Any damage that can crush can arc. Conductivity is determined by percent of total life pool taken as electricity crush damage. Conductivity lasts 45 seconds from first electricity crush. Each 1% of total life pool taken as electricity crush damage [[adds|Stat-calculation#Raw-formulas]] 1.25% to arc damage. Base conductivity is 45%.

### Irradiation

Irradiation deal [[additional|Stat-calculation#Raw-formulas]] damage based of initial crush damage straight to life ignoring energy shield. Also irradiation applies Irradiation weakness for 7.5 second. Irradiation weakness [[adds|Stat-calculation#Raw-formulas]] 1.5% to irradiation multiplier per 1% energy shield pool taken as initial crush damage. Base irradiation multiplier is 55%.

### Swarm

Swarm sets death threshold. 1% of total life pool taken as initial crush damage scales threshold by 0.25%. Base threshold is 7.5%. Base duration is 20 seconds. If target already has swarm effect new one will refresh duration and add to the current threshold.