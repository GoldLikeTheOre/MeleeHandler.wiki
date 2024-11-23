## WeaponInfo

### Tool: Tool

A reference to the tool that you want to be modified.

### Animation: number

The animation that plays when you swing the sword.

### SwingSound: number

The sound that plays when you swing the sword.

### HitSound: number

The sound that plays when an enemy is hit.

### AttackPeriod: table

A table consisting of two values. The first value (RegisterDelay) is the duration that must pass before the sword can hit a target, the second value (AttackDuration) is the amount of time the sword has to hit a target.

### Delay: number

The cooldown in between swings. Automatically subtracted by AttackDuration.

### ScriptToUse: Script

The attacking script to utilize. Defaults to the "Attack" script within the Scripts folder.

### IdleAnimation: number

The animation that plays while the sword is equipped. Will not play if not specified.

### CriticalEnabled: boolean

Whether critical hits should be enabled or not.

### Damage: number/table

The amount of damage dealt on swing. 

If a table if given, each swing will deal random damage. The least amount of damage will be the first value given, and the most amount of damage that could be done will be the second value given.

If CriticalEnabled is true, the second value given will be the critical damage dealt.

### CritSound: number

The sound that plays when you land a critical hit.

## Module

### MeleeHandler.New(WeaponInfo)

Creates a new Weapon object.

### Weapon:Swing()

Triggers the sword.