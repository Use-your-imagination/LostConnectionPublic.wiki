## _Improvise Adatp Uniform..._

Basicly keyword system is the thing what you can understand and uniformaly describe stuff with.

First of all - anything that can receive modifier will have keyword. For example if you have pistol with fire damage it will have **Fire**, **Pistol** and **Damage** keywords (keywords may be added later on but this will give you a basic idea).

>_Ok, what now? What do they do exatly?_

Any keyword modifier will be calculated respectfully. For example you have [global]() 10% [more](https://github.com/Use-your-imagination/LostConnection/wiki/More) damage, [global]() 40% [increased]() pistol damage on your Drone, pistol itself has mods like 15% [increased]() [fire]() damage and another one 60% [increased]() [electricity](). Same fire pistol will benefit from bouth more modifiers but not from electricity one. Why? Because global modifiers aswell as fire mod does have same keyword as a pistol but electricity one doesn't. 
>_Note: some keywords aren't hard stricted to the source. For example weapon type is indeed, but something like damage type can be changed via mods, spec system etc._

>_So basicly what you've done is OOP? Huh?_ 

LOL. Yes. But wait, there is more.

## _Global, Local and Stricted_

As I've already mentioned global can modify any of your (and ONLY YOUR) keyworded stuff. But what about _local_ and _stricted_? As easy as it is: _local_ will be affecting only thing that is soceded in, most of modifiers will have "_local_" behavior, and stricted one will affect only thing there it "exist" at all. For example: mod which on kill will create fire explosion scaled by total fire damage dealed with fire and _stricted_ 100% [more](https://github.com/Use-your-imagination/LostConnection/wiki/More) [fire]() damage. This 100% [more](https://github.com/Use-your-imagination/LostConnection/wiki/More) modifier will only work on explosion fire damage but not on any other. Even if soceded at same owner/next-by slot/etc.