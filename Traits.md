This documentation is aimed at modders and has been automatically generated for version `{DEV_VERSION}` of OpenRA. Please do not edit it directly, but instead add new `[Desc("String")]` tags to the source code.

Listed below are all traits with their properties and their default values plus developer commentary.

## OpenRA.Mods.Cnc.Traits

### AttackLeap
**Move onto the target then execute the attack.**

Inherits from: [`AttackFrontal`](#attackfrontal), [`AttackBase`](#attackbase), [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`Mobile`](#mobile).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Speed | 0c426 | 1D World Distance |  | Leap speed (in WDist units/tick). |
| LeapCondition | attacking | String | GrantedConditionReference | Conditions that last from start of the leap until the attack. |
| Armaments | primary, secondary | Collection of String |  | Armament names |
| Cursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target. |
| OutsideRangeCursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target that is outside of range. |
| TargetLineColor | DC143C | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| AttackRequiresEnteringCell | False | Boolean |  | Does the attack type require the attacker to enter the target's cell? |
| TargetFrozenActors | False | Boolean |  | Allow firing into the fog to target frozen actors without requiring force-fire. |
| ForceFireIgnoresActors | False | Boolean |  | Force-fire mode ignores actors and targets the ground instead. |
| OutsideRangeRequiresForceFire | False | Boolean |  | Force-fire mode is required to enable targeting against targets outside of range. |
| Voice | Action | String | VoiceReference |  |
| FacingTolerance | 512 | 1D World Angle |  | Tolerance for attack angle. Range [0, 512], 512 covers 360 degrees. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### AttackPopupTurreted
**Actor's turret rises from the ground before attacking.**

Inherits from: [`AttackTurreted`](#attackturreted), [`AttackFollow`](#attackfollow), [`AttackBase`](#attackbase), [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`Building`](#building), [`Turreted`](#turreted), [`WithEmbeddedTurretSpriteBody`](#withembeddedturretspritebody).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| CloseDelay | 125 | Integer |  | How many game ticks should pass before closing the actor's turret. |
| DefaultFacing | 0 | 1D World Angle |  |  |
| ClosedDamageMultiplier | 50 | Integer |  | The percentage of damage that is received while this actor is closed. |
| OpeningSequence | opening | String | SequenceReference(None) | Sequence to play when opening. |
| ClosingSequence | closing | String | SequenceReference(None) | Sequence to play when closing. |
| ClosedIdleSequence | closed-idle | String | SequenceReference(None) | Idle sequence to play when closed. |
| Body | body | String |  | Which sprite body to play the animation on. |
| Turrets | primary | Collection of String |  | Turret names |
| OpportunityFire | True | Boolean |  | Automatically acquire and fire on targets of opportunity when not actively attacking. |
| PersistentTargeting | True | Boolean |  | Keep firing on targets even after attack order is cancelled |
| RangeMargin | 1c0 | 1D World Distance |  | Range to stay away from min and max ranges to give some leeway if the target starts moving. |
| Armaments | primary, secondary | Collection of String |  | Armament names |
| Cursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target. |
| OutsideRangeCursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target that is outside of range. |
| TargetLineColor | DC143C | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| AttackRequiresEnteringCell | False | Boolean |  | Does the attack type require the attacker to enter the target's cell? |
| TargetFrozenActors | False | Boolean |  | Allow firing into the fog to target frozen actors without requiring force-fire. |
| ForceFireIgnoresActors | False | Boolean |  | Force-fire mode ignores actors and targets the ground instead. |
| OutsideRangeRequiresForceFire | False | Boolean |  | Force-fire mode is required to enable targeting against targets outside of range. |
| Voice | Action | String | VoiceReference |  |
| FacingTolerance | 512 | 1D World Angle |  | Tolerance for attack angle. Range [0, 512], 512 covers 360 degrees. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### AttackTDGunboatTurreted
**Actor has a visual turret used to attack.**

Inherits from: [`AttackTurreted`](#attackturreted), [`AttackFollow`](#attackfollow), [`AttackBase`](#attackbase), [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`TDGunboat`](#tdgunboat), [`Turreted`](#turreted).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Turrets | primary | Collection of String |  | Turret names |
| OpportunityFire | True | Boolean |  | Automatically acquire and fire on targets of opportunity when not actively attacking. |
| PersistentTargeting | True | Boolean |  | Keep firing on targets even after attack order is cancelled |
| RangeMargin | 1c0 | 1D World Distance |  | Range to stay away from min and max ranges to give some leeway if the target starts moving. |
| Armaments | primary, secondary | Collection of String |  | Armament names |
| Cursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target. |
| OutsideRangeCursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target that is outside of range. |
| TargetLineColor | DC143C | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| AttackRequiresEnteringCell | False | Boolean |  | Does the attack type require the attacker to enter the target's cell? |
| TargetFrozenActors | False | Boolean |  | Allow firing into the fog to target frozen actors without requiring force-fire. |
| ForceFireIgnoresActors | False | Boolean |  | Force-fire mode ignores actors and targets the ground instead. |
| OutsideRangeRequiresForceFire | False | Boolean |  | Force-fire mode is required to enable targeting against targets outside of range. |
| Voice | Action | String | VoiceReference |  |
| FacingTolerance | 512 | 1D World Angle |  | Tolerance for attack angle. Range [0, 512], 512 covers 360 degrees. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### AttackTesla
**Implements the charge-then-burst attack logic specific to the RA tesla coil.**

Inherits from: [`AttackBase`](#attackbase), [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| MaxCharges | 1 | Integer |  | How many charges this actor has to attack with, once charged. |
| ReloadDelay | 120 | Integer |  | Reload time for all charges (in ticks). |
| InitialChargeDelay | 22 | Integer |  | Delay for initial charge attack (in ticks). |
| ChargeDelay | 3 | Integer |  | Delay between charge attacks (in ticks). |
| ChargeAudio |  | String |  | Sound to play when actor charges. |
| Armaments | primary, secondary | Collection of String |  | Armament names |
| Cursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target. |
| OutsideRangeCursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target that is outside of range. |
| TargetLineColor | DC143C | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| AttackRequiresEnteringCell | False | Boolean |  | Does the attack type require the attacker to enter the target's cell? |
| TargetFrozenActors | False | Boolean |  | Allow firing into the fog to target frozen actors without requiring force-fire. |
| ForceFireIgnoresActors | False | Boolean |  | Force-fire mode ignores actors and targets the ground instead. |
| OutsideRangeRequiresForceFire | False | Boolean |  | Force-fire mode is required to enable targeting against targets outside of range. |
| Voice | Action | String | VoiceReference |  |
| FacingTolerance | 512 | 1D World Angle |  | Tolerance for attack angle. Range [0, 512], 512 covers 360 degrees. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### ClonesProducedUnits
**Creates a free duplicate of produced units.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`Exit`](#exit), [`Production`](#production).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| CloneableTypes |  | Collection of CloneableType | Require | Uses the "Cloneable" trait to determine whether or not we should clone a produced unit. |
| ProductionType |  | String | Require | e.g. Infantry, Vehicles, Aircraft, Buildings |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### TiberianSunRefinery
Inherits from: [`Refinery`](#refinery), [`Trait`](#trait).

Requires trait(s): [`WithSpriteBody`](#withspritebody).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| DockAngle | 0 | 1D World Angle |  | Actual harvester facing when docking. |
| DockOffset | 0,0 | 2D Cell Vector |  | Docking cell relative to top-left cell. |
| IsDragRequired | False | Boolean |  | Does the refinery require the harvester to be dragged in? |
| DragOffset | 0,0,0 | 3D World Vector |  | Vector by which the harvester will be dragged when docking. |
| DragLength | 0 | Integer |  | In how many steps to perform the dragging? |
| UseStorage | True | Boolean |  | Store resources in silos. Adds cash directly without storing if set to false. |
| DiscardExcessResources | False | Boolean |  | Discard resources once silo capacity has been reached. |
| ShowTicks | True | Boolean |  |  |
| TickLifetime | 30 | Integer |  |  |
| TickVelocity | 2 | Integer |  |  |
| TickRate | 10 | Integer |  |  |
### Chronoshiftable
**Can be teleported via Chronoshift power.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ExplodeInstead | False | Boolean |  | Should the actor die instead of being teleported? |
| DamageTypes |  | Collection of DamageType |  | Types of damage that this trait causes to self when 'ExplodeInstead' is true or the return-to-origin is blocked. Leave empty for no damage types. |
| ChronoshiftSound | chrono2.aud | String |  |  |
| ReturnToOrigin | True | Boolean |  | Should the actor return to its previous location after the chronoshift wore out? |
| TimeBarColor | FFFFFF | Color (RRGGBB[AA] notation) |  | The color the bar of the 'return-to-origin' logic has. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### ClassicFacingBodyOrientation
**Fudge the coordinate system angles like the early games (for sprite sequences that use classic facing fudge).**

Inherits from: [`BodyOrientation`](#bodyorientation), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| QuantizedFacings | -1 | Integer |  | Number of facings for gameplay calculations. -1 indicates auto-detection from another trait. |
| CameraPitch | 113 | 1D World Angle |  | Camera pitch for rotation calculations. |
| UseClassicPerspectiveFudge | True | Boolean |  | Fudge the coordinate system angles to simulate non-top-down perspective in mods with square cells. |
### Cloneable
**Actors with the "ClonesProducedUnits" trait will produce a free duplicate of me.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Types |  | Collection of CloneableType | Require | This unit's cloneable type is: |
### ConyardChronoReturn
**Implements the special case handling for the Chronoshiftable return on a construction yard. If ReturnOriginalActorOnCondition evaluates true and the actor is not being sold then OriginalActor will be returned to the origin. Otherwise, a vortex animation is played and damage is dealt each tick, ignoring modifiers.**

Inherits from: [`Trait`](#trait).

Requires trait(s): [`Health`](#health), [`WithSpriteBody`](#withspritebody).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Sequence | pdox | String | SequenceReference(None) | Sequence name with the baked-in vortex animation |
| Body | body | String |  | Sprite body to play the vortex animation on. |
| Condition |  | String | GrantedConditionReference | Condition to grant while the vortex animation plays. |
| Damage | 1000 | Integer |  | Amount of damage to apply each tick while the vortex animation plays. |
| DamageTypes |  | Collection of DamageType |  | Apply the damage using these damagetypes. |
| ReturnOriginalActorOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition under which to teleport a replacement actor instead of triggering the vortex. |
| OriginalActor | mcv | String | ActorReference(OpenRA.Mods.Common.Traits.MobileInfo, OpenRA.Mods.Common, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null) | Replacement actor to create when ReturnOriginalActorOnCondition evaluates true. |
| Facing | 384 | 1D World Angle |  | Facing of the returned actor. |
| ChronoshiftSound | chrono2.aud | String |  |  |
| TimeBarColor | FFFFFF | Color (RRGGBB[AA] notation) |  | The color the bar of the 'return-to-origin' logic has. |
### DisguiseTooltip
**Overrides the default Tooltip when this actor is disguised (aids in deceiving enemy players).**

Inherits from: [`Tooltip`](#tooltip), [`TooltipInfoBase`](#tooltipinfobase), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`Disguise`](#disguise).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| GenericName |  | String |  | An optional generic name (i.e. "Soldier" or "Structure")to be shown to chosen players. |
| GenericStancePrefix | True | Boolean |  | Prefix generic tooltip name with 'Ally/Neutral/EnemyPrefix'. |
| AllyPrefix | Allied | String |  | Prefix to display in the tooltip for allied units. |
| NeutralPrefix |  | String |  | Prefix to display in the tooltip for neutral units. |
| EnemyPrefix | Enemy | String |  | Prefix to display in the tooltip for enemy units. |
| GenericVisibility | None | PlayerRelationship |  | Player stances that the generic name should be shown to. |
| ShowOwnerRow | True | Boolean |  | Show the actor's owner and their faction flag |
| Name |  | String |  |  |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### Disguise
**Provides access to the disguise command, which makes the actor appear to be another player's actor.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Voice | Action | String | VoiceReference |  |
| DisguisedCondition |  | String | GrantedConditionReference | The condition to grant to self while disguised. |
| ValidRelationships | Enemy, Neutral, Ally | PlayerRelationship |  | Player relationships the owner of the disguise target needs. |
| TargetTypes | Disguise | Collection of TargetableType |  | Target types of actors that this actor disguise as. |
| RevealDisguiseOn | Attack | RevealDisguiseType |  | Triggers which cause the actor to drop it's disguise. Possible values: None, Attack, Damaged, Unload, Infiltrate, Demolish, Move. |
| DisguisedAsConditions |  | Dictionary with Key: String, Value: String | ActorReference(None) | Conditions to grant when disguised as specified actor. A dictionary of [actor id]: [condition]. |
| Cursor | ability | String | CursorReference(0) | Cursor to display when hovering over a valid actor to disguise as. |
### DrainPrerequisitePowerOnDamage
**Converts damage to a charge level of a GrantPrerequisiteChargeDrainPower.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| OrderName | GrantPrerequisiteChargeDrainPowerInfoOrder | String |  | The OrderName of the GrantPrerequisiteChargeDrainPower to drain. |
| DamageMultiplier | 1 | Integer |  | Damage is multiplied by this number when converting damage to drain ticks. |
| DamageDivisor | 600 | Integer |  | Damage is divided by this number when converting damage to drain ticks. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### EdibleByLeap
**Allows this actor to be the target of an attack leap.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

### EnergyWall
**Will open and be passable for actors that appear friendly when there are no enemies in range.**

Inherits from: [`Building`](#building), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Weapon |  | String | Require, WeaponReference | The weapon to attack units on top of the wall with when activated. |
| ActiveCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to activate this trait. |
| TerrainTypes |  | Set of String |  | Where you are allowed to place the building (Water, Clear, ...) |
| Footprint |  | Dictionary with Key: 2D Cell Vector, Value: FootprintCellType |  | x means cell is blocked, capital X means blocked but not counting as targetable,  = means part of the footprint but passable, _ means completely empty. |
| Dimensions | 1,1 | 2D Cell Vector |  |  |
| LocalCenterOffset | 0,0,0 | 3D World Vector |  | Shift center of the actor by this offset. |
| RequiresBaseProvider | False | Boolean |  |  |
| AllowInvalidPlacement | False | Boolean |  |  |
| AllowPlacementOnResources | False | Boolean |  |  |
| RemoveSmudgesOnBuild | True | Boolean |  | Clear smudges from underneath the building footprint. |
| RemoveSmudgesOnSell | True | Boolean |  | Clear smudges from underneath the building footprint on sell. |
| RemoveSmudgesOnTransform | True | Boolean |  | Clear smudges from underneath the building footprint on transform. |
| BuildSounds |  | Collection of String |  |  |
| UndeploySounds |  | Collection of String |  |  |
### FrozenUnderFogUpdatedByGps
**Updates frozen actors of actors that change owners, are sold or die whilst having an active GPS power.**

Inherits from: [`Trait`](#trait).

Requires trait(s): [`FrozenUnderFog`](#frozenunderfog).

### GpsDot
**Show an indicator revealing the actor underneath the fog when a GPSWatcher is activated.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Image | gpsdot | String |  | Sprite collection for symbols. |
| String | Infantry | String | SequenceReference(Image) | Sprite used for this actor. |
| IndicatorPalettePrefix | player | String | PaletteReference(True) |  |
### GpsWatcher
**Required for `GpsPower`. Attach this to the player actor.**

Inherits from: [`Trait`](#trait).

### HarvesterHuskModifier
Inherits from: [`Trait`](#trait).

Requires trait(s): [`Harvester`](#harvester).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| FullHuskActor |  | String | ActorReference(None) |  |
| FullnessThreshold | 50 | Integer |  |  |
### InfiltrateForCash
**Funds are transferred from the owner to the infiltrator.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Types |  | Collection of TargetableType |  | The `TargetTypes` from `Targetable` that are allowed to enter. |
| Percentage | 100 | Integer |  | Percentage of the victim's resources that will be stolen. |
| Minimum | -1 | Integer |  | Amount of guaranteed funds to claim when the victim does not have enough resources. When negative, the production price of the infiltrating actor will be used instead. |
| Maximum | 2147483647 | Integer |  | Maximum amount of funds which will be stolen. |
| InfiltratedNotification |  | String | NotificationReference(Speech) | Sound the victim will hear when they get robbed. |
| InfiltratedTextNotification |  | String |  | Text notification the victim will see when they get robbed. |
| InfiltrationNotification |  | String | NotificationReference(Speech) | Sound the perpetrator will hear after successful infiltration. |
| InfiltrationTextNotification |  | String |  | Text notification the perpetrator will see after successful infiltration. |
| ShowTicks | True | Boolean |  | Whether to show the cash tick indicators rising from the actor. |
### InfiltrateForDecoration
**Reveals a decoration sprite to the indicated players when infiltrated.**

Inherits from: [`WithDecoration`](#withdecoration), [`WithDecorationBase`](#withdecorationbase), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Types |  | Collection of TargetableType |  | The `TargetTypes` from `Targetable` that are allowed to enter. |
| Image |  | String |  | Image used for this decoration. Defaults to the actor's type. |
| Sequence |  | String | Require, SequenceReference(Image) | Sequence used for this decoration (can be animated). |
| Palette | chrome | String | PaletteReference(IsPlayerPalette) | Palette to render the sprite in. Reference the world actor's PaletteFrom* traits. |
| IsPlayerPalette | False | Boolean |  | Custom palette is a player palette BaseName |
| Position | TopLeft | String |  | Position in the actor's selection box to draw the decoration. |
| ValidRelationships | Ally | PlayerRelationship |  | Player relationships who can view the decoration. |
| RequiresSelection | False | Boolean |  | Should this be visible only when selected? |
| Margin | 0,0 | 2D Integer |  | Offset sprite center position from the selection box edge. |
| Offsets |  | Dictionary with Key: BooleanExpression, Value: 2D Integer |  | Screen-space offsets to apply when defined conditions are enabled. A dictionary of [condition string]: [x, y offset]. |
| BlinkInterval | 5 | Integer |  | The number of ticks that each step in the blink pattern in active. |
| BlinkPattern |  | Collection of BlinkState |  | A pattern of ticks (BlinkInterval long) where the decoration is visible or hidden. |
| BlinkPatterns |  | Dictionary with Key: BooleanExpression, Value: Collection of BlinkState |  | Override blink conditions to use when defined conditions are enabled. A dictionary of [condition string]: [pattern]. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### InfiltrateForExploration
**Steal and reset the owner's exploration.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Types |  | Collection of TargetableType |  | The `TargetTypes` from `Targetable` that are allowed to enter. |
| InfiltratedNotification |  | String | NotificationReference(Speech) | Sound the victim will hear when they get sabotaged. |
| InfiltratedTextNotification |  | String |  | Text notification the victim will see when they get sabotaged. |
| InfiltrationNotification |  | String | NotificationReference(Speech) | Sound the perpetrator will hear after successful infiltration. |
| InfiltrationTextNotification |  | String |  | Text notification the perpetrator will see after successful infiltration. |
### InfiltrateForPowerOutage
Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Types |  | Collection of TargetableType |  | The `TargetTypes` from `Targetable` that are allowed to enter. |
| Duration | 500 | Integer |  | Measured in ticks. |
| InfiltratedNotification |  | String | NotificationReference(Speech) | Sound the victim will hear when they get sabotaged. |
| InfiltratedTextNotification |  | String |  | Text notification the victim will see when they get sabotaged. |
| InfiltrationNotification |  | String | NotificationReference(Speech) | Sound the perpetrator will hear after successful infiltration. |
| InfiltrationTextNotification |  | String |  | Text notification the perpetrator will see after successful infiltration. |
### InfiltrateForSupportPower
Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Proxy |  | String | ActorReference(None), Require |  |
| Types |  | Collection of TargetableType |  | The `TargetTypes` from `Targetable` that are allowed to enter. |
| InfiltratedNotification |  | String | NotificationReference(Speech) | Sound the victim will hear when technology gets stolen. |
| InfiltratedTextNotification |  | String |  | Text notification the victim will see when technology gets stolen. |
| InfiltrationNotification |  | String | NotificationReference(Speech) | Sound the perpetrator will hear after successful infiltration. |
| InfiltrationTextNotification |  | String |  | Text notification the perpetrator will see after successful infiltration. |
### InfiltrateForSupportPowerReset
Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Types |  | Collection of TargetableType |  | The `TargetTypes` from `Targetable` that are allowed to enter. |
| InfiltratedNotification |  | String | NotificationReference(Speech) | Sound the victim will hear when they get sabotaged. |
| InfiltratedTextNotification |  | String |  | Text notification the victim will see when they get sabotaged. |
| InfiltrationNotification |  | String | NotificationReference(Speech) | Sound the perpetrator will hear after successful infiltration. |
| InfiltrationTextNotification |  | String |  | Text notification the perpetrator will see after successful infiltration. |
### InfiltrateForTransform
**Transform into a different actor type.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| IntoActor |  | String | ActorReference(None), Require |  |
| ForceHealthPercentage | 0 | Integer |  |  |
| SkipMakeAnims | True | Boolean |  |  |
| Types |  | Collection of TargetableType |  | The `TargetTypes` from `Targetable` that are allowed to enter. |
### Infiltrates
Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Types |  | Collection of TargetableType |  | The `TargetTypes` from `Targetable` that are allowed to enter. |
| Voice | Action | String | VoiceReference |  |
| TargetLineColor | DC143C | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| ValidRelationships | Enemy, Neutral | PlayerRelationship |  | Player relationships the owner of the infiltration target needs. |
| EnterBehaviour | Dispose | EnterBehaviour |  | Behaviour when entering the target. Possible values are Exit, Suicide, Dispose. |
| Notification |  | String | NotificationReference(Speech) | Notification to play when a target is infiltrated. |
| TextNotification |  | String |  | Text notification to display when a target is infiltrated. |
| PlayerExperience | 0 | Integer |  | Experience to grant to the infiltrating player. |
| EnterCursor | enter | String | CursorReference(0) | Cursor to display when able to infiltrate the target actor. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### MadTank
Inherits from: [`Trait`](#trait).

Requires trait(s): [`Explodes`](#explodes), [`WithFacingSpriteBody`](#withfacingspritebody).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ThumpSequence | piston | String | SequenceReference(None) |  |
| ThumpInterval | 8 | Integer |  |  |
| ThumpDamageWeapon | MADTankThump | String | WeaponReference |  |
| ChargeDelay | 96 | Integer |  | Measured in ticks. |
| ChargeSound | madchrg2.aud | String |  |  |
| DetonationDelay | 42 | Integer |  | Measured in ticks. |
| DetonationSound | madexplo.aud | String |  |  |
| DetonationWeapon | MADTankDetonate | String | WeaponReference |  |
| DriverActor | e1 | String | ActorReference(None) |  |
| Voice | Action | String | VoiceReference |  |
| DeployedCondition |  | String | GrantedConditionReference | The condition to grant to self while deployed. |
| DamageTypes |  | Collection of DamageType |  | Types of damage that this trait causes to self while self-destructing. Leave empty for no damage types. |
| AttackCursor | attack | String | CursorReference(0) | Cursor to display when targeting. |
| DeployCursor | deploy | String | CursorReference(0) | Cursor to display when able to set up the detonation sequence. |
### Mine
Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| CrushClasses |  | Collection of CrushClass |  |  |
| AvoidFriendly | True | Boolean |  |  |
| BlockFriendly | True | Boolean |  |  |
| DetonateClasses |  | Collection of CrushClass |  |  |
### MineImmune
**Tag trait for stuff that should not trigger mines.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

### Minelayer
Inherits from: [`Trait`](#trait).

Requires trait(s): [`Rearmable`](#rearmable).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Mine | minv | String | ActorReference(None) |  |
| AmmoPoolName | primary | String |  |  |
| MinefieldDepth | 1c512 | 1D World Distance |  |  |
| Voice | Action | String | VoiceReference | Voice to use when ordered to lay a minefield. |
| TargetLineColor | DC143C | Color (RRGGBB[AA] notation) |  | Color to use for the target line when laying mines. |
| TileValidName | build-valid | String |  | Sprite overlay to use for valid minefield cells. |
| TileInvalidName | build-invalid | String |  | Sprite overlay to use for invalid minefield cells. |
| TileUnknownName | build-unknown | String |  | Sprite overlay to use for minefield cells hidden behind fog or shroud. |
| TerrainTypes |  | Set of String |  | Only allow laying mines on listed terrain types. Leave empty to allow all terrain types. |
| DeployCursor | deploy | String | CursorReference(0) | Cursor to display when able to lay a mine. |
| DeployBlockedCursor | deploy-blocked | String | CursorReference(0) | Cursor to display when unable to lay a mine. |
| AbilityCursor | ability | String | CursorReference(0) | Cursor to display when able to lay a mine. |
| AmmoUsage | 1 | Integer |  | Ammo the minelayer consumes per mine. |
### ChronoshiftPaletteEffect
**Apply palette full screen rotations during chronoshifts. Add this to the world actor.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ChronoEffectLength | 60 | Integer |  | Measured in ticks. |
### LightPaletteRotator
**Palette effect used for blinking "animations" on actors.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ExcludePalettes |  | Set of String |  | Palettes this effect should not apply to. |
| TimeStep | 0.5 | Real Number |  | 'Speed' at which the effect cycles through palette indices. |
| ModifyIndex | 103 | Integer |  | Palette index to map to rotating color indices. |
| RotationIndices | 230, 231, 232, 233, 234, 235, 236, 237, 238, 239, 238, 237, 236, 235, 234, 233, 232, 231 | Collection of Integer |  | Palette indices to rotate through. |
### PortableChrono
Inherits from: [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ChargeDelay | 500 | Integer |  | Cooldown in ticks until the unit can teleport. |
| HasDistanceLimit | True | Boolean |  | Can the unit teleport only a certain distance? |
| MaxDistance | 12 | Integer |  | The maximum distance in cells this unit can teleport (only used if HasDistanceLimit = true). |
| ChronoshiftSound | chrotnk1.aud | String |  | Sound to play when teleporting. |
| DeployCursor | deploy | String | CursorReference(0) | Cursor to display when able to deploy the actor. |
| DeployBlockedCursor | deploy-blocked | String | CursorReference(0) | Cursor to display when unable to deploy the actor. |
| TargetCursor | chrono-target | String | CursorReference(0) | Cursor to display when targeting a teleport location. |
| TargetBlockedCursor | move-blocked | String | CursorReference(0) | Cursor to display when the targeted location is blocked. |
| KillCargo | True | Boolean |  | Kill cargo on teleporting. |
| FlashScreen | False | Boolean |  | Flash the screen on teleporting. |
| Voice | Action | String | VoiceReference |  |
| CircleColor | 7CFC0080 | Color (RRGGBB[AA] notation) |  | Range circle color. |
| CircleWidth | 1 | Real Number |  | Range circle line width. |
| CircleBorderColor | 00000060 | Color (RRGGBB[AA] notation) |  | Range circle border color. |
| CircleBorderWidth | 3 | Real Number |  | Range circle border width. |
| TargetLineColor | 7CFC00 | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### WithBuildingBib
Inherits from: [`Trait`](#trait).

Requires trait(s): [`Building`](#building), [`RenderSprites`](#rendersprites).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Sequence | bib | String | SequenceReference(None) |  |
| Palette | terrain | String | PaletteReference(False) |  |
| HasMinibib | False | Boolean |  |  |
### ResourcePurifier
**Gives additional cash when resources are delivered to refineries.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Modifier | 0 | Integer | Require | Percentage value of the resource to grant as cash. |
| ShowTicks | True | Boolean |  | Whether to show the cash tick indicators rising from the actor. |
| TickLifetime | 30 | Integer |  | How long the cash ticks stay on the screen. |
| TickRate | 10 | Integer |  | How often the cash ticks can appear. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### AttackOrderPower
Inherits from: [`SupportPower`](#supportpower), [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`AttackBase`](#attackbase).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| CircleColor | FF0000 | Color (RRGGBB[AA] notation) |  | Range circle color. |
| CircleWidth | 1 | Real Number |  | Range circle line width. |
| CircleBorderColor | 00000060 | Color (RRGGBB[AA] notation) |  | Range circle border color. |
| CircleBorderWidth | 3 | Real Number |  | Range circle border width. |
| ChargeInterval | 0 | Integer |  | Measured in ticks. |
| IconImage | icon | String |  |  |
| Icon |  | String | SequenceReference(IconImage) | Icon sprite displayed in the support power palette. |
| IconPalette | chrome | String | PaletteReference(False) | Palette used for the icon. |
| Name |  | String |  |  |
| Description |  | String |  |  |
| AllowMultiple | False | Boolean |  | Allow multiple instances of the same support power. |
| OneShot | False | Boolean |  | Allow this to be used only once. |
| Cursor | ability | String | CursorReference(0) | Cursor to display for using this support power. |
| StartFullyCharged | False | Boolean |  | If set to true, the support power will be fully charged when it becomes available. Normal rules apply for subsequent charges. |
| Prerequisites |  | Collection of String |  |  |
| DetectedSound |  | String |  |  |
| DetectedSpeechNotification |  | String | NotificationReference(Speech) |  |
| DetectedTextNotification |  | String |  |  |
| BeginChargeSound |  | String |  |  |
| BeginChargeSpeechNotification |  | String | NotificationReference(Speech) |  |
| BeginChargeTextNotification |  | String |  |  |
| EndChargeSound |  | String |  |  |
| EndChargeSpeechNotification |  | String | NotificationReference(Speech) |  |
| EndChargeTextNotification |  | String |  |  |
| SelectTargetSound |  | String |  |  |
| SelectTargetSpeechNotification |  | String | NotificationReference(Speech) |  |
| SelectTargetTextNotification |  | String |  |  |
| InsufficientPowerSound |  | String |  |  |
| InsufficientPowerSpeechNotification |  | String | NotificationReference(Speech) |  |
| InsufficientPowerTextNotification |  | String |  |  |
| LaunchSound |  | String |  |  |
| LaunchSpeechNotification |  | String | NotificationReference(Speech) |  |
| LaunchTextNotification |  | String |  |  |
| IncomingSound |  | String |  |  |
| IncomingSpeechNotification |  | String | NotificationReference(Speech) |  |
| IncomingTextNotification |  | String |  |  |
| DisplayTimerRelationships | None | PlayerRelationship |  | Defines to which players the timer is shown. |
| DisplayBeacon | False | Boolean |  | Beacons are only supported on the Airstrike, Paratroopers, and Nuke powers |
| BeaconPaletteIsPlayerPalette | True | Boolean |  |  |
| BeaconPalette | player | String | PaletteReference(BeaconPaletteIsPlayerPalette) |  |
| BeaconImage | beacon | String |  |  |
| BeaconPoster |  | String | SequenceReference(BeaconImage) |  |
| BeaconPosterPalette | chrome | String | PaletteReference(False) |  |
| ClockSequence |  | String | SequenceReference(BeaconImage) |  |
| BeaconSequence |  | String | SequenceReference(BeaconImage) |  |
| ArrowSequence |  | String | SequenceReference(BeaconImage) |  |
| CircleSequence |  | String | SequenceReference(BeaconImage) |  |
| BeaconDelay | 0 | Integer |  | Delay after launch, measured in ticks. |
| DisplayRadarPing | False | Boolean |  |  |
| RadarPingDuration | 125 | Integer |  | Measured in ticks. |
| OrderName | AttackOrderPowerInfoOrder | String |  |  |
| SupportPowerPaletteOrder | 9999 | Integer |  | Sort order for the support power palette. Smaller numbers are presented earlier. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### ChronoshiftPower
Inherits from: [`SupportPower`](#supportpower), [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Dimensions | 0,0 | 2D Cell Vector | Require | Size of the footprint of the affected area. |
| Footprint |  | String | Require | Actual footprint. Cells marked as x will be affected. |
| Duration | 750 | Integer |  | Ticks until returning after teleportation. |
| TargetOverlayPalette | terrain | String | PaletteReference(False) |  |
| FootprintImage | overlay | String |  |  |
| ValidFootprintSequence | target-valid | String | SequenceReference(FootprintImage) |  |
| InvalidFootprintSequence | target-invalid | String | SequenceReference(FootprintImage) |  |
| SourceFootprintSequence | target-select | String | SequenceReference(FootprintImage) |  |
| KillCargo | True | Boolean |  |  |
| SelectionCursor | chrono-select | String | CursorReference(0) | Cursor to display when selecting targets for the chronoshift. |
| TargetCursor | chrono-target | String | CursorReference(0) | Cursor to display when targeting an area for the chronoshift. |
| TargetBlockedCursor | move-blocked | String | CursorReference(0) | Cursor to display when the targeted area is blocked. |
| ChargeInterval | 0 | Integer |  | Measured in ticks. |
| IconImage | icon | String |  |  |
| Icon |  | String | SequenceReference(IconImage) | Icon sprite displayed in the support power palette. |
| IconPalette | chrome | String | PaletteReference(False) | Palette used for the icon. |
| Name |  | String |  |  |
| Description |  | String |  |  |
| AllowMultiple | False | Boolean |  | Allow multiple instances of the same support power. |
| OneShot | False | Boolean |  | Allow this to be used only once. |
| Cursor | ability | String | CursorReference(0) | Cursor to display for using this support power. |
| StartFullyCharged | False | Boolean |  | If set to true, the support power will be fully charged when it becomes available. Normal rules apply for subsequent charges. |
| Prerequisites |  | Collection of String |  |  |
| DetectedSound |  | String |  |  |
| DetectedSpeechNotification |  | String | NotificationReference(Speech) |  |
| DetectedTextNotification |  | String |  |  |
| BeginChargeSound |  | String |  |  |
| BeginChargeSpeechNotification |  | String | NotificationReference(Speech) |  |
| BeginChargeTextNotification |  | String |  |  |
| EndChargeSound |  | String |  |  |
| EndChargeSpeechNotification |  | String | NotificationReference(Speech) |  |
| EndChargeTextNotification |  | String |  |  |
| SelectTargetSound |  | String |  |  |
| SelectTargetSpeechNotification |  | String | NotificationReference(Speech) |  |
| SelectTargetTextNotification |  | String |  |  |
| InsufficientPowerSound |  | String |  |  |
| InsufficientPowerSpeechNotification |  | String | NotificationReference(Speech) |  |
| InsufficientPowerTextNotification |  | String |  |  |
| LaunchSound |  | String |  |  |
| LaunchSpeechNotification |  | String | NotificationReference(Speech) |  |
| LaunchTextNotification |  | String |  |  |
| IncomingSound |  | String |  |  |
| IncomingSpeechNotification |  | String | NotificationReference(Speech) |  |
| IncomingTextNotification |  | String |  |  |
| DisplayTimerRelationships | None | PlayerRelationship |  | Defines to which players the timer is shown. |
| DisplayBeacon | False | Boolean |  | Beacons are only supported on the Airstrike, Paratroopers, and Nuke powers |
| BeaconPaletteIsPlayerPalette | True | Boolean |  |  |
| BeaconPalette | player | String | PaletteReference(BeaconPaletteIsPlayerPalette) |  |
| BeaconImage | beacon | String |  |  |
| BeaconPoster |  | String | SequenceReference(BeaconImage) |  |
| BeaconPosterPalette | chrome | String | PaletteReference(False) |  |
| ClockSequence |  | String | SequenceReference(BeaconImage) |  |
| BeaconSequence |  | String | SequenceReference(BeaconImage) |  |
| ArrowSequence |  | String | SequenceReference(BeaconImage) |  |
| CircleSequence |  | String | SequenceReference(BeaconImage) |  |
| BeaconDelay | 0 | Integer |  | Delay after launch, measured in ticks. |
| DisplayRadarPing | False | Boolean |  |  |
| RadarPingDuration | 125 | Integer |  | Measured in ticks. |
| OrderName | ChronoshiftPowerInfoOrder | String |  |  |
| SupportPowerPaletteOrder | 9999 | Integer |  | Sort order for the support power palette. Smaller numbers are presented earlier. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### DropPodsPower
Inherits from: [`SupportPower`](#supportpower), [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| UnitTypes |  | Collection of String | Require, ActorReference([{'ArgumentType': 'System.Type, System.Private.CoreLib, Version=6.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e', 'Value': 'OpenRA.Mods.Common.Traits.AircraftInfo, OpenRA.Mods.Common, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null'}, {'ArgumentType': 'System.Type, System.Private.CoreLib, Version=6.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e', 'Value': 'OpenRA.Mods.Common.Traits.FallsToEarthInfo, OpenRA.Mods.Common, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null'}]) | Drop pod unit |
| Drops | 5,8 | 2D Integer |  | Number of drop pods spawned. |
| PodFacing | 128 | 1D World Angle |  | Sets the approach direction. |
| PodScatter | 3 | Integer |  | Maximum offset from targetLocation |
| EntryEffect | podring | String |  | Effect sequence sprite image |
| EntryEffectSequence | idle | String | SequenceReference(EntryEffect) | Effect sequence to display in the air. |
| EntryEffectPalette | effect | String | PaletteReference(False) |  |
| CameraActor |  | String | ActorReference(None) | Actor to spawn when the attack starts |
| CameraRemoveDelay | 25 | Integer |  | Number of ticks to keep the camera alive |
| Weapon | Vulcan2 | String | WeaponReference | Which weapon to fire |
| WeaponDelay | 0 | Integer |  | Apply the weapon impact this many ticks into the effect |
| ChargeInterval | 0 | Integer |  | Measured in ticks. |
| IconImage | icon | String |  |  |
| Icon |  | String | SequenceReference(IconImage) | Icon sprite displayed in the support power palette. |
| IconPalette | chrome | String | PaletteReference(False) | Palette used for the icon. |
| Name |  | String |  |  |
| Description |  | String |  |  |
| AllowMultiple | False | Boolean |  | Allow multiple instances of the same support power. |
| OneShot | False | Boolean |  | Allow this to be used only once. |
| Cursor | ability | String | CursorReference(0) | Cursor to display for using this support power. |
| StartFullyCharged | False | Boolean |  | If set to true, the support power will be fully charged when it becomes available. Normal rules apply for subsequent charges. |
| Prerequisites |  | Collection of String |  |  |
| DetectedSound |  | String |  |  |
| DetectedSpeechNotification |  | String | NotificationReference(Speech) |  |
| DetectedTextNotification |  | String |  |  |
| BeginChargeSound |  | String |  |  |
| BeginChargeSpeechNotification |  | String | NotificationReference(Speech) |  |
| BeginChargeTextNotification |  | String |  |  |
| EndChargeSound |  | String |  |  |
| EndChargeSpeechNotification |  | String | NotificationReference(Speech) |  |
| EndChargeTextNotification |  | String |  |  |
| SelectTargetSound |  | String |  |  |
| SelectTargetSpeechNotification |  | String | NotificationReference(Speech) |  |
| SelectTargetTextNotification |  | String |  |  |
| InsufficientPowerSound |  | String |  |  |
| InsufficientPowerSpeechNotification |  | String | NotificationReference(Speech) |  |
| InsufficientPowerTextNotification |  | String |  |  |
| LaunchSound |  | String |  |  |
| LaunchSpeechNotification |  | String | NotificationReference(Speech) |  |
| LaunchTextNotification |  | String |  |  |
| IncomingSound |  | String |  |  |
| IncomingSpeechNotification |  | String | NotificationReference(Speech) |  |
| IncomingTextNotification |  | String |  |  |
| DisplayTimerRelationships | None | PlayerRelationship |  | Defines to which players the timer is shown. |
| DisplayBeacon | False | Boolean |  | Beacons are only supported on the Airstrike, Paratroopers, and Nuke powers |
| BeaconPaletteIsPlayerPalette | True | Boolean |  |  |
| BeaconPalette | player | String | PaletteReference(BeaconPaletteIsPlayerPalette) |  |
| BeaconImage | beacon | String |  |  |
| BeaconPoster |  | String | SequenceReference(BeaconImage) |  |
| BeaconPosterPalette | chrome | String | PaletteReference(False) |  |
| ClockSequence |  | String | SequenceReference(BeaconImage) |  |
| BeaconSequence |  | String | SequenceReference(BeaconImage) |  |
| ArrowSequence |  | String | SequenceReference(BeaconImage) |  |
| CircleSequence |  | String | SequenceReference(BeaconImage) |  |
| BeaconDelay | 0 | Integer |  | Delay after launch, measured in ticks. |
| DisplayRadarPing | False | Boolean |  |  |
| RadarPingDuration | 125 | Integer |  | Measured in ticks. |
| OrderName | DropPodsPowerInfoOrder | String |  |  |
| SupportPowerPaletteOrder | 9999 | Integer |  | Sort order for the support power palette. Smaller numbers are presented earlier. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### GpsPower
**Requires `GpsWatcher` on the player actor.**

Inherits from: [`SupportPower`](#supportpower), [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| RevealDelay | 0 | Integer |  | Delay in ticks between launching and revealing the map. |
| DoorImage | atek | String |  |  |
| DoorSequence | active | String | SequenceReference(DoorImage) |  |
| DoorPalette | player | String | PaletteReference(DoorPaletteIsPlayerPalette) | Palette to use for rendering the launch animation |
| DoorPaletteIsPlayerPalette | True | Boolean |  | Custom palette is a player palette BaseName |
| SatelliteImage | sputnik | String |  |  |
| SatelliteSequence | idle | String | SequenceReference(SatelliteImage) |  |
| SatellitePalette | player | String | PaletteReference(SatellitePaletteIsPlayerPalette) | Palette to use for rendering the satellite projectile |
| SatellitePaletteIsPlayerPalette | True | Boolean |  | Custom palette is a player palette BaseName |
| RequiresActiveRadar | True | Boolean |  | Requires an actor with an online `ProvidesRadar` to show GPS dots. |
| ChargeInterval | 0 | Integer |  | Measured in ticks. |
| IconImage | icon | String |  |  |
| Icon |  | String | SequenceReference(IconImage) | Icon sprite displayed in the support power palette. |
| IconPalette | chrome | String | PaletteReference(False) | Palette used for the icon. |
| Name |  | String |  |  |
| Description |  | String |  |  |
| AllowMultiple | False | Boolean |  | Allow multiple instances of the same support power. |
| OneShot | False | Boolean |  | Allow this to be used only once. |
| Cursor | ability | String | CursorReference(0) | Cursor to display for using this support power. |
| StartFullyCharged | False | Boolean |  | If set to true, the support power will be fully charged when it becomes available. Normal rules apply for subsequent charges. |
| Prerequisites |  | Collection of String |  |  |
| DetectedSound |  | String |  |  |
| DetectedSpeechNotification |  | String | NotificationReference(Speech) |  |
| DetectedTextNotification |  | String |  |  |
| BeginChargeSound |  | String |  |  |
| BeginChargeSpeechNotification |  | String | NotificationReference(Speech) |  |
| BeginChargeTextNotification |  | String |  |  |
| EndChargeSound |  | String |  |  |
| EndChargeSpeechNotification |  | String | NotificationReference(Speech) |  |
| EndChargeTextNotification |  | String |  |  |
| SelectTargetSound |  | String |  |  |
| SelectTargetSpeechNotification |  | String | NotificationReference(Speech) |  |
| SelectTargetTextNotification |  | String |  |  |
| InsufficientPowerSound |  | String |  |  |
| InsufficientPowerSpeechNotification |  | String | NotificationReference(Speech) |  |
| InsufficientPowerTextNotification |  | String |  |  |
| LaunchSound |  | String |  |  |
| LaunchSpeechNotification |  | String | NotificationReference(Speech) |  |
| LaunchTextNotification |  | String |  |  |
| IncomingSound |  | String |  |  |
| IncomingSpeechNotification |  | String | NotificationReference(Speech) |  |
| IncomingTextNotification |  | String |  |  |
| DisplayTimerRelationships | None | PlayerRelationship |  | Defines to which players the timer is shown. |
| DisplayBeacon | False | Boolean |  | Beacons are only supported on the Airstrike, Paratroopers, and Nuke powers |
| BeaconPaletteIsPlayerPalette | True | Boolean |  |  |
| BeaconPalette | player | String | PaletteReference(BeaconPaletteIsPlayerPalette) |  |
| BeaconImage | beacon | String |  |  |
| BeaconPoster |  | String | SequenceReference(BeaconImage) |  |
| BeaconPosterPalette | chrome | String | PaletteReference(False) |  |
| ClockSequence |  | String | SequenceReference(BeaconImage) |  |
| BeaconSequence |  | String | SequenceReference(BeaconImage) |  |
| ArrowSequence |  | String | SequenceReference(BeaconImage) |  |
| CircleSequence |  | String | SequenceReference(BeaconImage) |  |
| BeaconDelay | 0 | Integer |  | Delay after launch, measured in ticks. |
| DisplayRadarPing | False | Boolean |  |  |
| RadarPingDuration | 125 | Integer |  | Measured in ticks. |
| OrderName | GpsPowerInfoOrder | String |  |  |
| SupportPowerPaletteOrder | 9999 | Integer |  | Sort order for the support power palette. Smaller numbers are presented earlier. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### GrantPrerequisiteChargeDrainPower
**Grants a prerequisite while discharging at a configurable rate.**

Inherits from: [`SupportPower`](#supportpower), [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| DischargeModifier | 300 | Integer |  | Rate at which the power discharges compared to charging |
| Prerequisite |  | String | Require | The prerequisite type that this provides. |
| ActiveText | ACTIVE | String |  | Label to display over the support power icon and in its tooltip while the power is active. |
| AvailableText | READY | String |  | Label to display over the support power icon and in its tooltip while the power is available but not active. |
| ChargeInterval | 0 | Integer |  | Measured in ticks. |
| IconImage | icon | String |  |  |
| Icon |  | String | SequenceReference(IconImage) | Icon sprite displayed in the support power palette. |
| IconPalette | chrome | String | PaletteReference(False) | Palette used for the icon. |
| Name |  | String |  |  |
| Description |  | String |  |  |
| AllowMultiple | False | Boolean |  | Allow multiple instances of the same support power. |
| OneShot | False | Boolean |  | Allow this to be used only once. |
| Cursor | ability | String | CursorReference(0) | Cursor to display for using this support power. |
| StartFullyCharged | False | Boolean |  | If set to true, the support power will be fully charged when it becomes available. Normal rules apply for subsequent charges. |
| Prerequisites |  | Collection of String |  |  |
| DetectedSound |  | String |  |  |
| DetectedSpeechNotification |  | String | NotificationReference(Speech) |  |
| DetectedTextNotification |  | String |  |  |
| BeginChargeSound |  | String |  |  |
| BeginChargeSpeechNotification |  | String | NotificationReference(Speech) |  |
| BeginChargeTextNotification |  | String |  |  |
| EndChargeSound |  | String |  |  |
| EndChargeSpeechNotification |  | String | NotificationReference(Speech) |  |
| EndChargeTextNotification |  | String |  |  |
| SelectTargetSound |  | String |  |  |
| SelectTargetSpeechNotification |  | String | NotificationReference(Speech) |  |
| SelectTargetTextNotification |  | String |  |  |
| InsufficientPowerSound |  | String |  |  |
| InsufficientPowerSpeechNotification |  | String | NotificationReference(Speech) |  |
| InsufficientPowerTextNotification |  | String |  |  |
| LaunchSound |  | String |  |  |
| LaunchSpeechNotification |  | String | NotificationReference(Speech) |  |
| LaunchTextNotification |  | String |  |  |
| IncomingSound |  | String |  |  |
| IncomingSpeechNotification |  | String | NotificationReference(Speech) |  |
| IncomingTextNotification |  | String |  |  |
| DisplayTimerRelationships | None | PlayerRelationship |  | Defines to which players the timer is shown. |
| DisplayBeacon | False | Boolean |  | Beacons are only supported on the Airstrike, Paratroopers, and Nuke powers |
| BeaconPaletteIsPlayerPalette | True | Boolean |  |  |
| BeaconPalette | player | String | PaletteReference(BeaconPaletteIsPlayerPalette) |  |
| BeaconImage | beacon | String |  |  |
| BeaconPoster |  | String | SequenceReference(BeaconImage) |  |
| BeaconPosterPalette | chrome | String | PaletteReference(False) |  |
| ClockSequence |  | String | SequenceReference(BeaconImage) |  |
| BeaconSequence |  | String | SequenceReference(BeaconImage) |  |
| ArrowSequence |  | String | SequenceReference(BeaconImage) |  |
| CircleSequence |  | String | SequenceReference(BeaconImage) |  |
| BeaconDelay | 0 | Integer |  | Delay after launch, measured in ticks. |
| DisplayRadarPing | False | Boolean |  |  |
| RadarPingDuration | 125 | Integer |  | Measured in ticks. |
| OrderName | GrantPrerequisiteChargeDrainPowerInfoOrder | String |  |  |
| SupportPowerPaletteOrder | 9999 | Integer |  | Sort order for the support power palette. Smaller numbers are presented earlier. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### IonCannonPower
Inherits from: [`SupportPower`](#supportpower), [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| CameraActor |  | String | ActorReference(None) | Actor to spawn when the attack starts |
| CameraRemoveDelay | 25 | Integer |  | Number of ticks to keep the camera alive |
| Effect | ionsfx | String |  | Effect sequence sprite image |
| EffectSequence | idle | String | SequenceReference(Effect) | Effect sequence to display |
| EffectPalette | effect | String | PaletteReference(False) |  |
| Weapon | IonCannon | String | WeaponReference | Which weapon to fire |
| WeaponDelay | 7 | Integer |  | Apply the weapon impact this many ticks into the effect |
| OnFireSound |  | String |  | Sound to instantly play at the targeted area. |
| ChargeInterval | 0 | Integer |  | Measured in ticks. |
| IconImage | icon | String |  |  |
| Icon |  | String | SequenceReference(IconImage) | Icon sprite displayed in the support power palette. |
| IconPalette | chrome | String | PaletteReference(False) | Palette used for the icon. |
| Name |  | String |  |  |
| Description |  | String |  |  |
| AllowMultiple | False | Boolean |  | Allow multiple instances of the same support power. |
| OneShot | False | Boolean |  | Allow this to be used only once. |
| Cursor | ability | String | CursorReference(0) | Cursor to display for using this support power. |
| StartFullyCharged | False | Boolean |  | If set to true, the support power will be fully charged when it becomes available. Normal rules apply for subsequent charges. |
| Prerequisites |  | Collection of String |  |  |
| DetectedSound |  | String |  |  |
| DetectedSpeechNotification |  | String | NotificationReference(Speech) |  |
| DetectedTextNotification |  | String |  |  |
| BeginChargeSound |  | String |  |  |
| BeginChargeSpeechNotification |  | String | NotificationReference(Speech) |  |
| BeginChargeTextNotification |  | String |  |  |
| EndChargeSound |  | String |  |  |
| EndChargeSpeechNotification |  | String | NotificationReference(Speech) |  |
| EndChargeTextNotification |  | String |  |  |
| SelectTargetSound |  | String |  |  |
| SelectTargetSpeechNotification |  | String | NotificationReference(Speech) |  |
| SelectTargetTextNotification |  | String |  |  |
| InsufficientPowerSound |  | String |  |  |
| InsufficientPowerSpeechNotification |  | String | NotificationReference(Speech) |  |
| InsufficientPowerTextNotification |  | String |  |  |
| LaunchSound |  | String |  |  |
| LaunchSpeechNotification |  | String | NotificationReference(Speech) |  |
| LaunchTextNotification |  | String |  |  |
| IncomingSound |  | String |  |  |
| IncomingSpeechNotification |  | String | NotificationReference(Speech) |  |
| IncomingTextNotification |  | String |  |  |
| DisplayTimerRelationships | None | PlayerRelationship |  | Defines to which players the timer is shown. |
| DisplayBeacon | False | Boolean |  | Beacons are only supported on the Airstrike, Paratroopers, and Nuke powers |
| BeaconPaletteIsPlayerPalette | True | Boolean |  |  |
| BeaconPalette | player | String | PaletteReference(BeaconPaletteIsPlayerPalette) |  |
| BeaconImage | beacon | String |  |  |
| BeaconPoster |  | String | SequenceReference(BeaconImage) |  |
| BeaconPosterPalette | chrome | String | PaletteReference(False) |  |
| ClockSequence |  | String | SequenceReference(BeaconImage) |  |
| BeaconSequence |  | String | SequenceReference(BeaconImage) |  |
| ArrowSequence |  | String | SequenceReference(BeaconImage) |  |
| CircleSequence |  | String | SequenceReference(BeaconImage) |  |
| BeaconDelay | 0 | Integer |  | Delay after launch, measured in ticks. |
| DisplayRadarPing | False | Boolean |  |  |
| RadarPingDuration | 125 | Integer |  | Measured in ticks. |
| OrderName | IonCannonPowerInfoOrder | String |  |  |
| SupportPowerPaletteOrder | 9999 | Integer |  | Sort order for the support power palette. Smaller numbers are presented earlier. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### TDGunboat
Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Speed | 28 | Integer |  |  |
| InitialFacing | 256 | 1D World Angle |  | Facing to use when actor spawns. Only 256 and 768 supported. |
| PreviewFacing | 256 | 1D World Angle |  | Facing to use for actor previews (map editor, color picker, etc). Only 256 and 768 supported. |
### TransferTimedExternalConditionOnTransform
**A special case trait that re-grants a timed external condition when this actor transforms. This trait does not work with permanently granted external conditions. This trait changes the external condition source, so cannot be used for conditions that may later be revoked**

Inherits from: [`Trait`](#trait).

Requires trait(s): [`Transforms`](#transforms).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | Require | External condition to transfer |
### TransformsNearResources
**Replace with another actor when a resource spawns adjacent.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| IntoActor |  | String | Require, ActorReference(None) |  |
| Offset | 0,0 | 2D Cell Vector |  |  |
| SkipMakeAnims | False | Boolean |  | Don't render the make animation. |
| Type |  | String | Require | Resource type which triggers the transformation. |
| Density | 1 | Integer |  | Resource density threshold which is required. |
| Adjacency | 1 | Integer |  | This many adjacent resource tiles are required. |
| Delay | 1000, 3000 | Collection of Integer |  | The range of time (in ticks) until the transformation starts. |
### ShroudPalette
**Adds the hard-coded shroud palette to the game**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Name | shroud | String | PaletteDefinition(False), Require | Internal palette name |
| Fog | False | Boolean |  | Palette type |
### TSEditorResourceLayer
Inherits from: [`EditorResourceLayer`](#editorresourcelayer), [`Trait`](#trait).

Requires trait(s): [`EditorActorLayer`](#editoractorlayer).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| VeinType | Veins | String |  |  |
| VeinholeActors |  | Set of String | ActorReference(None) | Actor types that should be treated as veins for adjacency. |
| ResourceTypes |  | Dictionary with Key: String, Value: ResourceTypeInfo |  |  |
| RecalculateResourceDensity | False | Boolean |  | Override the density saved in maps with values calculated based on the number of neighbouring resource cells. |
### TSResourceLayer
Inherits from: [`ResourceLayer`](#resourcelayer), [`Trait`](#trait).

Requires trait(s): [`BuildingInfluence`](#buildinginfluence).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| VeinType | Veins | String |  |  |
| VeinholeActors |  | Set of String | ActorReference(None) | Actor types that should be treated as veins for adjacency. |
| ResourceTypes |  | Dictionary with Key: String, Value: ResourceTypeInfo |  |  |
| RecalculateResourceDensity | False | Boolean |  | Override the density saved in maps with values calculated based on the number of neighbouring resource cells. |
### TSShroudPalette
**Adds the hard-coded shroud palette to the game**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Name | shroud | String | PaletteDefinition(False), Require | Internal palette name |
### TSTiberiumRenderer
**Renders the Tiberian Sun Tiberium resources. Attach this to the world actor**

Inherits from: [`ResourceRenderer`](#resourcerenderer), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Ramp1Sequences |  | Dictionary with Key: String, Value: Collection of String |  | Sequences to use for ramp type 1. Dictionary of [resource type]: [list of sequences]. |
| Ramp2Sequences |  | Dictionary with Key: String, Value: Collection of String |  | Sequences to use for ramp type 2. Dictionary of [resource type]: [list of sequences]. |
| Ramp3Sequences |  | Dictionary with Key: String, Value: Collection of String |  | Sequences to use for ramp type 3. Dictionary of [resource type]: [list of sequences]. |
| Ramp4Sequences |  | Dictionary with Key: String, Value: Collection of String |  | Sequences to use for ramp type 4. Dictionary of [resource type]: [list of sequences]. |
| ResourceTypes |  | Dictionary with Key: String, Value: ResourceTypeInfo |  |  |
### TSVeinsRenderer
**Renders the Tiberian Sun Vein resources. Attach this to the world actor**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ResourceType |  | String | Require | Resource type used for veins. |
| Image | resources | String |  | Sequence image that holds the different variants. |
| Sequence | veins | String | SequenceReference(Image) | Vein sequence name. |
| Palette | terrain | String | PaletteReference(False) | Palette used for rendering the resource sprites. |
| Name |  | String | Require | Resource name used by tooltips. |
| VeinholeActors |  | Set of String | ActorReference(None) | Actor types that should be treated as veins for adjacency. |
### VoxelNormalsPalette
Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Name | normals | String | PaletteDefinition(False) |  |
| Type | TiberianSun | NormalType |  | Can be TiberianSun or RedAlert2 |
### WithResourceAnimation
**Allows to play animations on resources. Attach this to the world actor.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Types |  | Set of String | Require | Resource types to animate. |
| Ratio | 1, 10 | Collection of Integer |  | The percentage of resource cells to play the animation on. Use two values to randomize between them. |
| Interval | 200, 500 | Collection of Integer |  | Tick interval between two animation spawning. Use two values to randomize between them. |
| Image |  | String | Require | Animation image. |
| Sequences | idle | Collection of String | SequenceReference(Image) | Randomly select one of these sequences to render. |
| Palette |  | String | PaletteReference(False) | Animation palette. |

## OpenRA.Mods.Cnc.Traits.Render

### WithCargo
**Renders the cargo loaded into the unit.**

Inherits from: [`Trait`](#trait).

Requires trait(s): [`BodyOrientation`](#bodyorientation), [`Cargo`](#cargo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| LocalOffset | 0,0,0 | Collection of 3D World Vector |  | Cargo position relative to turret or body in (forward, right, up) triples. The default offset should be in the middle of the list. |
| DisplayTypes |  | Set of String |  | Passenger CargoType to display. |
### WithDisguisingInfantryBody
Inherits from: [`WithInfantryBody`](#withinfantrybody), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`Disguise`](#disguise), [`RenderSprites`](#rendersprites).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| MinIdleDelay | 30 | Integer |  |  |
| MaxIdleDelay | 110 | Integer |  |  |
| MoveSequence | run | String | SequenceReference(None) |  |
| DefaultAttackSequence |  | String | SequenceReference(None) |  |
| AttackSequences |  | Dictionary with Key: String, Value: Collection of String | SequenceReference(None) | Attack sequence to use for each armament. A dictionary of [armament name]: [sequence name(s)]. Multiple sequence names can be defined to specify per-burst animations. |
| IdleSequences |  | Collection of String | SequenceReference(None) |  |
| StandSequences | stand | Collection of String | SequenceReference(None) |  |
| Palette |  | String | PaletteReference(IsPlayerPalette) | Custom palette name |
| IsPlayerPalette | False | Boolean |  | Palette is a player palette BaseName |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### WithDockingOverlay
**Rendered on the refinery when a voxel harvester is docking and undocking.**

Inherits from: [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`BodyOrientation`](#bodyorientation), [`RenderSprites`](#rendersprites).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Sequence | unload-overlay | String | SequenceReference(None) | Sequence name to use |
| Offset | 0,0,0 | 3D World Vector |  | Position relative to body |
| Palette |  | String | PaletteReference(IsPlayerPalette) | Custom palette name |
| IsPlayerPalette | False | Boolean |  | Custom palette is a player palette BaseName |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### WithEmbeddedTurretSpriteBody
**This actor has turret art with facings baked into the sprite.**

Inherits from: [`WithSpriteBody`](#withspritebody), [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`BodyOrientation`](#bodyorientation), [`RenderSprites`](#rendersprites), [`Turreted`](#turreted).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| QuantizedFacings | -1 | Integer |  | Number of facings for gameplay calculations. -1 indicates auto-detection from the sequence. |
| StartSequence |  | String | SequenceReference(None) | Animation to play when the actor is created. |
| Sequence | idle | String | SequenceReference(None) | Animation to play when the actor is idle. |
| Name | body | String |  | Identifier used to assign modifying traits to this sprite body. |
| ForceToGround | False | Boolean |  | Forces sprite body to be rendered on ground regardless of actor altitude (for example for custom shadow sprites). |
| Palette |  | String | PaletteReference(IsPlayerPalette) | Custom palette name. |
| IsPlayerPalette | False | Boolean |  | Palette is a player palette BaseName. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### WithGunboatBody
Inherits from: [`WithSpriteBody`](#withspritebody), [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`BodyOrientation`](#bodyorientation), [`RenderSprites`](#rendersprites), [`Turreted`](#turreted).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Turret | primary | String |  | Turreted 'Turret' key to display |
| LeftSequence | left | String | SequenceReference(None) |  |
| RightSequence | right | String | SequenceReference(None) |  |
| WakeLeftSequence | wake-left | String | SequenceReference(None) |  |
| WakeRightSequence | wake-right | String | SequenceReference(None) |  |
| StartSequence |  | String | SequenceReference(None) | Animation to play when the actor is created. |
| Sequence | idle | String | SequenceReference(None) | Animation to play when the actor is idle. |
| Name | body | String |  | Identifier used to assign modifying traits to this sprite body. |
| ForceToGround | False | Boolean |  | Forces sprite body to be rendered on ground regardless of actor altitude (for example for custom shadow sprites). |
| Palette |  | String | PaletteReference(IsPlayerPalette) | Custom palette name. |
| IsPlayerPalette | False | Boolean |  | Palette is a player palette BaseName. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### WithHarvesterSpriteBody
Inherits from: [`WithFacingSpriteBody`](#withfacingspritebody), [`WithSpriteBody`](#withspritebody), [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`BodyOrientation`](#bodyorientation), [`Harvester`](#harvester), [`RenderSprites`](#rendersprites).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ImageByFullness |  | Collection of String |  | Images switched between depending on fullness of harvester. Overrides RenderSprites.Image. |
| StartSequence |  | String | SequenceReference(None) | Animation to play when the actor is created. |
| Sequence | idle | String | SequenceReference(None) | Animation to play when the actor is idle. |
| Name | body | String |  | Identifier used to assign modifying traits to this sprite body. |
| ForceToGround | False | Boolean |  | Forces sprite body to be rendered on ground regardless of actor altitude (for example for custom shadow sprites). |
| Palette |  | String | PaletteReference(IsPlayerPalette) | Custom palette name. |
| IsPlayerPalette | False | Boolean |  | Palette is a player palette BaseName. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### WithLandingCraftAnimation
Inherits from: [`Trait`](#trait).

Requires trait(s): [`Cargo`](#cargo), [`WithSpriteBody`](#withspritebody).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| OpenTerrainTypes | Clear | Set of String |  |  |
| OpenSequence | open | String | SequenceReference(None) |  |
| CloseSequence | close | String | SequenceReference(None) |  |
| UnloadSequence | unload | String | SequenceReference(None) |  |
| Body | body | String |  | Which sprite body to play the animation on. |
### WithSplitAttackPaletteInfantryBody
Inherits from: [`WithInfantryBody`](#withinfantrybody), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`RenderSprites`](#rendersprites).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| SplitAttackPalette |  | String | PaletteReference(False) | Palette to use for the split attack rendering. |
| SplitAttackSuffix | muzzle | String |  | Sequence suffix to use. |
| MinIdleDelay | 30 | Integer |  |  |
| MaxIdleDelay | 110 | Integer |  |  |
| MoveSequence | run | String | SequenceReference(None) |  |
| DefaultAttackSequence |  | String | SequenceReference(None) |  |
| AttackSequences |  | Dictionary with Key: String, Value: Collection of String | SequenceReference(None) | Attack sequence to use for each armament. A dictionary of [armament name]: [sequence name(s)]. Multiple sequence names can be defined to specify per-burst animations. |
| IdleSequences |  | Collection of String | SequenceReference(None) |  |
| StandSequences | stand | Collection of String | SequenceReference(None) |  |
| Palette |  | String | PaletteReference(IsPlayerPalette) | Custom palette name |
| IsPlayerPalette | False | Boolean |  | Palette is a player palette BaseName |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### WithTeslaChargeAnimation
**This actor displays a charge-up animation before firing.**

Inherits from: [`Trait`](#trait).

Requires trait(s): [`RenderSprites`](#rendersprites), [`WithSpriteBody`](#withspritebody).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ChargeSequence | active | String | SequenceReference(None) | Sequence to use for charge animation. |
| Body | body | String |  | Which sprite body to play the animation on. |
### WithTeslaChargeOverlay
**Rendered together with AttackCharge.**

Inherits from: [`Trait`](#trait).

Requires trait(s): [`RenderSprites`](#rendersprites).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Sequence | active | String | SequenceReference(None) | Sequence name to use |
| Palette |  | String | PaletteReference(IsPlayerPalette) | Custom palette name |
| IsPlayerPalette | False | Boolean |  | Custom palette is a player palette BaseName |
### WithVoxelUnloadBody
Inherits from: [`Trait`](#trait).

Requires trait(s): [`RenderVoxels`](#rendervoxels).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| UnloadSequence | unload | String |  | Voxel sequence name to use when docked to a refinery. |
| IdleSequence | idle | String |  | Voxel sequence name to use when undocked from a refinery. |
| ShowShadow | True | Boolean |  | Defines if the Voxel should have a shadow. |
### WithVoxelWalkerBody
Inherits from: [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`RenderVoxels`](#rendervoxels).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Sequence | idle | String |  |  |
| TickRate | 5 | Integer |  | The speed of the walker's legs. |
| ShowShadow | True | Boolean |  | Defines if the Voxel should have a shadow. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |

## OpenRA.Mods.Common.Commands

### ChatCommands
**Enables commands triggered by typing them into the chatbox. Attach this to the world actor.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

### DebugVisualizationCommands
**Enables visualization commands via the chatbox. Attach this to the world actor.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

### DevCommands
**Enables developer cheats via the chatbox. Attach this to the world actor.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

### HelpCommand
**Shows a list of available commands in the chatbox. Attach this to the world actor.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

### PlayerCommands
**Allows the player to pause or surrender the game via the chatbox. Attach this to the world actor.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).


## OpenRA.Mods.Common.Scripting

### LuaScript
**Part of the new Lua API.**

Inherits from: [`Trait`](#trait).

Requires trait(s): [`SpawnMapActors`](#spawnmapactors).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Scripts |  | Set of String |  |  |
### ScriptTriggers
**Allows map scripts to attach triggers to this actor via the Triggers global.**

Inherits from: [`Trait`](#trait).


## OpenRA.Mods.Common.Traits

### AcceptsDeliveredCash
**Tag trait for actors with `DeliversCash`.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ValidTypes |  | Set of String |  | Accepted `DeliversCash` types. Leave empty to accept all types. |
| ValidRelationships | Ally | PlayerRelationship |  | Player relationships the owner of the delivering actor needs. |
| Sounds |  | Collection of String |  | Play a randomly selected sound from this list when accepting cash. |
### AcceptsDeliveredExperience
**Tag trait for actors with `DeliversExperience`.**

Inherits from: [`Trait`](#trait).

Requires trait(s): [`GainsExperience`](#gainsexperience).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ValidTypes |  | Set of String |  | Accepted `DeliversExperience` types. Leave empty to accept all types. |
| ValidRelationships | Ally | PlayerRelationship |  | Player relationships the owner of the delivering actor needs. |
### ActorSpawner
**An actor with this trait indicates a valid spawn point for actors of ActorSpawnManager.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Types |  | Set of String |  | Type of ActorSpawner with which it connects. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### Aircraft
Inherits from: [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| IdleBehavior | None | IdleBehaviorType |  | Behavior when aircraft becomes idle. Options are Land, ReturnToBase, LeaveMap, and None. 'Land' will behave like 'None' (hover or circle) if a suitable landing site is not available. |
| CruiseAltitude | 1c256 | 1D World Distance |  |  |
| Repulsable | True | Boolean |  | Whether the aircraft can be repulsed. |
| IdealSeparation | 1c682 | 1D World Distance |  | The distance it tries to maintain from other aircraft if repulsable. |
| RepulsionSpeed | -1 | Integer |  | The speed at which the aircraft is repulsed from other aircraft. Specify -1 for normal movement speed. |
| InitialFacing | 0 | 1D World Angle |  |  |
| TurnSpeed | 512 | 1D World Angle |  | Speed at which the actor turns. |
| IdleTurnSpeed |  | 1D World Angle (optional) |  | Turn speed to apply when aircraft flies in circles while idle. Defaults to TurnSpeed if undefined. |
| Speed | 1 | Integer |  | Maximum flight speed when cruising. |
| IdleSpeed | -1 | Integer |  | If non-negative, force the aircraft to move in circles at this speed when idle (a speed of 0 means don't move), ignoring CanHover. |
| Pitch | 0 | 1D World Angle |  | Body pitch when flying forwards. Only relevant for voxel aircraft. |
| PitchSpeed | 0 | 1D World Angle |  | Pitch steps to apply each tick when starting/stopping. |
| Roll | 0 | 1D World Angle |  | Body roll when turning. Only relevant for voxel aircraft. |
| IdleRoll |  | 1D World Angle (optional) |  | Body roll to apply when aircraft flies in circles while idle. Defaults to Roll if undefined. Only relevant for voxel aircraft. |
| RollSpeed | 0 | 1D World Angle |  | Roll steps to apply each tick when turning. |
| MinAirborneAltitude | 1 | Integer |  | Minimum altitude where this aircraft is considered airborne. |
| LandableTerrainTypes |  | Set of String |  |  |
| MoveIntoShroud | True | Boolean |  | Can the actor be ordered to move in to shroud? |
| Crushes |  | Collection of CrushClass |  | e.g. crate, wall, infantry |
| CrushDamageTypes |  | Collection of DamageType |  | Types of damage that are caused while crushing. Leave empty for no damage types. |
| Voice | Action | String | VoiceReference |  |
| TargetLineColor | 008000 | Color (RRGGBB[AA] notation) |  | Color to use for the target line for regular move orders. |
| AirborneCondition |  | String | GrantedConditionReference | The condition to grant to self while airborne. |
| CruisingCondition |  | String | GrantedConditionReference | The condition to grant to self while at cruise altitude. |
| CanHover | False | Boolean |  | Can the actor hover in place mid-air? If not, then the actor will have to remain in motion (circle around). |
| CanSlide | False | Boolean |  | Can the actor immediately change direction without turning first (doesn't need to fly in a curve)? |
| VTOL | False | Boolean |  | Does the actor land and take off vertically? |
| TurnToLand | False | Boolean |  | Does this VTOL actor need to turn before landing (on terrain)? |
| TakeOffOnResupply | False | Boolean |  | Does this actor automatically take off after resupplying? |
| TakeOffOnCreation | True | Boolean |  | Does this actor automatically take off after creation? |
| CanForceLand | True | Boolean |  | Can this actor be given an explicit land order using the force-move modifier? |
| LandAltitude | 0c0 | 1D World Distance |  | Altitude at which the aircraft considers itself landed. |
| LandRange | 5c0 | 1D World Distance |  | Range to search for an alternative landing location if the ordered cell is blocked. |
| MaximumPitch | 28 | 1D World Angle |  | How fast this actor ascends or descends during horizontal movement. |
| AltitudeVelocity | 0c43 | 1D World Distance |  | How fast this actor ascends or descends when moving vertically only (vertical take off/landing or hovering towards CruiseAltitude). |
| TakeoffSounds |  | Collection of String |  | Sounds to play when the actor is taking off. |
| LandingSounds |  | Collection of String |  | Sounds to play when the actor is landing. |
| WaitDistanceFromResupplyBase | 3c0 | 1D World Distance |  | The distance of the resupply base that the aircraft will wait for its turn. |
| NumberOfTicksToVerifyAvailableAirport | 150 | Integer |  | The number of ticks that a airplane will wait to make a new search for an available airport. |
| PreviewFacing | 384 | 1D World Angle |  | Facing to use for actor previews (map editor, color picker, etc) |
| EditorFacingDisplayOrder | 3 | Integer |  | Display order for the facing slider in the map editor |
| RequireForceMoveCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition under which the regular (non-force) move cursor is disabled. |
| Cursor | move | String | CursorReference(0) | Cursor to display when a move order can be issued at target location. |
| BlockedCursor | move-blocked | String | CursorReference(0) | Cursor to display when a move order cannot be issued at target location. |
| EnterCursor | enter | String | CursorReference(0) | Cursor to display when able to land at target building. |
| EnterBlockedCursor | enter-blocked | String | CursorReference(0) | Cursor to display when unable to land at target building. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### AttackAircraft
Inherits from: [`AttackFollow`](#attackfollow), [`AttackBase`](#attackbase), [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`Aircraft`](#aircraft).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| AttackType | Default | AirAttackType |  | Attack behavior. Currently supported types are: Default: Attack while following the default movement rules. Hover: Hover, even if the Aircraft can't hover while idle. Strafe: Perform a fixed-length attack run on the target. |
| StrafeRunLength | 0c0 | 1D World Distance |  | Distance the strafing aircraft makes to a target before turning for another pass. When set to WDist.Zero this defaults to the maximum armament range. |
| AbortOnResupply | True | Boolean |  | Does this actor cancel its attack activity when it needs to resupply? Setting this to 'false' will make the actor resume attack after reloading. |
| OpportunityFire | True | Boolean |  | Automatically acquire and fire on targets of opportunity when not actively attacking. |
| PersistentTargeting | True | Boolean |  | Keep firing on targets even after attack order is cancelled |
| RangeMargin | 1c0 | 1D World Distance |  | Range to stay away from min and max ranges to give some leeway if the target starts moving. |
| Armaments | primary, secondary | Collection of String |  | Armament names |
| Cursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target. |
| OutsideRangeCursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target that is outside of range. |
| TargetLineColor | DC143C | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| AttackRequiresEnteringCell | False | Boolean |  | Does the attack type require the attacker to enter the target's cell? |
| TargetFrozenActors | False | Boolean |  | Allow firing into the fog to target frozen actors without requiring force-fire. |
| ForceFireIgnoresActors | False | Boolean |  | Force-fire mode ignores actors and targets the ground instead. |
| OutsideRangeRequiresForceFire | False | Boolean |  | Force-fire mode is required to enable targeting against targets outside of range. |
| Voice | Action | String | VoiceReference |  |
| FacingTolerance | 512 | 1D World Angle |  | Tolerance for attack angle. Range [0, 512], 512 covers 360 degrees. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### AttackBomber
Inherits from: [`AttackBase`](#attackbase), [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Armaments | primary, secondary | Collection of String |  | Armament names |
| Cursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target. |
| OutsideRangeCursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target that is outside of range. |
| TargetLineColor | DC143C | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| AttackRequiresEnteringCell | False | Boolean |  | Does the attack type require the attacker to enter the target's cell? |
| TargetFrozenActors | False | Boolean |  | Allow firing into the fog to target frozen actors without requiring force-fire. |
| ForceFireIgnoresActors | False | Boolean |  | Force-fire mode ignores actors and targets the ground instead. |
| OutsideRangeRequiresForceFire | False | Boolean |  | Force-fire mode is required to enable targeting against targets outside of range. |
| Voice | Action | String | VoiceReference |  |
| FacingTolerance | 512 | 1D World Angle |  | Tolerance for attack angle. Range [0, 512], 512 covers 360 degrees. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### FallsToEarth
**Causes aircraft husks that are spawned in the air to crash to the ground.**

Inherits from: [`Trait`](#trait).

Requires trait(s): [`Aircraft`](#aircraft).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Explosion | UnitExplode | String | WeaponReference | Explosion weapon that triggers when hitting ground. |
| MaximumSpinSpeed |  | 1D World Angle (optional) |  | Limit the maximum spin (in angle units per tick) that can be achieved while crashing. 0 disables spinning. Leave undefined for no limit. |
| Moves | False | Boolean |  | Does the aircraft (husk) move forward at aircraft speed? |
| Velocity | 0c43 | 1D World Distance |  | Velocity (per tick) at which aircraft falls to ground. |
### AmmoPool
**Actor has a limited amount of ammo, after using it all the actor must reload in some way.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Name | primary | String |  | Name of this ammo pool, used to link reload traits to this pool. |
| Armaments | primary, secondary | Collection of String |  | Name(s) of armament(s) that use this pool. |
| Ammo | 1 | Integer |  | How much ammo does this pool contain when fully loaded. |
| InitialAmmo | -1 | Integer |  | Initial ammo the actor is created with. Defaults to Ammo. |
| ReloadCount | 1 | Integer |  | How much ammo is reloaded after a certain period. |
| RearmSound |  | String |  | Sound to play for each reloaded ammo magazine. |
| ReloadDelay | 50 | Integer |  | Time to reload per ReloadCount on airfield etc. |
| AmmoCondition |  | String | GrantedConditionReference | The condition to grant to self for each ammo point in this pool. |
### AppearsOnMapPreview
**Render this actor when creating the minimap while saving the map.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Color | 00000000 | Color (RRGGBB[AA] notation) |  | Use this color to render the actor, instead of owner player color. |
| Terrain |  | String |  | Use this terrain color to render the actor, instead of owner player color. Overrides `Color` if both set. |
### Armament
**Allows you to attach weapons to the unit (use @IdentifierSuffix for > 1)**

Inherits from: [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`AttackBase`](#attackbase).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Name | primary | String |  |  |
| Weapon |  | String | WeaponReference, Require | Has to be defined in weapons.yaml as well. |
| Turret | primary | String |  | Which turret (if present) should this armament be assigned to. |
| FireDelay | 0 | Integer |  | Time (in frames) until the weapon can fire again. |
| LocalOffset |  | Collection of 3D World Vector |  | Muzzle position relative to turret or body, (forward, right, up) triples. If weapon Burst = 1, it cycles through all listed offsets, otherwise the offset corresponding to current burst is used. |
| LocalYaw |  | Collection of 1D World Angle |  | Muzzle yaw relative to turret or body. |
| Recoil | 0c0 | 1D World Distance |  | Move the turret backwards when firing. |
| RecoilRecovery | 0c9 | 1D World Distance |  | Recoil recovery per-frame |
| MuzzleSequence |  | String | SequenceReference(None) | Muzzle flash sequence to render |
| MuzzlePalette | effect | String | PaletteReference(False) | Palette to render Muzzle flash sequence in |
| ReloadingCondition |  | String | GrantedConditionReference | Condition to grant while reloading. |
| TargetRelationships | Enemy | PlayerRelationship |  |  |
| ForceTargetRelationships | Enemy, Neutral, Ally | PlayerRelationship |  |  |
| Cursor | attack | String | CursorReference(0) | Cursor to display when hovering over a valid target. |
| OutsideRangeCursor | attackoutsiderange | String | CursorReference(0) | Cursor to display when hovering over a valid target that is outside of range. |
| AmmoUsage | 1 | Integer |  | Ammo the weapon consumes per shot. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### Armor
**Used to define weapon efficiency modifiers with different percentages per Type.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Type |  | String |  |  |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### AttackCharges
**Actor must charge up its armaments before firing.**

Inherits from: [`AttackOmni`](#attackomni), [`AttackBase`](#attackbase), [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ChargeLevel | 25 | Integer |  | Amount of charge required to attack. |
| ChargeRate | 1 | Integer |  | Amount to increase the charge level each tick with a valid target. |
| DischargeRate | 1 | Integer |  | Amount to decrease the charge level each tick without a valid target. |
| ChargingCondition |  | String | GrantedConditionReference | The condition to grant to self while the charge level is greater than zero. |
| Armaments | primary, secondary | Collection of String |  | Armament names |
| Cursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target. |
| OutsideRangeCursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target that is outside of range. |
| TargetLineColor | DC143C | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| AttackRequiresEnteringCell | False | Boolean |  | Does the attack type require the attacker to enter the target's cell? |
| TargetFrozenActors | False | Boolean |  | Allow firing into the fog to target frozen actors without requiring force-fire. |
| ForceFireIgnoresActors | False | Boolean |  | Force-fire mode ignores actors and targets the ground instead. |
| OutsideRangeRequiresForceFire | False | Boolean |  | Force-fire mode is required to enable targeting against targets outside of range. |
| Voice | Action | String | VoiceReference |  |
| FacingTolerance | 512 | 1D World Angle |  | Tolerance for attack angle. Range [0, 512], 512 covers 360 degrees. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### AttackFollow
**Actor will follow units until in range to attack them.**

Inherits from: [`AttackBase`](#attackbase), [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| OpportunityFire | True | Boolean |  | Automatically acquire and fire on targets of opportunity when not actively attacking. |
| PersistentTargeting | True | Boolean |  | Keep firing on targets even after attack order is cancelled |
| RangeMargin | 1c0 | 1D World Distance |  | Range to stay away from min and max ranges to give some leeway if the target starts moving. |
| Armaments | primary, secondary | Collection of String |  | Armament names |
| Cursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target. |
| OutsideRangeCursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target that is outside of range. |
| TargetLineColor | DC143C | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| AttackRequiresEnteringCell | False | Boolean |  | Does the attack type require the attacker to enter the target's cell? |
| TargetFrozenActors | False | Boolean |  | Allow firing into the fog to target frozen actors without requiring force-fire. |
| ForceFireIgnoresActors | False | Boolean |  | Force-fire mode ignores actors and targets the ground instead. |
| OutsideRangeRequiresForceFire | False | Boolean |  | Force-fire mode is required to enable targeting against targets outside of range. |
| Voice | Action | String | VoiceReference |  |
| FacingTolerance | 512 | 1D World Angle |  | Tolerance for attack angle. Range [0, 512], 512 covers 360 degrees. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### AttackFrontal
**Unit got to face the target**

Inherits from: [`AttackBase`](#attackbase), [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Armaments | primary, secondary | Collection of String |  | Armament names |
| Cursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target. |
| OutsideRangeCursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target that is outside of range. |
| TargetLineColor | DC143C | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| AttackRequiresEnteringCell | False | Boolean |  | Does the attack type require the attacker to enter the target's cell? |
| TargetFrozenActors | False | Boolean |  | Allow firing into the fog to target frozen actors without requiring force-fire. |
| ForceFireIgnoresActors | False | Boolean |  | Force-fire mode ignores actors and targets the ground instead. |
| OutsideRangeRequiresForceFire | False | Boolean |  | Force-fire mode is required to enable targeting against targets outside of range. |
| Voice | Action | String | VoiceReference |  |
| FacingTolerance | 512 | 1D World Angle |  | Tolerance for attack angle. Range [0, 512], 512 covers 360 degrees. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### AttackGarrisoned
**Cargo can fire their weapons out of fire ports.**

Inherits from: [`AttackFollow`](#attackfollow), [`AttackBase`](#attackbase), [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`Cargo`](#cargo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| PortOffsets |  | Collection of 3D World Vector | Require | Fire port offsets in local coordinates. |
| PortYaws |  | Collection of 1D World Angle | Require | Fire port yaw angles. |
| PortCones |  | Collection of 1D World Angle | Require | Fire port yaw cone angle. |
| MuzzlePalette | effect | String | PaletteReference(False) |  |
| OpportunityFire | True | Boolean |  | Automatically acquire and fire on targets of opportunity when not actively attacking. |
| PersistentTargeting | True | Boolean |  | Keep firing on targets even after attack order is cancelled |
| RangeMargin | 1c0 | 1D World Distance |  | Range to stay away from min and max ranges to give some leeway if the target starts moving. |
| Armaments | primary, secondary | Collection of String |  | Armament names |
| Cursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target. |
| OutsideRangeCursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target that is outside of range. |
| TargetLineColor | DC143C | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| AttackRequiresEnteringCell | False | Boolean |  | Does the attack type require the attacker to enter the target's cell? |
| TargetFrozenActors | False | Boolean |  | Allow firing into the fog to target frozen actors without requiring force-fire. |
| ForceFireIgnoresActors | False | Boolean |  | Force-fire mode ignores actors and targets the ground instead. |
| OutsideRangeRequiresForceFire | False | Boolean |  | Force-fire mode is required to enable targeting against targets outside of range. |
| Voice | Action | String | VoiceReference |  |
| FacingTolerance | 512 | 1D World Angle |  | Tolerance for attack angle. Range [0, 512], 512 covers 360 degrees. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### AttackOmni
Inherits from: [`AttackBase`](#attackbase), [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Armaments | primary, secondary | Collection of String |  | Armament names |
| Cursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target. |
| OutsideRangeCursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target that is outside of range. |
| TargetLineColor | DC143C | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| AttackRequiresEnteringCell | False | Boolean |  | Does the attack type require the attacker to enter the target's cell? |
| TargetFrozenActors | False | Boolean |  | Allow firing into the fog to target frozen actors without requiring force-fire. |
| ForceFireIgnoresActors | False | Boolean |  | Force-fire mode ignores actors and targets the ground instead. |
| OutsideRangeRequiresForceFire | False | Boolean |  | Force-fire mode is required to enable targeting against targets outside of range. |
| Voice | Action | String | VoiceReference |  |
| FacingTolerance | 512 | 1D World Angle |  | Tolerance for attack angle. Range [0, 512], 512 covers 360 degrees. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### AttackTurreted
**Actor has a visual turret used to attack.**

Inherits from: [`AttackFollow`](#attackfollow), [`AttackBase`](#attackbase), [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`Turreted`](#turreted).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Turrets | primary | Collection of String |  | Turret names |
| OpportunityFire | True | Boolean |  | Automatically acquire and fire on targets of opportunity when not actively attacking. |
| PersistentTargeting | True | Boolean |  | Keep firing on targets even after attack order is cancelled |
| RangeMargin | 1c0 | 1D World Distance |  | Range to stay away from min and max ranges to give some leeway if the target starts moving. |
| Armaments | primary, secondary | Collection of String |  | Armament names |
| Cursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target. |
| OutsideRangeCursor |  | String | CursorReference(0) | Cursor to display when hovering over a valid target that is outside of range. |
| TargetLineColor | DC143C | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| AttackRequiresEnteringCell | False | Boolean |  | Does the attack type require the attacker to enter the target's cell? |
| TargetFrozenActors | False | Boolean |  | Allow firing into the fog to target frozen actors without requiring force-fire. |
| ForceFireIgnoresActors | False | Boolean |  | Force-fire mode ignores actors and targets the ground instead. |
| OutsideRangeRequiresForceFire | False | Boolean |  | Force-fire mode is required to enable targeting against targets outside of range. |
| Voice | Action | String | VoiceReference |  |
| FacingTolerance | 512 | 1D World Angle |  | Tolerance for attack angle. Range [0, 512], 512 covers 360 degrees. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### AttackMove
**Provides access to the attack-move command, which will make the actor automatically engage viable targets while moving to the destination.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Voice | Action | String | VoiceReference |  |
| TargetLineColor | FF4500 | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| AttackMoveCondition |  | String | GrantedConditionReference | The condition to grant to self while an attack-move is active. |
| AssaultMoveCondition |  | String | GrantedConditionReference | The condition to grant to self while an assault-move is active. |
| MoveIntoShroud | True | Boolean |  | Can the actor be ordered to move in to shroud? |
| AttackMoveCursor | attackmove | String | CursorReference(0) |  |
| AttackMoveBlockedCursor | attackmove-blocked | String | CursorReference(0) |  |
| AssaultMoveCursor | assaultmove | String | CursorReference(0) |  |
| AssaultMoveBlockedCursor | assaultmove-blocked | String | CursorReference(0) |  |
### AttackWander
**Will AttackMove to a random location within MoveRadius when idle. This conflicts with player orders and should only be added to animal creeps.**

Inherits from: [`Wanders`](#wanders), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`AttackMove`](#attackmove).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| WanderMoveRadius | 1 | Integer |  |  |
| ReduceMoveRadiusDelay | 5 | Integer |  | Number of ticks to wait before decreasing the effective move radius. |
| MinMoveDelay | 0 | Integer |  | Minimum amount of ticks the actor will sit idly before starting to wander. |
| MaxMoveDelay | 0 | Integer |  | Maximum amount of ticks the actor will sit idly before starting to wander. |
| AvoidTerrainTypes |  | Set of String |  | The terrain types that this actor should avoid wandering on to. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### AutoCarryable
**Can be carried by units with the trait `Carryall`.**

Inherits from: [`Carryable`](#carryable), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| MinDistance | 6c0 | 1D World Distance |  | Required distance away from destination before requesting a pickup. Default is 6 cells. |
| ReservedCondition |  | String | GrantedConditionReference | The condition to grant to self while a carryall has been reserved. |
| CarriedCondition |  | String | GrantedConditionReference | The condition to grant to self while being carried. |
| LockedCondition |  | String | GrantedConditionReference | The condition to grant to self while being locked for carry. |
| LocalOffset | 0,0,0 | 3D World Vector |  | Carryall attachment point relative to body. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### AutoCarryall
**Automatically transports harvesters with the Carryable trait between resource fields and refineries.**

Inherits from: [`Carryall`](#carryall), [`Trait`](#trait).

Requires trait(s): [`Aircraft`](#aircraft), [`BodyOrientation`](#bodyorientation).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| InitialActor |  | String | ActorReference(OpenRA.Mods.Common.Traits.CarryableInfo, OpenRA.Mods.Common, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null) | Actor type that is initially spawned into this actor. |
| BeforeLoadDelay | 0 | Integer |  | Delay (in ticks) on the ground while attaching an actor to the carryall. |
| BeforeUnloadDelay | 0 | Integer |  | Delay (in ticks) on the ground while detaching an actor from the carryall. |
| LocalOffset | 0,0,0 | 3D World Vector |  | Carryable attachment point relative to body. |
| DropRange | 5c0 | 1D World Distance |  | Radius around the target drop location that are considered if the target tile is blocked. |
| UnloadCursor | deploy | String | CursorReference(0) | Cursor to display when able to unload the passengers. |
| UnloadBlockedCursor | deploy-blocked | String | CursorReference(0) | Cursor to display when unable to unload the passengers. |
| AllowDropOff | False | Boolean |  | Allow moving and unloading with one order using force-move |
| DropOffCursor | ability | String | CursorReference(0) | Cursor to display when able to drop off the passengers at location. |
| DropOffBlockedCursor | move-blocked | String | CursorReference(0) | Cursor to display when unable to drop off the passengers at location. |
| PickUpCursor | ability | String | CursorReference(0) | Cursor to display when picking up the passengers. |
| CarryCondition |  | String | GrantedConditionReference | Condition to grant to the Carryall while it is carrying something. |
| CarryableConditions |  | Dictionary with Key: String, Value: String | ActorReference(None) | Conditions to grant when a specified actor is being carried. A dictionary of [actor name]: [condition]. |
| Voice | Action | String | VoiceReference |  |
| TargetLineColor | FFFF00 | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
### AutoTarget
**The actor will automatically engage the enemy when it is in range.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`AttackBase`](#attackbase).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| AllowMovement | True | Boolean |  | It will try to hunt down the enemy if it is set to AttackAnything. |
| AllowTurning | True | Boolean |  | It will try to pivot to face the enemy if stance is not HoldFire. |
| ScanOnIdle | True | Boolean |  | Scan for new targets when idle. |
| ScanRadius | -1 | Integer |  | Set to a value >1 to override weapons maximum range for this. |
| InitialStanceAI | AttackAnything | UnitStance |  | Possible values are HoldFire, ReturnFire, Defend and AttackAnything. Used for computer-controlled players, both Lua-scripted and regular Skirmish AI alike. |
| InitialStance | Defend | UnitStance |  | Possible values are HoldFire, ReturnFire, Defend and AttackAnything. Used for human players. |
| HoldFireCondition |  | String | GrantedConditionReference | The condition to grant to self while in the HoldFire stance. |
| ReturnFireCondition |  | String | GrantedConditionReference | The condition to grant to self while in the ReturnFire stance. |
| DefendCondition |  | String | GrantedConditionReference | The condition to grant to self while in the Defend stance. |
| AttackAnythingCondition |  | String | GrantedConditionReference | The condition to grant to self while in the AttackAnything stance. |
| EnableStances | True | Boolean |  | Allow the player to change the unit stance. |
| MinimumScanTimeInterval | 3 | Integer |  | Ticks to wait until next AutoTarget: attempt. |
| MaximumScanTimeInterval | 8 | Integer |  | Ticks to wait until next AutoTarget: attempt. |
| EditorStanceDisplayOrder | 1 | Integer |  | Display order for the stance dropdown in the map editor |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### AutoTargetPriority
**Specifies the target types and relative priority used by AutoTarget to decide what to target.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`AutoTarget`](#autotarget).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ValidTargets | Ground, Water, Air | Collection of TargetableType |  | Target types that can be AutoTargeted. |
| InvalidTargets |  | Collection of TargetableType |  | Target types that can't be AutoTargeted. Overrules ValidTargets. |
| ValidRelationships | Enemy, Neutral, Ally | PlayerRelationship |  | Relationships between actor's and target's owner needed for AutoTargeting. |
| Priority | 1 | Integer |  | ValidTargets with larger priorities will be AutoTargeted before lower priorities. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### BlocksProjectiles
**This actor blocks bullets and missiles with 'Blockable' property.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Height | 1c0 | 1D World Distance |  |  |
| ValidRelationships | Enemy, Neutral, Ally | PlayerRelationship |  | Determines what projectiles to block based on their allegiance to the wall owner. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### BodyOrientation
Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| QuantizedFacings | -1 | Integer |  | Number of facings for gameplay calculations. -1 indicates auto-detection from another trait. |
| CameraPitch | 113 | 1D World Angle |  | Camera pitch for rotation calculations. |
| UseClassicPerspectiveFudge | True | Boolean |  | Fudge the coordinate system angles to simulate non-top-down perspective in mods with square cells. |
### BaseBuilderBotModule
**Manages AI base construction.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ConstructionYardTypes |  | Set of String |  | Tells the AI what building types are considered construction yards. |
| VehiclesFactoryTypes |  | Set of String |  | Tells the AI what building types are considered vehicle production facilities. |
| RefineryTypes |  | Set of String |  | Tells the AI what building types are considered refineries. |
| PowerTypes |  | Set of String |  | Tells the AI what building types are considered power plants. |
| BarracksTypes |  | Set of String |  | Tells the AI what building types are considered infantry production facilities. |
| ProductionTypes |  | Set of String |  | Tells the AI what building types are considered production facilities. |
| NavalProductionTypes |  | Set of String |  | Tells the AI what building types are considered naval production facilities. |
| SiloTypes |  | Set of String |  | Tells the AI what building types are considered silos (resource storage). |
| DefenseTypes |  | Set of String |  | Tells the AI what building types are considered defenses. |
| BuildingQueues | Building | Set of String |  | Production queues AI uses for buildings. |
| DefenseQueues | Defense | Set of String |  | Production queues AI uses for defenses. |
| MinBaseRadius | 2 | Integer |  | Minimum distance in cells from center of the base when checking for building placement. |
| MaxBaseRadius | 20 | Integer |  | Radius in cells around the center of the base to expand. |
| MinimumExcessPower | 0 | Integer |  | Minimum excess power the AI should try to maintain. |
| MaximumExcessPower | 0 | Integer |  | The targeted excess power the AI tries to maintain cannot rise above this. |
| ExcessPowerIncrement | 0 | Integer |  | Increase maintained excess power by this amount for every ExcessPowerIncreaseThreshold of base buildings. |
| ExcessPowerIncreaseThreshold | 1 | Integer |  | Increase maintained excess power by ExcessPowerIncrement for every N base buildings. |
| InititalMinimumRefineryCount | 1 | Integer |  | Number of refineries to build before building a barracks. |
| AdditionalMinimumRefineryCount | 1 | Integer |  | Number of refineries to build additionally after building a barracks. |
| StructureProductionInactiveDelay | 125 | Integer |  | Additional delay (in ticks) between structure production checks when there is no active production. StructureProductionRandomBonusDelay is added to this. |
| StructureProductionActiveDelay | 25 | Integer |  | Additional delay (in ticks) added between structure production checks when actively building things. Note: this should be at least as large as the typical order latency to avoid duplicated build choices. |
| StructureProductionRandomBonusDelay | 10 | Integer |  | A random delay (in ticks) of up to this is added to active/inactive production delays. |
| StructureProductionResumeDelay | 1500 | Integer |  | Delay (in ticks) until retrying to build structure after the last 3 consecutive attempts failed. |
| MaximumFailedPlacementAttempts | 3 | Integer |  | After how many failed attempts to place a structure should AI give up and wait for StructureProductionResumeDelay before retrying. |
| MaxResourceCellsToCheck | 3 | Integer |  | How many randomly chosen cells with resources to check when deciding refinery placement. |
| CheckForNewBasesDelay | 1500 | Integer |  | Delay (in ticks) until rechecking for new BaseProviders. |
| PlaceDefenseTowardsEnemyChance | 100 | Integer |  | Chance that the AI will place the defenses in the direction of the closest enemy building. |
| MinimumDefenseRadius | 5 | Integer |  | Minimum range at which to build defensive structures near a combat hotspot. |
| MaximumDefenseRadius | 20 | Integer |  | Maximum range at which to build defensive structures near a combat hotspot. |
| NewProductionCashThreshold | 5000 | Integer |  | Try to build another production building if there is too much cash. |
| RallyPointScanRadius | 8 | Integer |  | Radius in cells around a factory scanned for rally points by the AI. |
| CheckForWaterRadius | 8 | Integer |  | Radius in cells around each building with ProvideBuildableArea to check for a 3x3 area of water where naval structures can be built. Should match maximum adjacency of naval structures. |
| WaterTerrainTypes | Water | Set of String |  | Terrain types which are considered water for base building purposes. |
| BuildingFractions |  | Dictionary with Key: String, Value: Integer |  | What buildings to the AI should build. What integer percentage of the total base must be this type of building. |
| BuildingLimits |  | Dictionary with Key: String, Value: Integer |  | What buildings should the AI have a maximum limit to build. |
| BuildingDelays |  | Dictionary with Key: String, Value: Integer |  | When should the AI start building specific buildings. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### BuildingRepairBotModule
**Manages AI repairing base buildings.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### CaptureManagerBotModule
**Manages AI capturing logic.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| CapturingActorTypes |  | Set of String |  | Actor types that can capture other actors (via `Captures`). Leave this empty to disable capturing. |
| CapturableActorTypes |  | Set of String |  | Actor types that can be targeted for capturing. Leave this empty to include all actors. |
| MinimumCaptureDelay | 375 | Integer |  | Minimum delay (in ticks) between trying to capture with CapturingActorTypes. |
| MaximumCaptureTargetOptions | 10 | Integer |  | Maximum number of options to consider for capturing. If a value less than 1 is given 1 will be used instead. |
| CheckCaptureTargetsForVisibility | True | Boolean |  | Should visibility (Shroud, Fog, Cloak, etc) be considered when searching for capturable targets? |
| CapturableRelationships | Enemy, Neutral | PlayerRelationship |  | Player relationships that capturers should attempt to target. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### HarvesterBotModule
**Put this on the Player actor. Manages bot harvesters to ensure they always continue harvesting as long as there are resources on the map.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| HarvesterTypes |  | Set of String |  | Actor types that are considered harvesters. If harvester count drops below RefineryTypes count, a new harvester is built. Leave empty to disable harvester replacement. Currently only needed by harvester replacement system. |
| RefineryTypes |  | Set of String |  | Actor types that are counted as refineries. Currently only needed by harvester replacement system. |
| ScanForIdleHarvestersInterval | 50 | Integer |  | Interval (in ticks) between giving out orders to idle harvesters. |
| HarvesterEnemyAvoidanceRadius | 8c0 | 1D World Distance |  | Avoid enemy actors nearby when searching for a new resource patch. Should be somewhere near the max weapon range. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### McvManagerBotModule
**Manages AI MCVs.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| McvTypes |  | Set of String |  | Actor types that are considered MCVs (deploy into base builders). |
| ConstructionYardTypes |  | Set of String |  | Actor types that are considered construction yards (base builders). |
| McvFactoryTypes |  | Set of String |  | Actor types that are able to produce MCVs. |
| MinimumConstructionYardCount | 1 | Integer |  | Try to maintain at least this many ConstructionYardTypes, build an MCV if number is below this. |
| ScanForNewMcvInterval | 20 | Integer |  | Delay (in ticks) between looking for and giving out orders to new MCVs. |
| MinBaseRadius | 2 | Integer |  | Minimum distance in cells from center of the base when checking for MCV deployment location. |
| MaxBaseRadius | 20 | Integer |  | Maximum distance in cells from center of the base when checking for MCV deployment location. Only applies if RestrictMCVDeploymentFallbackToBase is enabled and there's at least one construction yard. |
| RestrictMCVDeploymentFallbackToBase | True | Boolean |  | Should deployment of additional MCVs be restricted to MaxBaseRadius if explicit deploy locations are missing or occupied? |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### SquadManagerBotModule
**Manages AI squads.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| NavalUnitsTypes |  | Set of String |  | Actor types that are valid for naval squads. |
| AirUnitsTypes |  | Set of String |  | Actor types that are excluded from ground attacks. |
| ExcludeFromSquadsTypes |  | Set of String |  | Actor types that should generally be excluded from attack squads. |
| ConstructionYardTypes |  | Set of String |  | Actor types that are considered construction yards (base builders). |
| NavalProductionTypes |  | Set of String |  | Enemy building types around which to scan for targets for naval squads. |
| ProtectionTypes |  | Set of String |  | Own actor types that are prioritized when defending. |
| SquadSize | 8 | Integer |  | Minimum number of units AI must have before attacking. |
| SquadSizeRandomBonus | 30 | Integer |  | Random number of up to this many units is added to squad size when creating an attack squad. |
| AssignRolesInterval | 50 | Integer |  | Delay (in ticks) between giving out orders to units. |
| RushInterval | 600 | Integer |  | Delay (in ticks) between attempting rush attacks. |
| AttackForceInterval | 75 | Integer |  | Delay (in ticks) between updating squads. |
| MinimumAttackForceDelay | 0 | Integer |  | Minimum delay (in ticks) between creating squads. |
| RushAttackScanRadius | 15 | Integer |  | Radius in cells around enemy BaseBuilder (Construction Yard) where AI scans for targets to rush. |
| ProtectUnitScanRadius | 15 | Integer |  | Radius in cells around the base that should be scanned for units to be protected. |
| MaxBaseRadius | 20 | Integer |  | Maximum distance in cells from center of the base when checking for MCV deployment location. Only applies if RestrictMCVDeploymentFallbackToBase is enabled and there's at least one construction yard. |
| IdleScanRadius | 10 | Integer |  | Radius in cells that squads should scan for enemies around their position while idle. |
| DangerScanRadius | 10 | Integer |  | Radius in cells that squads should scan for danger around their position to make flee decisions. |
| AttackScanRadius | 12 | Integer |  | Radius in cells that attack squads should scan for enemies around their position when trying to attack. |
| ProtectionScanRadius | 8 | Integer |  | Radius in cells that protecting squads should scan for enemies around their position. |
| IgnoredEnemyTargetTypes |  | Collection of TargetableType |  | Enemy target types to never target. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### SupportPowerBotModule
**Manages bot support power handling.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`SupportPowerManager`](#supportpowermanager).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Decisions |  | Collection of SupportPowerDecision |  | Tells the AI how to use its support powers. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### UnitBuilderBotModule
**Controls AI unit production.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| IdleBaseUnitsMaximum | 12 | Integer |  | Only produce units as long as there are less than this amount of units idling inside the base. |
| UnitQueues | Vehicle, Infantry, Plane, Ship, Aircraft | Set of String |  | Production queues AI uses for producing units. |
| UnitsToBuild |  | Dictionary with Key: String, Value: Integer |  | What units to the AI should build. What relative share of the total army must be this type of unit. |
| UnitLimits |  | Dictionary with Key: String, Value: Integer |  | What units should the AI have a maximum limit to train. |
| UnitDelays |  | Dictionary with Key: String, Value: Integer |  | When should the AI start train specific units. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### Buildable
Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Prerequisites |  | Collection of String |  | The prerequisite names that must be available before this can be built. This can be prefixed with ! to invert the prerequisite (disabling production if the prerequisite is available) and/or ~ to hide the actor from the production palette if the prerequisite is not available. Prerequisites are granted by actors with the ProvidesPrerequisite trait. |
| Queue |  | Set of String |  | Production queue(s) that can produce this. |
| BuildAtProductionType |  | String |  | Override the production structure type (from the Production Produces list) that this unit should be built at. |
| BuildLimit | 0 | Integer |  | Disable production when there are more than this many of this actor on the battlefield. Set to 0 to disable. |
| ForceFaction |  | String |  | Force a specific faction variant, overriding the faction of the producing actor. |
| Icon | icon | String | SequenceReference(None) | Sequence of the actor that contains the icon. |
| IconPalette | chrome | String | PaletteReference(IconPaletteIsPlayerPalette) | Palette used for the production icon. |
| IconPaletteIsPlayerPalette | False | Boolean |  | Custom palette is a player palette BaseName |
| BuildDuration | -1 | Integer |  | Base build time in frames (-1 indicates to use the unit's Value). |
| BuildDurationModifier | 60 | Integer |  | Percentage modifier to apply to the build duration. |
| BuildPaletteOrder | 9999 | Integer |  | Sort order for the production palette. Smaller numbers are presented earlier. |
| Description |  | String |  | Text shown in the production tooltip. |
### ActorPreviewPlaceBuildingPreview
**Creates a building placement preview based on the map editor actor preview.**

Inherits from: [`FootprintPlaceBuildingPreview`](#footprintplacebuildingpreview), [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Animated | True | Boolean |  | Enable the building's idle animation. |
| PreviewAlpha | 1 | Real Number |  | Custom opacity to apply to the actor preview. |
| FootprintUnderPreview | Valid, LineBuild | PlaceBuildingCellType |  | Footprint types to draw underneath the actor preview. |
| FootprintOverPreview | Invalid | PlaceBuildingCellType |  | Footprint types to draw above the actor preview. |
| Palette | terrain | String | PaletteReference(False) | Palette to use for rendering the placement sprite. |
| FootprintAlpha | 1 | Real Number |  | Custom opacity to apply to the placement sprite. |
| LineBuildFootprintAlpha | 1 | Real Number |  | Custom opacity to apply to the line-build placement sprite. |
### BaseBuilding
**Tag trait for construction yard and MCVs. Used by the cycle bases hotkey to identify actors.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

### BaseProvider
**Limits the zone where buildings can be constructed to a radius around this actor.**

Inherits from: [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Range | 10c0 | 1D World Distance |  |  |
| Cooldown | 0 | Integer |  |  |
| InitialDelay | 0 | Integer |  |  |
| CircleReadyColor | FFFFFF80 | Color (RRGGBB[AA] notation) |  | Range circle color when operational. |
| CircleBlockedColor | FF000080 | Color (RRGGBB[AA] notation) |  | Range circle color when inactive. |
| CircleWidth | 1 | Real Number |  | Range circle line width. |
| CircleBorderColor | 00000060 | Color (RRGGBB[AA] notation) |  | Range circle border color. |
| CircleBorderWidth | 3 | Real Number |  | Range circle border width. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### Bridge
Inherits from: [`Trait`](#trait).

Requires trait(s): [`Building`](#building), [`Health`](#health).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Long | False | Boolean |  |  |
| RepairPropagationDelay | 20 | Integer |  | Delay (in ticks) between repairing adjacent spans in long bridges |
| Template | 0 | UInt16 |  |  |
| DamagedTemplate | 0 | UInt16 |  |  |
| DestroyedTemplate | 0 | UInt16 |  |  |
| DestroyedPlusNorthTemplate | 0 | UInt16 |  |  |
| DestroyedPlusSouthTemplate | 0 | UInt16 |  |  |
| DestroyedPlusBothTemplate | 0 | UInt16 |  |  |
| ShorePieces | br1, br2 | Collection of String |  |  |
| NorthOffset |  | Collection of Integer |  |  |
| SouthOffset |  | Collection of Integer |  |  |
| DemolishWeapon | Demolish | String | WeaponReference | The name of the weapon to use when demolishing the bridge |
| DamageTypes |  | Collection of DamageType |  | Types of damage that this bridge causes to units over/in path of it while being destroyed/repaired. Leave empty for no damage types. |
### BridgeHut
**Allows bridges to be targeted for demolition and repair.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Types | GroundLevelBridge | Collection of String |  | Bridge types to act on |
| NeighbourOffsets |  | Collection of 2D Cell Vector |  | Offsets to look for adjacent bridges to act on |
| RepairPropagationDelay | 20 | Integer |  | Delay between each segment repair step |
| DemolishPropagationDelay | 5 | Integer |  | Delay between each segment demolish step |
| RequireForceAttackForHeal | False | Boolean |  | Hide the repair cursor if the bridge is only damaged (not destroyed) |
### BridgePlaceholder
**Placeholder actor used for dead segments and bridge end ramps.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Type | GroundLevelBridge | String |  |  |
| DamageState | Undamaged | DamageState |  |  |
| ReplaceWithActor |  | String | ActorReference(None) | Actor type to replace with on repair. |
| NeighbourOffsets |  | Collection of 2D Cell Vector |  |  |
### Building
Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| TerrainTypes |  | Set of String |  | Where you are allowed to place the building (Water, Clear, ...) |
| Footprint |  | Dictionary with Key: 2D Cell Vector, Value: FootprintCellType |  | x means cell is blocked, capital X means blocked but not counting as targetable,  = means part of the footprint but passable, _ means completely empty. |
| Dimensions | 1,1 | 2D Cell Vector |  |  |
| LocalCenterOffset | 0,0,0 | 3D World Vector |  | Shift center of the actor by this offset. |
| RequiresBaseProvider | False | Boolean |  |  |
| AllowInvalidPlacement | False | Boolean |  |  |
| AllowPlacementOnResources | False | Boolean |  |  |
| RemoveSmudgesOnBuild | True | Boolean |  | Clear smudges from underneath the building footprint. |
| RemoveSmudgesOnSell | True | Boolean |  | Clear smudges from underneath the building footprint on sell. |
| RemoveSmudgesOnTransform | True | Boolean |  | Clear smudges from underneath the building footprint on transform. |
| BuildSounds |  | Collection of String |  |  |
| UndeploySounds |  | Collection of String |  |  |
### BuildingInfluence
**A dictionary of buildings placed on the map. Attach this to the world actor.**

Inherits from: [`Trait`](#trait).

### Exit
**Where the unit should leave the building. Multiples are allowed if IDs are added: Exit@2, ...**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| SpawnOffset | 0,0,0 | 3D World Vector |  | Offset at which that the exiting actor is spawned relative to the center of the producing actor. |
| ExitCell | 0,0 | 2D Cell Vector |  | Cell offset where the exiting actor enters the ActorMap relative to the topleft cell of the producing actor. |
| Facing |  | 1D World Angle (optional) |  |  |
| ProductionTypes |  | Set of String |  | Type tags on this exit. |
| ExitDelay | 0 | Integer |  | Number of ticks to wait before moving into the world. |
| Priority | 1 | Integer |  | Exits with larger priorities will be used before lower priorities. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### FootprintPlaceBuildingPreview
**Creates a building placement preview showing only the building footprint.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Palette | terrain | String | PaletteReference(False) | Palette to use for rendering the placement sprite. |
| FootprintAlpha | 1 | Real Number |  | Custom opacity to apply to the placement sprite. |
| LineBuildFootprintAlpha | 1 | Real Number |  | Custom opacity to apply to the line-build placement sprite. |
### FreeActor
**Player receives a unit for free once the building is placed. This also works for structures. If you want more than one unit to appear copy this section and assign IDs like FreeActor@2, ...**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Actor |  | String | ActorReference(None), Require | Name of the actor. |
| SpawnOffset | 0,0 | 2D Cell Vector |  | Offset relative to the top-left cell of the building. |
| Facing | 0 | 1D World Angle |  | Which direction the unit should face. |
| AllowRespawn | False | Boolean |  | Whether another actor should spawn upon re-enabling the trait. |
| EditorFreeActorDisplayOrder | 4 | Integer |  | Display order for the free actor checkbox in the map editor |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### FreeActorWithDelivery
**Player receives a unit for free once the building is placed. If you want more than one unit to be delivered, copy this section and assign IDs like FreeActorWithDelivery@2, ...**

Inherits from: [`FreeActor`](#freeactor), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| DeliveringActor |  | String | ActorReference(None), Require | Name of the delivering actor. This actor must have the `Carryall` trait |
| SpawnLocation | 0,0 | 2D Cell Position |  | Cell coordinates for spawning the delivering actor. If left blank, the closest edge cell will be chosen. |
| DeliveryOffset | 0,0 | 2D Cell Vector |  | Offset relative to the top-left cell of the building. |
| DeliveryRange | 0c0 | 1D World Distance |  | Range to search for an alternative delivery location if the DeliveryOffset cell is blocked. |
| Actor |  | String | ActorReference(None), Require | Name of the actor. |
| SpawnOffset | 0,0 | 2D Cell Vector |  | Offset relative to the top-left cell of the building. |
| Facing | 0 | 1D World Angle |  | Which direction the unit should face. |
| AllowRespawn | False | Boolean |  | Whether another actor should spawn upon re-enabling the trait. |
| EditorFreeActorDisplayOrder | 4 | Integer |  | Display order for the free actor checkbox in the map editor |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### Gate
**Will open and be passable for actors that appear friendly when there are no enemies in range.**

Inherits from: [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`Building`](#building).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| OpeningSound |  | String |  |  |
| ClosingSound |  | String |  |  |
| CloseDelay | 150 | Integer |  | Ticks until the gate closes. |
| TransitionDelay | 33 | Integer |  | Ticks until the gate is considered open. |
| BlocksProjectilesHeight | 0c640 | 1D World Distance |  | Blocks bullets scaled to open value. |
| BlocksProjectilesValidRelationships | Enemy, Neutral, Ally | PlayerRelationship |  | Determines what projectiles to block based on their allegiance to the gate owner. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### GivesBuildableArea
**This actor allows placement of other actors with 'RequiresBuildableArea' trait around it.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| AreaTypes |  | Set of String | Require | Types of buildable area this actor gives. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### GroundLevelBridge
**Bridge actor that can't be passed underneath.**

Inherits from: [`Trait`](#trait).

Requires trait(s): [`Building`](#building).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| TerrainType | Bridge | String |  |  |
| Type | GroundLevelBridge | String |  |  |
| NeighbourOffsets |  | Collection of 2D Cell Vector |  |  |
| DemolishWeapon | Demolish | String | WeaponReference | The name of the weapon to use when demolishing the bridge |
| DamageTypes |  | Collection of DamageType |  | Types of damage that this bridge causes to units over/in path of it while being destroyed/repaired. Leave empty for no damage types. |
### LegacyBridgeHut
**Allows bridges to be targeted for demolition and repair.**

Inherits from: [`Trait`](#trait).

### LineBuild
**Place the second actor in line to build more of the same at once (used for walls).**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Range | 5 | Integer |  | The maximum allowed length of the line. |
| NodeTypes | wall | Set of String |  | LineBuildNode 'Types' to attach to. |
| SegmentType |  | String | ActorReference(OpenRA.Mods.Common.Traits.LineBuildInfo, OpenRA.Mods.Common, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null) | Actor type for line-built segments (defaults to same actor). |
| SegmentsRequireNode | False | Boolean |  | Delete generated segments when destroyed or sold. |
### LineBuildNode
**LineBuild actors attach to LineBuildNodes.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Types | wall | Set of String |  | This actor is of LineBuild 'NodeType'... |
| Connections | 1,0, 0,1, -1,0, 0,-1 | Collection of 2D Cell Vector |  | Cells (outside the footprint) that contain cells that can connect to this actor. |
### PlaceBuildingVariants
**Place a different building when PlaceBuilding's ToggleVariantKey hotkey is pressed while the PlaceBuildingOrderGenerator is active.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

Requires trait(s): [`Buildable`](#buildable), [`Building`](#building).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Actors |  | Collection of String | Require, ActorReference(OpenRA.Mods.Common.Traits.BuildingInfo, OpenRA.Mods.Common, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null) | Variant actors that can be cycled between when placing a structure. |
| Facings |  | Collection of 1D World Angle |  | Facing of the non-variant actor, followed by facings for each variant actor. The length equals the length of Actors + 1. |
### PrimaryBuilding
**Used together with ClassicProductionQueue.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| PrimaryCondition |  | String | GrantedConditionReference | The condition to grant to self while this is the primary building. |
| SelectionNotification |  | String | NotificationReference(Speech) | Speech notification to play when selecting a primary building. |
| SelectionTextNotification |  | String |  | Text notification to display when selecting a primary building. |
| ProductionQueues |  | Collection of String |  | List of production queues for which the primary flag should be set. If empty, the list given in the `Produces` property of the `Production` trait will be used. |
| Cursor | deploy | String | CursorReference(0) | Cursor to display when setting the primary building. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### ProductionAirdrop
**Deliver the unit in production via skylift.**

Inherits from: [`Production`](#production), [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ReadyAudio | Reinforce | String | NotificationReference(Speech) | Speech notification to play when a unit is delivered. |
| ReadyTextNotification |  | String |  | Text notification to display when a unit is delivered. |
| ActorType |  | String | Require, ActorReference(OpenRA.Mods.Common.Traits.AircraftInfo, OpenRA.Mods.Common, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null) | Cargo aircraft used for delivery. Must have the `Aircraft` trait. |
| BaselineSpawn | False | Boolean |  | The cargo aircraft will spawn at the player baseline (map edge closest to the player spawn) |
| Facing | 256 | 1D World Angle |  | Direction the aircraft should face to land. |
| Produces |  | Collection of String | Require | e.g. Infantry, Vehicles, Aircraft, Buildings |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### RallyPoint
**Used to waypoint units after production or repair is finished.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Image | rallypoint | String |  |  |
| LineWidth | 1 | Integer |  | Width (in pixels) of the rallypoint line. |
| FlagSequence | flag | String | SequenceReference(Image) |  |
| CirclesSequence | circles | String | SequenceReference(Image) |  |
| Cursor | ability | String | CursorReference(0) | Cursor to display when rally point can be set. |
| Palette | player | String | PaletteReference(IsPlayerPalette) | Custom indicator palette name |
| IsPlayerPalette | True | Boolean |  | Custom palette is a player palette BaseName |
| Path |  | Collection of 2D Cell Vector |  | A list of 0 or more offsets defining the initial rally point path. |
| Notification |  | String | NotificationReference(Speech) | Speech notification to play when setting a new rallypoint. |
| TextNotification |  | String |  | Text notification to display when setting a new rallypoint. |
| ForceSetType |  | String |  | Used to group equivalent actors to allow force-setting a rallypoint (e.g. for Primary production). |
### Refinery
Inherits from: [`Trait`](#trait).

Requires trait(s): [`WithSpriteBody`](#withspritebody).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| DockAngle | 0 | 1D World Angle |  | Actual harvester facing when docking. |
| DockOffset | 0,0 | 2D Cell Vector |  | Docking cell relative to top-left cell. |
| IsDragRequired | False | Boolean |  | Does the refinery require the harvester to be dragged in? |
| DragOffset | 0,0,0 | 3D World Vector |  | Vector by which the harvester will be dragged when docking. |
| DragLength | 0 | Integer |  | In how many steps to perform the dragging? |
| UseStorage | True | Boolean |  | Store resources in silos. Adds cash directly without storing if set to false. |
| DiscardExcessResources | False | Boolean |  | Discard resources once silo capacity has been reached. |
| ShowTicks | True | Boolean |  |  |
| TickLifetime | 30 | Integer |  |  |
| TickVelocity | 2 | Integer |  |  |
| TickRate | 10 | Integer |  |  |
### RepairableBuilding
**Building can be repaired by the repair button.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| RepairPercent | 20 | Integer |  | Cost to fully repair the actor as a percent of its value. |
| RepairInterval | 24 | Integer |  | Number of ticks between each repair step. |
| RepairStep | 7 | Integer |  | The maximum amount of HP to repair each step. |
| RepairDamageTypes |  | Collection of DamageType |  | Damage types used for the repair. |
| RepairBonuses | 100, 150, 175, 200, 220, 240, 260, 280, 300 | Collection of Integer |  | The percentage repair bonus applied with increasing numbers of repairers. |
| CancelWhenDisabled | False | Boolean |  | Cancel the repair state when the trait is disabled. |
| PlayerExperience | 0 | Integer |  | Experience gained by a player for repairing structures of allied players. |
| RepairCondition |  | String | GrantedConditionReference | The condition to grant to self while being repaired. |
| RepairingNotification |  | String | NotificationReference(Speech) |  |
| RepairingTextNotification |  | String |  |  |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### RequiresBuildableArea
**This actor requires another actor with 'GivesBuildableArea' trait around to be placed.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

Requires trait(s): [`Building`](#building).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| AreaTypes |  | Set of String | Require | Types of buildable are this actor requires. |
| Adjacent | 2 | Integer |  | Maximum range from the actor with 'GivesBuildableArea' this can be placed at. |
### Reservable
**Reserve landing places for aircraft.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

### SequencePlaceBuildingPreview
**Creates a building placement preview based on a defined sequence.**

Inherits from: [`FootprintPlaceBuildingPreview`](#footprintplacebuildingpreview), [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

Requires trait(s): [`RenderSprites`](#rendersprites).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Sequence | idle | String | SequenceReference(None) | Sequence name to use. |
| SequenceAlpha | 1 | Real Number |  | Custom opacity to apply to the sequence sprite. |
| FootprintUnderPreview | Valid, LineBuild | PlaceBuildingCellType |  | Footprint types to draw underneath the actor preview. |
| FootprintOverPreview | Invalid | PlaceBuildingCellType |  | Footprint types to draw above the actor preview. |
| Palette | terrain | String | PaletteReference(False) | Palette to use for rendering the placement sprite. |
| FootprintAlpha | 1 | Real Number |  | Custom opacity to apply to the placement sprite. |
| LineBuildFootprintAlpha | 1 | Real Number |  | Custom opacity to apply to the line-build placement sprite. |
### TransformsIntoAircraft
**Add to a building to expose a move cursor that triggers Transforms and issues a move order to the transformed actor.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`Transforms`](#transforms).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| MoveIntoShroud | True | Boolean |  | Can the actor be ordered to move in to shroud? |
| DockActors |  | Set of String | ActorReference(None), Require |  |
| Voice | Action | String | VoiceReference |  |
| RequiresForceMove | False | Boolean |  | Require the force-move modifier to display the move cursor. |
| Cursor | move | String | CursorReference(0) | Cursor to display when a move order can be issued at target location. |
| BlockedCursor | move-blocked | String | CursorReference(0) | Cursor to display when a move order cannot be issued at target location. |
| EnterCursor | enter | String | CursorReference(0) | Cursor to display when able to land at target building. |
| EnterBlockedCursor | enter-blocked | String | CursorReference(0) | Cursor to display when unable to land at target building. |
| TargetLineColor | 008000 | Color (RRGGBB[AA] notation) |  | Color to use for the target line for regular move orders. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### TransformsIntoEntersTunnels
**Add to a building to expose a move cursor that triggers Transforms and issues an enter tunnel order to the transformed actor.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`Transforms`](#transforms).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| EnterCursor | enter | String | CursorReference(0) | Cursor to display when able to enter target tunnel. |
| EnterBlockedCursor | enter-blocked | String | CursorReference(0) | Cursor to display when unable to enter target tunnel. |
| TargetLineColor | 008000 | Color (RRGGBB[AA] notation) |  | Color to use for the target line while in tunnels. |
| Voice | Action | String | VoiceReference |  |
| RequiresForceMove | False | Boolean |  | Require the force-move modifier to display the enter cursor. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### TransformsIntoMobile
**Add to a building to expose a move cursor that triggers Transforms and issues a move order to the transformed actor.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`Transforms`](#transforms).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Locomotor |  | String | LocomotorReference, Require | Locomotor used by the transformed actor. Must be defined on the World actor. |
| Cursor | move | String | CursorReference(0) | Cursor to display when a move order can be issued at target location. |
| TerrainCursors |  | Dictionary with Key: String, Value: String | CursorReference(2) | Cursor overrides to display for specific terrain types. A dictionary of [terrain type]: [cursor name]. |
| BlockedCursor | move-blocked | String | CursorReference(0) | Cursor to display when a move order cannot be issued at target location. |
| Voice | Action | String | VoiceReference |  |
| TargetLineColor | 008000 | Color (RRGGBB[AA] notation) |  | Color to use for the target line for regular move orders. |
| RequiresForceMove | False | Boolean |  | Require the force-move modifier to display the move cursor. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### TransformsIntoPassenger
**Add to a building to expose a move cursor that triggers Transforms and issues an EnterTransport order to the transformed actor.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`Transforms`](#transforms).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| CargoType |  | String |  |  |
| Weight | 1 | Integer |  |  |
| Voice | Action | String | VoiceReference |  |
| TargetLineColor | 008000 | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| RequiresForceMove | False | Boolean |  | Require the force-move modifier to display the enter cursor. |
| EnterCursor | enter | String | CursorReference(0) | Cursor to display when able to enter target actor. |
| EnterBlockedCursor | enter-blocked | String | CursorReference(0) | Cursor to display when unable to enter target actor. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### TransformsIntoRepairable
**Add to a building to expose a move cursor that triggers Transforms and issues a repair order to the transformed actor.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`Transforms`](#transforms).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| RepairActors |  | Set of String | ActorReference(None), Require |  |
| Voice | Action | String | VoiceReference |  |
| TargetLineColor | 008000 | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| RequiresForceMove | False | Boolean |  | Require the force-move modifier to display the enter cursor. |
| EnterCursor | enter | String | CursorReference(0) | Cursor to display when able to be repaired at target actor. |
| EnterBlockedCursor | enter-blocked | String | CursorReference(0) | Cursor to display when unable to be repaired at target actor. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### TransformsIntoTransforms
**Add to a building to allow queued transform orders while undeploying.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`Transforms`](#transforms).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Voice | Action | String | VoiceReference |  |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### Capturable
**This actor can be captured by a unit with Captures: trait. This trait should not be disabled if the actor also uses FrozenUnderFog.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`CaptureManager`](#capturemanager).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Types |  | Collection of CaptureType | Require | CaptureTypes (from the Captures trait) that are able to capture this. |
| ValidRelationships | Enemy, Neutral | PlayerRelationship |  | What player relationships the target's owner needs to be captured by this actor. |
| CancelActivity | False | Boolean |  | Cancel the actor's current activity when getting captured. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### CapturableProgressBar
**Visualize capture progress.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`Capturable`](#capturable).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Color | FFA500 | Color (RRGGBB[AA] notation) |  |  |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### CapturableProgressBlink
**Blinks the actor and captor when it is being captured.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`Capturable`](#capturable).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Interval | 50 | Integer |  | Number of ticks to wait between repeating blinks. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### CaptureManager
**Manages Captures and Capturable traits on an actor.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| CapturingCondition |  | String | GrantedConditionReference | Condition granted when capturing an actor. |
| BeingCapturedCondition |  | String | GrantedConditionReference | Condition granted when being captured by another actor. |
| PreventsAutoTarget | True | Boolean |  | Should units friendly to the capturing actor auto-target this actor while it is being captured? |
### CaptureProgressBar
**Visualize the progress of this actor being captured.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`Captures`](#captures).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Color | FFA500 | Color (RRGGBB[AA] notation) |  |  |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### Captures
**This actor can capture other actors which have the Capturable: trait.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`CaptureManager`](#capturemanager).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| CaptureTypes |  | Collection of CaptureType | Require | Types of actors that it can capture, as long as the type also exists in the Capturable Type: trait. |
| SabotageThreshold | 0 | Integer |  | Targets with health above this percentage will be sabotaged instead of captured. Set to 0 to disable sabotaging. |
| SabotageHPRemoval | 50 | Integer |  | Sabotage damage expressed as a percentage of maximum target health. |
| SabotageDamageTypes |  | Collection of DamageType |  | Damage types that applied with the sabotage damage. |
| CaptureDelay | 0 | Integer |  | Delay (in ticks) that to wait next to the target before initiating the capture. |
| ConsumedByCapture | True | Boolean |  | Enter the target actor and be consumed by the capture. |
| PlayerExperience | 0 | Integer |  | Experience granted to the capturing player. |
| PlayerExperienceRelationships | Enemy | PlayerRelationship |  | Relationships that the structure's previous owner needs to have for the capturing player to receive Experience. |
| SabotageCursor | capture | String | CursorReference(0) | Cursor to display when the health of the target actor is above the sabotage threshold. |
| EnterCursor | enter | String | CursorReference(0) | Cursor to display when able to capture the target actor. |
| EnterBlockedCursor | enter-blocked | String | CursorReference(0) | Cursor to display when unable to capture the target actor. |
| Voice | Action | String | VoiceReference |  |
| TargetLineColor | DC143C | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### Cargo
**This actor can transport Passenger actors.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| MaxWeight | 0 | Integer |  | The maximum sum of Passenger.Weight that this actor can support. |
| Types |  | Set of String |  | `Passenger.CargoType`s that can be loaded into this actor. |
| InitialUnits |  | Collection of String |  | A list of actor types that are initially spawned into this actor. |
| EjectOnSell | True | Boolean |  | When this actor is sold should all of its passengers be unloaded? |
| EjectOnDeath | False | Boolean |  | When this actor dies should all of its passengers be unloaded? |
| UnloadTerrainTypes |  | Set of String |  | Terrain types that this actor is allowed to eject actors onto. Leave empty for all terrain types. |
| UnloadVoice | Action | String | VoiceReference | Voice to play when ordered to unload the passengers. |
| LoadRange | 5c0 | 1D World Distance |  | Radius to search for a load/unload location if the ordered cell is blocked. |
| PassengerFacing | 512 | 1D World Angle |  | Which direction the passenger will face (relative to the transport) when unloading. |
| AfterLoadDelay | 8 | Integer |  | Delay (in ticks) before continuing after loading a passenger. |
| BeforeUnloadDelay | 8 | Integer |  | Delay (in ticks) before unloading the first passenger. |
| AfterUnloadDelay | 25 | Integer |  | Delay (in ticks) before continuing after unloading a passenger. |
| UnloadCursor | deploy | String | CursorReference(0) | Cursor to display when able to unload the passengers. |
| UnloadBlockedCursor | deploy-blocked | String | CursorReference(0) | Cursor to display when unable to unload the passengers. |
| LoadingCondition |  | String | GrantedConditionReference | The condition to grant to self while waiting for cargo to load. |
| LoadedCondition |  | String | GrantedConditionReference | The condition to grant to self while passengers are loaded. Condition can stack with multiple passengers. |
| PassengerConditions |  | Dictionary with Key: String, Value: String | ActorReference(None) | Conditions to grant when specified actors are loaded inside the transport. A dictionary of [actor name]: [condition]. |
### Carryable
**Can be carried by actors with the `Carryall` trait.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ReservedCondition |  | String | GrantedConditionReference | The condition to grant to self while a carryall has been reserved. |
| CarriedCondition |  | String | GrantedConditionReference | The condition to grant to self while being carried. |
| LockedCondition |  | String | GrantedConditionReference | The condition to grant to self while being locked for carry. |
| LocalOffset | 0,0,0 | 3D World Vector |  | Carryall attachment point relative to body. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### CarryableHarvester
Inherits from: [`Trait`](#trait).

### Carryall
**Transports actors with the `Carryable` trait.**

Inherits from: [`Trait`](#trait).

Requires trait(s): [`Aircraft`](#aircraft), [`BodyOrientation`](#bodyorientation).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| InitialActor |  | String | ActorReference(OpenRA.Mods.Common.Traits.CarryableInfo, OpenRA.Mods.Common, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null) | Actor type that is initially spawned into this actor. |
| BeforeLoadDelay | 0 | Integer |  | Delay (in ticks) on the ground while attaching an actor to the carryall. |
| BeforeUnloadDelay | 0 | Integer |  | Delay (in ticks) on the ground while detaching an actor from the carryall. |
| LocalOffset | 0,0,0 | 3D World Vector |  | Carryable attachment point relative to body. |
| DropRange | 5c0 | 1D World Distance |  | Radius around the target drop location that are considered if the target tile is blocked. |
| UnloadCursor | deploy | String | CursorReference(0) | Cursor to display when able to unload the passengers. |
| UnloadBlockedCursor | deploy-blocked | String | CursorReference(0) | Cursor to display when unable to unload the passengers. |
| AllowDropOff | False | Boolean |  | Allow moving and unloading with one order using force-move |
| DropOffCursor | ability | String | CursorReference(0) | Cursor to display when able to drop off the passengers at location. |
| DropOffBlockedCursor | move-blocked | String | CursorReference(0) | Cursor to display when unable to drop off the passengers at location. |
| PickUpCursor | ability | String | CursorReference(0) | Cursor to display when picking up the passengers. |
| CarryCondition |  | String | GrantedConditionReference | Condition to grant to the Carryall while it is carrying something. |
| CarryableConditions |  | Dictionary with Key: String, Value: String | ActorReference(None) | Conditions to grant when a specified actor is being carried. A dictionary of [actor name]: [condition]. |
| Voice | Action | String | VoiceReference |  |
| TargetLineColor | FFFF00 | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
### CashTrickler
**Lets the actor generate cash in a set periodic time.**

Inherits from: [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Interval | 50 | Integer |  | Number of ticks to wait between giving money. |
| InitialDelay | 0 | Integer |  | Number of ticks to wait before giving first money. |
| Amount | 15 | Integer |  | Amount of money to give each time. |
| ShowTicks | True | Boolean |  | Whether to show the cash tick indicators rising from the actor. |
| DisplayDuration | 30 | Integer |  | How long to show the cash tick indicator when enabled. |
| UseResourceStorage | False | Boolean |  | Use resource storage for cash granted. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### ChangesHealth
**Attach this to actors which should regenerate or lose health points over time.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Step | 5 | Integer |  | Absolute amount of health points added in each step. Use negative values to apply damage. |
| PercentageStep | 0 | Integer |  | Relative percentages of health added in each step. Use negative values to apply damage. When both values are defined, their summary will be applied. |
| Delay | 5 | Integer |  | Time in ticks to wait between each health modification. |
| StartIfBelow | 50 | Integer |  | Heal if current health is below this percentage of full health. |
| DamageCooldown | 0 | Integer |  | Time in ticks to wait after taking damage. |
| DamageTypes |  | Collection of DamageType |  | Apply the health change when encountering these damage types. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### ChangesTerrain
**Modifies the terrain type underneath the actors location.**

Inherits from: [`Trait`](#trait).

Requires trait(s): [`Immobile`](#immobile).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| TerrainType |  | String | Require |  |
### Cloak
**This unit can cloak and uncloak in specific situations.**

Inherits from: [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| InitialDelay | 10 | Integer |  | Measured in game ticks. |
| CloakDelay | 30 | Integer |  | Measured in game ticks. |
| UncloakOn | Attack, Unload, Infiltrate, Demolish, Dock | UncloakType |  | Events leading to the actor getting uncloaked. Possible values are: Attack, Move, Unload, Infiltrate, Demolish, Dock, Damage, Heal and SelfHeal. 'Dock' is triggered when docking to a refinery or resupplying. |
| CloakSound |  | String |  |  |
| UncloakSound |  | String |  |  |
| Palette | cloak | String | PaletteReference(IsPlayerPalette) |  |
| IsPlayerPalette | False | Boolean |  |  |
| DetectionTypes | Cloak | Collection of DetectionType |  |  |
| CloakedCondition |  | String | GrantedConditionReference | The condition to grant to self while cloaked. |
| CloakType |  | String |  | The type of cloak. Same type of cloaks won't trigger cloaking and uncloaking sound and effect. |
| EffectImage |  | String |  | Which image to use for the effect played when cloaking or uncloaking. |
| CloakEffectSequence |  | String | SequenceReference(EffectImage) | Which effect sequence to play when cloaking. |
| UncloakEffectSequence |  | String | SequenceReference(EffectImage) | Which effect sequence to play when uncloaking. |
| EffectPalette | effect | String | PaletteReference(EffectPaletteIsPlayerPalette) |  |
| EffectPaletteIsPlayerPalette | False | Boolean |  |  |
| EffectOffset | 0,0,0 | 3D World Vector |  | Offset for the effect played when cloaking or uncloaking. |
| EffectTracksActor | True | Boolean |  | Should the effect track the actor. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### CombatDebugOverlay
**Displays fireports, muzzle offsets, and hit areas in developer mode.**

Inherits from: [`Trait`](#trait).

### CommandBarBlacklist
**Blacklist certain order types to disable on the command bar when this unit is selected.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| DisableStop | True | Boolean |  | Disable the 'Stop' button for this actor. |
| DisableWaypointMode | True | Boolean |  | Disable the 'Waypoint Mode' button for this actor. |
### ExternalCondition
**Allows a condition to be granted from an external source (Lua, warheads, etc).**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | GrantedConditionReference, Require |  |
| SourceCap | 0 | Integer |  | If > 0, restrict the number of times that this condition can be granted by a single source. |
| TotalCap | 0 | Integer |  | If > 0, restrict the number of times that this condition can be granted by any source. |
### GrantCondition
**Grants a condition while the trait is active.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | Require, GrantedConditionReference | Condition to grant. |
| GrantPermanently | False | Boolean |  | Is the condition irrevocable once it has been activated? |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### GrantConditionOnAttack
Inherits from: [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | Require, GrantedConditionReference | The condition type to grant. |
| ArmamentNames | primary | Set of String |  | Name of the armaments that grant this condition. |
| RequiredShotsPerInstance | 1 | Collection of Integer |  | Shots required to apply an instance of the condition. If there are more instances of the condition granted than values listed, the last value is used for all following instances beyond the defined range. |
| MaximumInstances | 1 | Integer |  | Maximum instances of the condition to grant. |
| IsCyclic | False | Boolean |  | Should all instances reset if the actor passes the final stage? |
| RevokeDelay | 15 | Integer |  | Amount of ticks required to pass without firing to revoke an instance. |
| RevokeOnNewTarget | False | Boolean |  | Should an instance be revoked if the actor changes target? |
| RevokeAll | False | Boolean |  | Should all instances be revoked instead of only one? |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### GrantConditionOnBotOwner
**Grants a condition to this actor when it is owned by an AI bot.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | Require, GrantedConditionReference | Condition to grant. |
| Bots |  | Collection of String | Require | Bot types that trigger the condition. |
### GrantConditionOnCombatantOwner
**Grants a condition if the owner is a combatant.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | Require, GrantedConditionReference | The condition to grant. |
### GrantConditionOnDamageState
**Applies a condition to the actor at specified damage states.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | Require, GrantedConditionReference | Condition to grant. |
| EnabledSounds |  | Collection of String |  | Play a random sound from this list when enabled. |
| DisabledSounds |  | Collection of String |  | Play a random sound from this list when disabled. |
| ValidDamageStates | Heavy, Critical | DamageState |  | Levels of damage at which to grant the condition. |
| GrantPermanently | False | Boolean |  | Is the condition irrevocable once it has been activated? |
### GrantConditionOnDeploy
**Grants a condition when a deploy order is issued.Can be paused with the granted condition to disable undeploying.**

Inherits from: [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| UndeployedCondition |  | String | GrantedConditionReference | The condition to grant while the actor is undeployed. |
| DeployedCondition |  | String | Require, GrantedConditionReference | The condition to grant after deploying and revoke before undeploying. |
| AllowedTerrainTypes |  | Set of String |  | The terrain types that this actor can deploy on. Leave empty to allow any. |
| CanDeployOnRamps | False | Boolean |  | Can this actor deploy on slopes? |
| DeployCursor | deploy | String | CursorReference(0) | Cursor to display when able to (un)deploy the actor. |
| DeployBlockedCursor | deploy-blocked | String | CursorReference(0) | Cursor to display when unable to (un)deploy the actor. |
| Facing |  | 1D World Angle (optional) |  | Facing that the actor must face before deploying. Leave undefined to deploy regardless of facing. |
| DeploySounds |  | Collection of String |  | Play a randomly selected sound from this list when deploying. |
| UndeploySounds |  | Collection of String |  | Play a randomly selected sound from this list when undeploying. |
| SkipMakeAnimation | False | Boolean |  | Skip make/deploy animation? |
| UndeployOnMove | False | Boolean |  | Undeploy before the actor tries to move? |
| UndeployOnPickup | False | Boolean |  | Undeploy before the actor is picked up by a Carryall? |
| Voice | Action | String | VoiceReference |  |
| EditorDeployedDisplayOrder | 4 | Integer |  | Display order for the deployed checkbox in the map editor |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### GrantConditionOnFaction
**Grants a condition while the trait is active.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | Require, GrantedConditionReference | Condition to grant. |
| Factions |  | Set of String |  | Only grant this condition for certain factions. |
| ResetOnOwnerChange | False | Boolean |  | Should it recheck everything when it is captured? |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### GrantConditionOnHealth
**Applies a condition to the actor at when its health is between 2 specific values.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | Require, GrantedConditionReference | Condition to grant. |
| EnabledSounds |  | Collection of String |  | Play a random sound from this list when enabled. |
| DisabledSounds |  | Collection of String |  | Play a random sound from this list when disabled. |
| MinHP | 0 | Integer |  | Minimum level of health at which to grant the condition. |
| MaxHP | 0 | Integer |  | Maximum level of health at which to grant the condition. Non-positive values will make it use Health.HP. |
| GrantPermanently | False | Boolean |  | Is the condition irrevocable once it has been granted? |
### GrantConditionOnJumpjetLayer
Inherits from: [`GrantConditionOnLayer`](#grantconditiononlayer), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | Require, GrantedConditionReference | The condition to grant to self when changing to specific custom layer. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### GrantConditionOnLineBuildDirection
Inherits from: [`Trait`](#trait).

Requires trait(s): [`LineBuild`](#linebuild).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | Require, GrantedConditionReference | Condition to grant. |
| Direction | X | LineBuildDirection | Require | Line build direction to trigger the condition. |
### GrantConditionOnMovement
Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | Require, GrantedConditionReference | Condition to grant. |
| ValidMovementTypes | Horizontal | MovementType |  | Apply condition on listed movement types. Available options are: None, Horizontal, Vertical, Turn. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### GrantConditionOnPlayerResources
**Grants a condition to this actor when the player has stored resources.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | Require, GrantedConditionReference | Condition to grant. |
| Threshold | 0 | Integer |  | Enable condition when the amount of stored resources is greater than this. |
### GrantConditionOnPowerState
**Grants condition as long as a valid power state is maintained.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | Require, GrantedConditionReference | Condition to grant. |
| ValidPowerStates | Low, Critical | PowerState | Require | PowerStates at which the condition is granted. Options are Normal, Low and Critical. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### GrantConditionOnPrerequisite
**Grants a condition to the actor this is attached to when prerequisites are available.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | Require, GrantedConditionReference | The condition to grant. |
| Prerequisites |  | Collection of String | Require | List of required prerequisites. |
### GrantConditionOnProduction
**Grants a condition when this actor produces a specific actor.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | Require, GrantedConditionReference | The condition to grant |
| Actors |  | Set of String | ActorReference(None) | The actors to grant condition for. If empty condition will be granted for all actors. |
| Duration | -1 | Integer |  | How long condition is applies for. Use -1 for infinite. |
| ShowSelectionBar | True | Boolean |  | Show a selection bar while condition is applied if it has a duration. |
| SelectionBarColor | FF00FF | Color (RRGGBB[AA] notation) |  |  |
### GrantConditionOnSubterraneanLayer
**Grants Condition on subterranean layer. Also plays transition audio-visuals.**

Inherits from: [`GrantConditionOnLayer`](#grantconditiononlayer), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| SubterraneanTransitionImage |  | String |  | Dig animation image to play when transitioning. |
| SubterraneanTransitionSequence |  | String | SequenceReference(SubterraneanTransitionImage) | Dig animation sequence to play when transitioning. |
| SubterraneanTransitionPalette | effect | String | PaletteReference(False) |  |
| SubterraneanTransitionSound |  | String |  | Dig sound to play when transitioning. |
| Condition |  | String | Require, GrantedConditionReference | The condition to grant to self when changing to specific custom layer. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### GrantConditionOnTerrain
Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | Require, GrantedConditionReference | Condition to grant. |
| TerrainTypes |  | Collection of String | Require | Terrain names to trigger the condition. |
### GrantConditionOnTileSet
Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | Require, GrantedConditionReference | Condition to grant. |
| TileSets |  | Collection of String | Require | Tile set IDs to trigger the condition. |
### GrantConditionOnTunnelLayer
Inherits from: [`GrantConditionOnLayer`](#grantconditiononlayer), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | Require, GrantedConditionReference | The condition to grant to self when changing to specific custom layer. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### GrantConditionWhileAiming
Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | Require, GrantedConditionReference | The condition to grant while aiming. |
### GrantExternalConditionToCrusher
**Grant a condition to the crushing actor.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| WarnCrushCondition |  | String |  | The condition to apply on a crush attempt. Must be included among the crusher actor's ExternalCondition traits. |
| WarnCrushDuration | 0 | Integer |  | Duration of the condition applied on a crush attempt (in ticks). Set to 0 for a permanent condition. |
| OnCrushCondition |  | String |  | The condition to apply on a successful crush. Must be included among the crusher actor's ExternalCondition traits. |
| OnCrushDuration | 0 | Integer |  | Duration of the condition applied on a successful crush (in ticks). Set to 0 for a permanent condition. |
### GrantExternalConditionToProduced
**Grants a condition to actors produced by this actor.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | Require | The condition to apply. Must be included in the produced actor's ExternalConditions list. |
| Duration | 0 | Integer |  | Duration of the condition (in ticks). Set to 0 for a permanent condition. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### LineBuildSegmentExternalCondition
**Applies a condition to connected line build segments.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`LineBuild`](#linebuild).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | Require | The condition to apply. Must be included in the target actor's ExternalConditions list. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### ProximityExternalCondition
**Applies a condition to actors within a specified range.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | Require | The condition to apply. Must be included in the target actor's ExternalConditions list. |
| Range | 3c0 | 1D World Distance |  | The range to search for actors. |
| MaximumVerticalOffset | 0c0 | 1D World Distance |  | The maximum vertical range above terrain to search for actors. Ignored if 0 (actors are selected regardless of vertical distance). |
| ValidRelationships | Ally | PlayerRelationship |  | What player relationships are affected. |
| AffectsParent | False | Boolean |  | Condition is applied permanently to this actor. |
| EnableSound |  | String |  |  |
| DisableSound |  | String |  |  |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### SpreadsCondition
**Any actor with this trait enabled has a chance to affect others with this trait.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Probability | 5 | Integer |  | The chance this actor is going to affect an adjacent actor. |
| Range | 3c0 | 1D World Distance |  | How far the condition can spread from one actor to another. |
| SpreadCondition | spreading | String | GrantedConditionReference | Condition to grant onto another actor in range with the same trait. |
| Delay | 5 | Integer |  | Time in ticks to wait between spreading further. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### ToggleConditionOnOrder
**Toggles a condition on and off when a specified order type is received.**

Inherits from: [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | Require, GrantedConditionReference | Condition to grant. |
| OrderName |  | String | Require | Order name that toggles the condition. |
| EnabledSound |  | String | NotificationReference(Sounds) |  |
| EnabledSpeech |  | String | NotificationReference(Speech) |  |
| EnabledTextNotification |  | String |  |  |
| DisabledSound |  | String | NotificationReference(Sounds) |  |
| DisabledSpeech |  | String | NotificationReference(Speech) |  |
| DisabledTextNotification |  | String |  |  |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### Crate
Inherits from: [`Trait`](#trait).

Requires trait(s): [`RenderSprites`](#rendersprites).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Duration | 0 | Integer |  | Length of time (in ticks) until the crate gets removed automatically. A value of zero disables auto-removal. |
| TerrainTypes |  | Set of String |  | Allowed to land on. |
| CrushClass | crate | String |  | Define actors that can collect crates by setting this into the Crushes field from the Mobile trait. |
### CrateAction
Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| SelectionShares | 10 | Integer |  | Chance of getting this crate, assuming the collector is compatible. |
| Image | crate-effects | String |  | Image containing the crate effect animation sequence. |
| Sequence |  | String | SequenceReference(Image) | Animation sequence played when collected. Leave empty for no effect. |
| Palette | effect | String | PaletteReference(False) | Palette to draw the animation in. |
| Sound |  | String |  | Audio clip to play when the crate is collected. |
| Notification |  | String | NotificationReference(Speech) | Speech notification to play when the crate is collected. |
| TextNotification |  | String |  | Text notification to display when the crate is collected. |
| TimeDelay | 0 | Integer |  | The earliest time (in ticks) that this crate action can occur on. |
| Prerequisites |  | Collection of String |  | Only allow this crate action when the collector has these prerequisites |
| ExcludedActorTypes |  | Collection of String | ActorReference(None) | Actor types that this crate action will not occur for. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### DuplicateUnitCrateAction
**Creates duplicates of the actor that collects the crate.**

Inherits from: [`CrateAction`](#crateaction), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| MaxAmount | 2 | Integer |  | The maximum number of duplicates to make. |
| MinAmount | 1 | Integer |  | The minimum number of duplicates to make. Overrules MaxDuplicatesWorth. |
| MaxDuplicateValue | -1 | Integer |  | The maximum total value allowed for the duplicates. Duplication stops if the total worth will exceed this number. -1 = no limit |
| MaxRadius | 4 | Integer |  | The maximum radius (in cells) that duplicates can be spawned. |
| ValidTargets | Ground, Water | Collection of TargetableType |  | The list of unit target types we are allowed to duplicate. |
| ValidFactions |  | Set of String |  | Which factions this crate action can occur for. |
| Owner |  | String |  | Is the new duplicates given to a specific owner, regardless of whom collected it? |
| SelectionShares | 10 | Integer |  | Chance of getting this crate, assuming the collector is compatible. |
| Image | crate-effects | String |  | Image containing the crate effect animation sequence. |
| Sequence |  | String | SequenceReference(Image) | Animation sequence played when collected. Leave empty for no effect. |
| Palette | effect | String | PaletteReference(False) | Palette to draw the animation in. |
| Sound |  | String |  | Audio clip to play when the crate is collected. |
| Notification |  | String | NotificationReference(Speech) | Speech notification to play when the crate is collected. |
| TextNotification |  | String |  | Text notification to display when the crate is collected. |
| TimeDelay | 0 | Integer |  | The earliest time (in ticks) that this crate action can occur on. |
| Prerequisites |  | Collection of String |  | Only allow this crate action when the collector has these prerequisites |
| ExcludedActorTypes |  | Collection of String | ActorReference(None) | Actor types that this crate action will not occur for. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### ExplodeCrateAction
**Fires a weapon at the location when collected.**

Inherits from: [`CrateAction`](#crateaction), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Weapon |  | String | WeaponReference, Require | The weapon to fire upon collection. |
| SelectionShares | 10 | Integer |  | Chance of getting this crate, assuming the collector is compatible. |
| Image | crate-effects | String |  | Image containing the crate effect animation sequence. |
| Sequence |  | String | SequenceReference(Image) | Animation sequence played when collected. Leave empty for no effect. |
| Palette | effect | String | PaletteReference(False) | Palette to draw the animation in. |
| Sound |  | String |  | Audio clip to play when the crate is collected. |
| Notification |  | String | NotificationReference(Speech) | Speech notification to play when the crate is collected. |
| TextNotification |  | String |  | Text notification to display when the crate is collected. |
| TimeDelay | 0 | Integer |  | The earliest time (in ticks) that this crate action can occur on. |
| Prerequisites |  | Collection of String |  | Only allow this crate action when the collector has these prerequisites |
| ExcludedActorTypes |  | Collection of String | ActorReference(None) | Actor types that this crate action will not occur for. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### GiveCashCrateAction
**Gives cash to the collector.**

Inherits from: [`CrateAction`](#crateaction), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Amount | 2000 | Integer |  | Amount of cash to give. |
| UseCashTick | False | Boolean |  | Should the collected amount be displayed as a cash tick? |
| SelectionShares | 10 | Integer |  | Chance of getting this crate, assuming the collector is compatible. |
| Image | crate-effects | String |  | Image containing the crate effect animation sequence. |
| Sequence |  | String | SequenceReference(Image) | Animation sequence played when collected. Leave empty for no effect. |
| Palette | effect | String | PaletteReference(False) | Palette to draw the animation in. |
| Sound |  | String |  | Audio clip to play when the crate is collected. |
| Notification |  | String | NotificationReference(Speech) | Speech notification to play when the crate is collected. |
| TextNotification |  | String |  | Text notification to display when the crate is collected. |
| TimeDelay | 0 | Integer |  | The earliest time (in ticks) that this crate action can occur on. |
| Prerequisites |  | Collection of String |  | Only allow this crate action when the collector has these prerequisites |
| ExcludedActorTypes |  | Collection of String | ActorReference(None) | Actor types that this crate action will not occur for. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### GiveMcvCrateAction
**Spawns units when collected. Adjust selection shares when player has no base.**

Inherits from: [`GiveUnitCrateAction`](#giveunitcrateaction), [`CrateAction`](#crateaction), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| NoBaseSelectionShares | 1000 | Integer |  | The selection shares to use if the collector has no base. |
| Units |  | Collection of String | ActorReference(None), Require | The list of units to spawn. |
| ValidFactions |  | Set of String |  | Factions that are allowed to trigger this action. |
| Owner |  | String |  | Override the owner of the newly spawned unit: e.g. Creeps or Neutral |
| SelectionShares | 10 | Integer |  | Chance of getting this crate, assuming the collector is compatible. |
| Image | crate-effects | String |  | Image containing the crate effect animation sequence. |
| Sequence |  | String | SequenceReference(Image) | Animation sequence played when collected. Leave empty for no effect. |
| Palette | effect | String | PaletteReference(False) | Palette to draw the animation in. |
| Sound |  | String |  | Audio clip to play when the crate is collected. |
| Notification |  | String | NotificationReference(Speech) | Speech notification to play when the crate is collected. |
| TextNotification |  | String |  | Text notification to display when the crate is collected. |
| TimeDelay | 0 | Integer |  | The earliest time (in ticks) that this crate action can occur on. |
| Prerequisites |  | Collection of String |  | Only allow this crate action when the collector has these prerequisites |
| ExcludedActorTypes |  | Collection of String | ActorReference(None) | Actor types that this crate action will not occur for. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### GiveUnitCrateAction
**Spawns units when collected.**

Inherits from: [`CrateAction`](#crateaction), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Units |  | Collection of String | ActorReference(None), Require | The list of units to spawn. |
| ValidFactions |  | Set of String |  | Factions that are allowed to trigger this action. |
| Owner |  | String |  | Override the owner of the newly spawned unit: e.g. Creeps or Neutral |
| SelectionShares | 10 | Integer |  | Chance of getting this crate, assuming the collector is compatible. |
| Image | crate-effects | String |  | Image containing the crate effect animation sequence. |
| Sequence |  | String | SequenceReference(Image) | Animation sequence played when collected. Leave empty for no effect. |
| Palette | effect | String | PaletteReference(False) | Palette to draw the animation in. |
| Sound |  | String |  | Audio clip to play when the crate is collected. |
| Notification |  | String | NotificationReference(Speech) | Speech notification to play when the crate is collected. |
| TextNotification |  | String |  | Text notification to display when the crate is collected. |
| TimeDelay | 0 | Integer |  | The earliest time (in ticks) that this crate action can occur on. |
| Prerequisites |  | Collection of String |  | Only allow this crate action when the collector has these prerequisites |
| ExcludedActorTypes |  | Collection of String | ActorReference(None) | Actor types that this crate action will not occur for. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### GrantExternalConditionCrateAction
**Grants a condition on the collector.**

Inherits from: [`CrateAction`](#crateaction), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | Require | The condition to apply. Must be included in the target actor's ExternalConditions list. |
| Levels | 1 | Integer |  | How many times to grant the condition. |
| Duration | 0 | Integer |  | Duration of the condition (in ticks). Set to 0 for a permanent condition. |
| Range | 0c3 | 1D World Distance |  | The range to search for extra collectors in. Extra collectors will also be granted the crate action. |
| MaxExtraCollectors | 4 | Integer |  | The maximum number of extra collectors to grant the crate action to. -1 = no limit |
| SelectionShares | 10 | Integer |  | Chance of getting this crate, assuming the collector is compatible. |
| Image | crate-effects | String |  | Image containing the crate effect animation sequence. |
| Sequence |  | String | SequenceReference(Image) | Animation sequence played when collected. Leave empty for no effect. |
| Palette | effect | String | PaletteReference(False) | Palette to draw the animation in. |
| Sound |  | String |  | Audio clip to play when the crate is collected. |
| Notification |  | String | NotificationReference(Speech) | Speech notification to play when the crate is collected. |
| TextNotification |  | String |  | Text notification to display when the crate is collected. |
| TimeDelay | 0 | Integer |  | The earliest time (in ticks) that this crate action can occur on. |
| Prerequisites |  | Collection of String |  | Only allow this crate action when the collector has these prerequisites |
| ExcludedActorTypes |  | Collection of String | ActorReference(None) | Actor types that this crate action will not occur for. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### HealActorsCrateAction
**Heals all actors that belong to the owner of the collector.**

Inherits from: [`CrateAction`](#crateaction), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| TargetTypes |  | Collection of TargetableType |  | The target type(s) of the actors this crate action will heal. Leave empty to heal all actors. |
| SelectionShares | 10 | Integer |  | Chance of getting this crate, assuming the collector is compatible. |
| Image | crate-effects | String |  | Image containing the crate effect animation sequence. |
| Sequence |  | String | SequenceReference(Image) | Animation sequence played when collected. Leave empty for no effect. |
| Palette | effect | String | PaletteReference(False) | Palette to draw the animation in. |
| Sound |  | String |  | Audio clip to play when the crate is collected. |
| Notification |  | String | NotificationReference(Speech) | Speech notification to play when the crate is collected. |
| TextNotification |  | String |  | Text notification to display when the crate is collected. |
| TimeDelay | 0 | Integer |  | The earliest time (in ticks) that this crate action can occur on. |
| Prerequisites |  | Collection of String |  | Only allow this crate action when the collector has these prerequisites |
| ExcludedActorTypes |  | Collection of String | ActorReference(None) | Actor types that this crate action will not occur for. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### HideMapCrateAction
**Hides the entire map in shroud.**

Inherits from: [`CrateAction`](#crateaction), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| IncludeAllies | False | Boolean |  | Should the map also be hidden for the allies of the collector's owner? |
| SelectionShares | 10 | Integer |  | Chance of getting this crate, assuming the collector is compatible. |
| Image | crate-effects | String |  | Image containing the crate effect animation sequence. |
| Sequence |  | String | SequenceReference(Image) | Animation sequence played when collected. Leave empty for no effect. |
| Palette | effect | String | PaletteReference(False) | Palette to draw the animation in. |
| Sound |  | String |  | Audio clip to play when the crate is collected. |
| Notification |  | String | NotificationReference(Speech) | Speech notification to play when the crate is collected. |
| TextNotification |  | String |  | Text notification to display when the crate is collected. |
| TimeDelay | 0 | Integer |  | The earliest time (in ticks) that this crate action can occur on. |
| Prerequisites |  | Collection of String |  | Only allow this crate action when the collector has these prerequisites |
| ExcludedActorTypes |  | Collection of String | ActorReference(None) | Actor types that this crate action will not occur for. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### LevelUpCrateAction
**Gives experience levels to the collector.**

Inherits from: [`CrateAction`](#crateaction), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Levels | 1 | Integer |  | Number of experience levels to give. |
| Range | 0c3 | 1D World Distance |  | The range to search for extra collectors in. Extra collectors will also be granted the crate action. |
| MaxExtraCollectors | 4 | Integer |  | The maximum number of extra collectors to grant the crate action to. |
| SelectionShares | 10 | Integer |  | Chance of getting this crate, assuming the collector is compatible. |
| Image | crate-effects | String |  | Image containing the crate effect animation sequence. |
| Sequence |  | String | SequenceReference(Image) | Animation sequence played when collected. Leave empty for no effect. |
| Palette | effect | String | PaletteReference(False) | Palette to draw the animation in. |
| Sound |  | String |  | Audio clip to play when the crate is collected. |
| Notification |  | String | NotificationReference(Speech) | Speech notification to play when the crate is collected. |
| TextNotification |  | String |  | Text notification to display when the crate is collected. |
| TimeDelay | 0 | Integer |  | The earliest time (in ticks) that this crate action can occur on. |
| Prerequisites |  | Collection of String |  | Only allow this crate action when the collector has these prerequisites |
| ExcludedActorTypes |  | Collection of String | ActorReference(None) | Actor types that this crate action will not occur for. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### RevealMapCrateAction
**Reveals the entire map.**

Inherits from: [`CrateAction`](#crateaction), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| IncludeAllies | False | Boolean |  | Should the map also be revealed for the allies of the collector's owner? |
| SelectionShares | 10 | Integer |  | Chance of getting this crate, assuming the collector is compatible. |
| Image | crate-effects | String |  | Image containing the crate effect animation sequence. |
| Sequence |  | String | SequenceReference(Image) | Animation sequence played when collected. Leave empty for no effect. |
| Palette | effect | String | PaletteReference(False) | Palette to draw the animation in. |
| Sound |  | String |  | Audio clip to play when the crate is collected. |
| Notification |  | String | NotificationReference(Speech) | Speech notification to play when the crate is collected. |
| TextNotification |  | String |  | Text notification to display when the crate is collected. |
| TimeDelay | 0 | Integer |  | The earliest time (in ticks) that this crate action can occur on. |
| Prerequisites |  | Collection of String |  | Only allow this crate action when the collector has these prerequisites |
| ExcludedActorTypes |  | Collection of String | ActorReference(None) | Actor types that this crate action will not occur for. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### SupportPowerCrateAction
**Gives a supportpower to the collector.**

Inherits from: [`CrateAction`](#crateaction), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Proxy |  | String | ActorReference(None), Require | Which proxy actor, which grants the support power, to spawn. |
| SelectionShares | 10 | Integer |  | Chance of getting this crate, assuming the collector is compatible. |
| Image | crate-effects | String |  | Image containing the crate effect animation sequence. |
| Sequence |  | String | SequenceReference(Image) | Animation sequence played when collected. Leave empty for no effect. |
| Palette | effect | String | PaletteReference(False) | Palette to draw the animation in. |
| Sound |  | String |  | Audio clip to play when the crate is collected. |
| Notification |  | String | NotificationReference(Speech) | Speech notification to play when the crate is collected. |
| TextNotification |  | String |  | Text notification to display when the crate is collected. |
| TimeDelay | 0 | Integer |  | The earliest time (in ticks) that this crate action can occur on. |
| Prerequisites |  | Collection of String |  | Only allow this crate action when the collector has these prerequisites |
| ExcludedActorTypes |  | Collection of String | ActorReference(None) | Actor types that this crate action will not occur for. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### CreatesShroud
Inherits from: [`AffectsShroud`](#affectsshroud), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ValidRelationships | Enemy, Neutral | PlayerRelationship |  | Relationship the watching player needs to see the generated shroud. |
| MinRange | 0c0 | 1D World Distance |  |  |
| Range | 0c0 | 1D World Distance |  |  |
| MaxHeightDelta | -1 | Integer |  | If >= 0, prevent cells that are this much higher than the actor from being revealed. |
| MoveRecalculationThreshold | 0c256 | 1D World Distance |  | If > 0, force visibility to be recalculated if the unit moves within a cell by more than this distance. |
| Type | Footprint | VisibilityType |  | Possible values are CenterPosition (measure range from the center) and  Footprint (measure range from the footprint) |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### Crushable
**This actor is crushable.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| CrushSound |  | String |  | Sound to play when being crushed. |
| CrushClasses | infantry | Collection of CrushClass |  | Which crush classes does this actor belong to. |
| WarnProbability | 75 | Integer |  | Probability of mobile actors noticing and evading a crush attempt. |
| CrushedByFriendlies | False | Boolean |  | Will friendly units just crush me instead of pathing around. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### CustomSellValue
**Allow a non-standard sell/repair value to avoid buy-sell exploits.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Value | 0 | Integer | Require |  |
### DamagedByTerrain
**This actor receives damage from the given weapon when on the specified terrain type.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Damage | 0 | Integer | Require | Amount of damage received per DamageInterval ticks. |
| DamageInterval | 0 | Integer |  | Delay between receiving damage. |
| DamageTypes |  | Collection of DamageType |  | Apply the damage using these damagetypes. |
| Terrain |  | Collection of String | Require | Terrain types where the actor will take damage. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### DeliversCash
**Donate money to actors with the `AcceptsDeliveredCash` trait.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Payload | 500 | Integer |  | The amount of cash the owner receives. |
| PlayerExperience | 0 | Integer |  | The amount of experience the donating player receives. |
| Type |  | String |  | Identifier checked against AcceptsDeliveredCash.ValidTypes. Only needed if the latter is not empty. |
| Sounds |  | Collection of String |  | Sound to play when delivering cash |
| Cursor | enter | String | CursorReference(0) | Cursor to display when hovering over a valid actor to deliver cash to. |
| Voice | Action | String | VoiceReference |  |
| TargetLineColor | FFFF00 | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
### DeliversExperience
**This actor can grant experience levels equal to it's own current level via entering to other actors with the `AcceptsDeliveredExperience` trait.**

Inherits from: [`Trait`](#trait).

Requires trait(s): [`GainsExperience`](#gainsexperience).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| PlayerExperience | 0 | Integer |  | The amount of experience the donating player receives. |
| Type |  | String |  | Identifier checked against AcceptsDeliveredExperience.ValidTypes. Only needed if the latter is not empty. |
| Cursor | enter | String | CursorReference(0) | Cursor to display when hovering over a valid actor to deliver experience to. |
| Voice | Action | String | VoiceReference |  |
| TargetLineColor | FFFF00 | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
### Demolishable
**Handle demolitions from C4 explosives.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | GrantedConditionReference | Condition to grant during demolition countdown. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### Demolition
Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| DetonationDelay | 45 | Integer |  | Delay to demolish the target once the explosive device is planted. Measured in game ticks. Default is 1.8 seconds. |
| Flashes | 3 | Integer |  | Number of times to flash the target. |
| FlashesDelay | 4 | Integer |  | Delay before the flashing starts. |
| FlashInterval | 4 | Integer |  | Interval between each flash. |
| EnterBehaviour | Exit | EnterBehaviour |  | Behaviour when entering the structure. Possible values are Exit, Suicide, Dispose. |
| DamageTypes |  | Collection of DamageType |  | Types of damage that this trait causes. Leave empty for no damage types. |
| Voice | Action | String | VoiceReference | Voice string when planting explosive charges. |
| TargetLineColor | DC143C | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| TargetRelationships | Enemy, Neutral | PlayerRelationship |  |  |
| ForceTargetRelationships | Enemy, Neutral, Ally | PlayerRelationship |  |  |
| Cursor | c4 | String | CursorReference(0) | Cursor to display when hovering over a demolishable target. |
### DetectCloaked
**Actor can reveal Cloak actors in a specified range.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| DetectionTypes | Cloak | Collection of DetectionType |  | Specific cloak classifications I can reveal. |
| Range | 5c0 | 1D World Distance |  |  |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### EjectOnDeath
**Eject a ground soldier or a paratrooper while in the air.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| PilotActor | E1 | String | ActorReference(None) | Name of the unit to eject. This actor type needs to have the Parachutable trait defined. |
| SuccessRate | 50 | Integer |  | Probability that the aircraft's pilot gets ejected once the aircraft is destroyed. |
| ChuteSound |  | String |  | Sound to play when ejecting the pilot from the aircraft. |
| EjectInAir | False | Boolean |  | Can a destroyed aircraft eject its pilot while it has not yet fallen to ground level? |
| EjectOnGround | False | Boolean |  | Can a destroyed aircraft eject its pilot when it falls to ground level? |
| AllowUnsuitableCell | False | Boolean |  | Risks stuck units when they don't have the Paratrooper trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### EngineerRepair
**Can instantly repair other actors, but gets consumed afterwards.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Types |  | Collection of EngineerRepairType |  | Uses the "EngineerRepairable" trait to determine repairability. |
| Voice | Action | String | VoiceReference |  |
| TargetLineColor | FFFF00 | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| EnterBehaviour | Dispose | EnterBehaviour |  | Behaviour when entering the structure. Possible values are Exit, Suicide, Dispose. |
| ValidRelationships | Ally | PlayerRelationship |  | What player relationship the target's owner needs to be repaired by this actor. |
| RepairSound |  | String |  | Sound to play when repairing is done. |
| Cursor | goldwrench | String | CursorReference(0) | Cursor to display when hovering over a valid actor to repair. |
| RepairBlockedCursor | goldwrench-blocked | String | CursorReference(0) | Cursor to display when target actor has full health so it can't be repaired. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### EngineerRepairable
**Eligible for instant repair.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Types |  | Collection of EngineerRepairType |  | Actors with these Types under EngineerRepair trait can repair me. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### EntersTunnels
**This actor can interact with TunnelEntrances to move through TerrainTunnels.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| EnterCursor | enter | String | CursorReference(0) | Cursor to display when able to enter target tunnel. |
| EnterBlockedCursor | enter-blocked | String | CursorReference(0) | Cursor to display when unable to enter target tunnel. |
| Voice | Action | String | VoiceReference |  |
| TargetLineColor | 008000 | Color (RRGGBB[AA] notation) |  | Color to use for the target line while in tunnels. |
| RequireForceMoveCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition under which the regular (non-force) enter cursor is disabled. |
### ExitsDebugOverlay
**Displays `Exit` data for factories.**

Inherits from: [`Trait`](#trait).

Requires trait(s): [`Exit`](#exit).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| DrawPerimiterCellVectors | True | Boolean |  | Should cell vectors be drawn for each perimeter cell? |
| DrawExitCellVectors | True | Boolean |  | Should cell vectors be drawn for each exit cell? |
| DrawSpawnOffsetLines | True | Boolean |  | Should lines be drawn for each exit (from spawn offset to the center of the exit cell)? |
### ExperienceTrickler
**Lets the actor gain experience in a set periodic time.**

Inherits from: [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`GainsExperience`](#gainsexperience).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Interval | 50 | Integer |  | Number of ticks to wait between giving experience. |
| InitialDelay | 0 | Integer |  | Number of ticks to wait before giving first experience. |
| Amount | 15 | Integer |  | Amount of experience to give each time. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### Explodes
**This actor explodes when killed.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Weapon |  | String | WeaponReference, Require | Default weapon to use for explosion if ammo/payload is loaded. |
| EmptyWeapon | UnitExplode | String | WeaponReference | Fallback weapon to use for explosion if empty (no ammo/payload). |
| LoadedChance | 100 | Integer |  | Chance that the explosion will use Weapon instead of EmptyWeapon when exploding, provided the actor has ammo/payload. |
| Chance | 100 | Integer |  | Chance that this actor will explode at all. |
| DamageThreshold | 0 | Integer |  | Health level at which actor will explode. |
| DeathTypes |  | Collection of DamageType |  | DeathType(s) that trigger the explosion. Leave empty to always trigger an explosion. |
| DamageSource | Self | DamageSource |  | Who is counted as source of damage for explosion. Possible values are Self and Killer. |
| Type | CenterPosition | ExplosionType |  | Possible values are CenterPosition (explosion at the actors' center) and  Footprint (explosion on each occupied cell). |
| Offset | 0,0,0 | 3D World Vector |  | Offset of the explosion from the center of the exploding actor (or cell). |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### ExplosionOnDamageTransition
**This actor triggers an explosion on itself when transitioning to a specific damage state.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Weapon |  | String | WeaponReference, Require | Weapon to use for explosion. |
| DamageState | Heavy | DamageState |  | At which damage state explosion will trigger. |
| TriggerOnlyOnce | False | Boolean |  | Should the explosion only be triggered once? |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### GainsExperience
**This actor's experience increases when it has killed a GivesExperience actor.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Conditions |  | Dictionary with Key: Integer, Value: String | Require | Condition to grant at each level. Key is the XP requirements for each level as a percentage of our own value. Value is the condition to grant. |
| LevelUpImage |  | String |  | Image for the level up sprite. |
| LevelUpSequence | levelup | String | SequenceReference(LevelUpImage) | Sequence for the level up sprite. Needs to be present on LevelUpImage. |
| LevelUpPalette | effect | String | PaletteReference(False) | Palette for the level up sprite. |
| ExperienceModifier | -1 | Integer |  | Multiplier to apply to the Conditions keys. Defaults to the actor's value. |
| SuppressLevelupAnimation | True | Boolean |  | Should the level-up animation be suppressed when actor is created? |
| LevelUpNotification |  | String | NotificationReference(Sounds) |  |
| LevelUpTextNotification |  | String |  |  |
### GivesBounty
**When killed, this actor causes the attacking player to receive money.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Percentage | 10 | Integer |  | Percentage of the killed actor's Cost or CustomSellValue to be given. |
| ValidRelationships | Enemy, Neutral | PlayerRelationship |  | Player relationships the attacking player needs to receive the bounty. |
| ShowBounty | True | Boolean |  | Whether to show a floating text announcing the won bounty. |
| DeathTypes |  | Collection of DamageType |  | DeathTypes for which a bounty should be granted. Use an empty list (the default) to allow all DeathTypes. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### GivesCashOnCapture
**Lets the actor grant cash when captured.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ShowTicks | True | Boolean |  | Whether to show the cash tick indicators rising from the actor. |
| DisplayDuration | 30 | Integer |  | How long to show the Amount tick indicator when enabled. |
| Amount | 0 | Integer |  | Amount of money awarded for capturing the actor. |
| CaptureTypes |  | Collection of CaptureType |  | Award cash only if the capturer's CaptureTypes overlap with these types. Leave empty to allow all types. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### GivesExperience
**This actor gives experience to a GainsExperience actor when they are killed.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Experience | -1 | Integer |  | If -1, use the value of the unit cost. |
| ValidRelationships | Enemy, Neutral | PlayerRelationship |  | Player relationships the attacking player needs to receive the experience. |
| ActorExperienceModifier | 10000 | Integer |  | Percentage of the `Experience` value that is being granted to the killing actor. |
| PlayerExperienceModifier | 0 | Integer |  | Percentage of the `Experience` value that is being granted to the player owning the killing actor. |
### Guard
**The player can give this unit the order to follow and protect friendly units with the Guardable trait.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Voice | Action | String | VoiceReference |  |
| TargetLineColor | FF4500 | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
### Guardable
**This unit can be guarded (followed and protected) by a Guard unit.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Range | 2c0 | 1D World Distance |  | Maximum range that guarding actors will maintain. |
### Harvester
Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`Mobile`](#mobile).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| DeliveryBuildings |  | Set of String |  |  |
| SearchForDeliveryBuildingDelay | 125 | Integer |  | How long (in ticks) to wait until (re-)checking for a nearby available DeliveryBuilding if not yet linked to one. |
| UnblockCell | 0,4 | 2D Cell Vector |  | Cell to move to when automatically unblocking DeliveryBuilding. |
| Capacity | 28 | Integer |  | How much resources it can carry. |
| BaleLoadDelay | 4 | Integer |  |  |
| BaleUnloadDelay | 4 | Integer |  | How fast it can dump it's carryage. |
| BaleUnloadAmount | 1 | Integer |  | How many bales can it dump at once. |
| HarvestFacings | 0 | Integer |  |  |
| Resources |  | Set of String |  | Which resources it can harvest. |
| FullyLoadedSpeed | 85 | Integer |  | Percentage of maximum speed when fully loaded. |
| SearchOnCreation | True | Boolean |  | Automatically scan for resources when created. |
| SearchFromProcRadius | 24 | Integer |  | Initial search radius (in cells) from the refinery that created us. |
| SearchFromHarvesterRadius | 12 | Integer |  | Search radius (in cells) from the last harvest order location to find more resources. |
| WaitDuration | 25 | Integer |  | Interval to wait between searches when there are no resources nearby. |
| MaxUnloadQueue | 3 | Integer |  | Find a new refinery to unload at if more than this many harvesters are already waiting. |
| UnloadQueueCostModifier | 12 | Integer |  | The pathfinding cost penalty applied for each harvester waiting to unload at a refinery. |
| ResourceRefineryDirectionPenalty | 200 | Integer |  | The pathfinding cost penalty applied for cells directly away from the refinery. |
| QueueFullLoad | False | Boolean |  | Does the unit queue harvesting runs instead of individual harvest actions? |
| EmptyCondition |  | String | GrantedConditionReference | Condition to grant while empty. |
| HarvestVoice | Action | String | VoiceReference |  |
| DeliverVoice | Action | String | VoiceReference |  |
| HarvestLineColor | DC143C | Color (RRGGBB[AA] notation) |  | Color to use for the target line of harvest orders. |
| DeliverLineColor | 008000 | Color (RRGGBB[AA] notation) |  | Color to use for the target line of harvest orders. |
| EnterCursor | enter | String | CursorReference(0) | Cursor to display when able to unload at target actor. |
| EnterBlockedCursor | enter-blocked | String | CursorReference(0) | Cursor to display when unable to unload at target actor. |
| HarvestCursor | harvest | String | CursorReference(0) | Cursor to display when ordering to harvest resources. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### Health
Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| HP | 0 | Integer |  | HitPoints |
| NotifyAppliedDamage | True | Boolean |  | Trigger interfaces such as AnnounceOnKill? |
| EditorHealthDisplayOrder | 2 | Integer |  | Display order for the health slider in the map editor |
### HitShape
**Shape of actor for targeting and damage calculations.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`BodyOrientation`](#bodyorientation).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Turret |  | String |  | Name of turret this shape is linked to. Leave empty to link shape to body. |
| TargetableOffsets | 0,0,0 | Collection of 3D World Vector |  | Create a targetable position for each offset listed here (relative to CenterPosition). |
| UseTargetableCellsOffsets | False | Boolean |  | Create a targetable position at the center of each occupied cell. Stacks with TargetableOffsets. |
| ArmorTypes |  | Collection of ArmorType |  | Defines which Armor types apply when the actor receives damage to this HitShape. If none specified, all armor types the actor has are valid. |
| Type |  | IHitShape |  | Engine comes with support for `Circle`, `Capsule`, `Polygon` and `Rectangle`. Defaults to `Circle` when left empty. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### Huntable
**This actor can be targeted by the Hunt activity.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

### Husk
**Spawns remains of a husk actor with the correct facing.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| AllowedTerrain |  | Set of String |  |  |
| PreviewFacing | 384 | 1D World Angle |  | Facing to use for actor previews (map editor, color picker, etc) |
### IgnoresCloak
**This actor does not care about any type of cloak its targets might have, regardless of distance.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

### IgnoresDisguise
**Allows automatic targeting of disguised actors.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

### Immobile
Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| OccupiesSpace | True | Boolean |  |  |
### ScaredyCat
**Makes the unit automatically run around when taking damage.**

Inherits from: [`Trait`](#trait).

Requires trait(s): [`Mobile`](#mobile).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| PanicChance | 100 | Integer |  | Chance (out of 100) the unit has to enter panic mode when attacked. |
| PanicDuration | 250 | Integer |  | How long (in ticks) the actor should panic for. |
| PanicSpeedModifier | 200 | Integer |  | Panic movement speed as a percentage of the normal speed. |
| AttackPanicChance | 20 | Integer |  | Chance (out of 100) the unit has to enter panic mode when attacking. |
| AvoidTerrainTypes |  | Set of String |  | The terrain types that this actor should avoid running on to while panicking. |
| PanicSequencePrefix | panic- | String | SequenceReference(None) |  |
### TakeCover
**Make the unit go prone when under attack, in an attempt to reduce damage.**

Inherits from: [`Turreted`](#turreted), [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`BodyOrientation`](#bodyorientation).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Duration | 100 | Integer |  | How long (in ticks) the actor remains prone. Negative values mean actor remains prone permanently. |
| SpeedModifier | 50 | Integer |  | Prone movement speed as a percentage of the normal speed. |
| DamageTriggers |  | Collection of DamageType |  | Damage types that trigger prone state. Defined on the warheads. If Duration is negative (permanent), you can leave this empty to trigger prone state immediately. |
| DamageModifiers |  | Dictionary with Key: String, Value: Integer |  | Damage modifiers for each damage type (defined on the warheads) while the unit is prone. |
| ProneOffset | 500,0,0 | 3D World Vector |  | Muzzle offset modifier to apply while prone. |
| ProneSequencePrefix | prone- | String | SequenceReference(None) | Sequence prefix to apply while prone. |
| Turret | primary | String |  |  |
| TurnSpeed | 512 | 1D World Angle |  | Speed at which the turret turns. |
| InitialFacing | 0 | 1D World Angle |  |  |
| RealignDelay | 40 | Integer |  | Number of ticks before turret is realigned. (-1 turns off realignment) |
| Offset | 0,0,0 | 3D World Vector |  | Muzzle position relative to turret or body. (forward, right, up) triples |
| EditorTurretFacingDisplayOrder | 4 | Integer |  | Display order for the turret facing slider in the map editor |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### TerrainModifiesDamage
Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| TerrainModifier |  | Dictionary with Key: String, Value: Integer | Require | Damage percentage for specific terrain types. 120 = 120%, 80 = 80%, etc. |
| ModifyHealing | False | Boolean |  | Modify healing damage? For example: A friendly medic. |
### Interactable
**Used to enable mouse interaction on actors that are not Selectable.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Bounds |  | Collection of 1D World Distance |  | Defines a custom rectangle for mouse interaction with the actor. If null, the engine will guess an appropriate size based on the With*Body trait. The first two numbers define the width and height of the rectangle as a world distance. The (optional) second two numbers define an x and y offset from the actor center. |
| DecorationBounds |  | Collection of 1D World Distance |  | Defines a custom rectangle for Decorations (e.g. the selection box). If null, Bounds will be used instead |
### IsometricSelectable
**This actor is selectable. Defines bounds of selectable area, selection class, selection priority and selection priority modifiers.**

Inherits from: [`Trait`](#trait).

Requires trait(s): [`Building`](#building).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Bounds |  | Collection of Integer |  | Defines a custom rectangle for mouse interaction with the actor. If null, the engine will guess an appropriate size based on the building's footprint. The first two numbers define the width and depth of the footprint rectangle. The (optional) second two numbers define an x and y offset from the actor center. |
| Height | 24 | Integer |  | Height above the footprint for the top of the interaction rectangle. |
| DecorationBounds |  | Collection of Integer |  | Defines a custom rectangle for Decorations (e.g. the selection box). If null, Bounds will be used instead. |
| DecorationHeight | -1 | Integer |  | Defines a custom height for Decorations (e.g. the selection box). If < 0, Height will be used instead. If Height is 0, this must be defined with a value greater than 0. |
| Priority | 10 | Integer |  |  |
| PriorityModifiers | None | SelectionPriorityModifiers |  | Allow selection priority to be modified using a hotkey. Valid values are None (priority is not affected by modifiers) Ctrl (priority is raised when Ctrl pressed) and Alt (priority is raised when Alt pressed). |
| Class |  | String |  | All units having the same selection class specified will be selected with select-by-type commands (e.g. double-click).  Defaults to the actor name when not defined or inherited. |
| Voice | Select | String | VoiceReference |  |
### JamsMissiles
**This actor deflects missiles.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Range | 0c0 | 1D World Distance |  | Range of the deflection. |
| DeflectionRelationships | Enemy, Neutral, Ally | PlayerRelationship |  | What player relationships are affected. |
| Chance | 100 | Integer |  | Chance of deflecting missiles. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### KillsSelf
Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| RemoveInstead | False | Boolean |  | Remove the actor from the world (and destroy it) instead of killing it. |
| Delay | 0 | Collection of Integer |  | The amount of time (in ticks) before the actor dies. Two values indicate a range between which a random value is chosen. |
| DamageTypes |  | Collection of DamageType |  | Types of damage that this trait causes. Leave empty for no damage types. |
| GrantsCondition |  | String | GrantedConditionReference | The condition to grant moments before suiciding. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### MapEditorData
Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| RequireTilesets |  | Set of String |  |  |
| ExcludeTilesets |  | Set of String |  |  |
| Categories |  | Collection of String |  |  |
### Mobile
**Unit is able to move.**

Inherits from: [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Locomotor |  | String | LocomotorReference, Require | Which Locomotor does this trait use. Must be defined on the World actor. |
| InitialFacing | 0 | 1D World Angle |  |  |
| TurnSpeed | 512 | 1D World Angle |  | Speed at which the actor turns. |
| Speed | 1 | Integer |  |  |
| AlwaysTurnInPlace | False | Boolean |  | If set to true, this unit will always turn in place instead of following a curved trajectory (like infantry). |
| Cursor | move | String | CursorReference(0) | Cursor to display when a move order can be issued at target location. |
| TerrainCursors |  | Dictionary with Key: String, Value: String | CursorReference(2) | Cursor overrides to display for specific terrain types. A dictionary of [terrain type]: [cursor name]. |
| BlockedCursor | move-blocked | String | CursorReference(0) | Cursor to display when a move order cannot be issued at target location. |
| Voice | Action | String | VoiceReference |  |
| TargetLineColor | 008000 | Color (RRGGBB[AA] notation) |  | Color to use for the target line for regular move orders. |
| PreviewFacing | 384 | 1D World Angle |  | Facing to use for actor previews (map editor, color picker, etc) |
| EditorFacingDisplayOrder | 3 | Integer |  | Display order for the facing slider in the map editor |
| CanMoveBackward | False | Boolean |  | Can move backward if possible |
| BackwardDuration | 40 | Integer |  | After how many ticks the actor will turn forward during backoff |
| RequireForceMoveCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition under which the regular (non-force) move cursor is disabled. |
| ImmovableCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition under which this actor cannot be nudged by other actors. |
| TerrainOrientationAdjustmentMargin | -0c1 | 1D World Distance |  | The distance from the edge of a cell over which the actor will adjust its tilt when moving between cells with different ramp types. -1 means that the actor does not tilt on slopes. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### AlwaysVisible
**The actor is always considered visible for targeting and rendering purposes.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

### FrozenUnderFog
**This actor will remain visible (but not updated visually) under fog, once discovered.**

Inherits from: [`Trait`](#trait).

Requires trait(s): [`Building`](#building).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| AlwaysVisibleRelationships | Ally | PlayerRelationship |  | Players with these relationships can always see the actor. |
### HiddenUnderFog
**The actor stays invisible under fog of war.**

Inherits from: [`HiddenUnderShroud`](#hiddenundershroud), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| AlwaysVisibleRelationships | Ally | PlayerRelationship |  | Players with these relationships can always see the actor. |
| Type | Footprint | VisibilityType |  | Possible values are CenterPosition (reveal when the center is visible) and  Footprint (reveal when any footprint cell is visible). |
### HiddenUnderShroud
**The actor stays invisible under the shroud.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| AlwaysVisibleRelationships | Ally | PlayerRelationship |  | Players with these relationships can always see the actor. |
| Type | Footprint | VisibilityType |  | Possible values are CenterPosition (reveal when the center is visible) and  Footprint (reveal when any footprint cell is visible). |
### WithColoredOverlay
**Display a colored overlay when a timed condition is active.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Color | 80000080 | Color (RRGGBB[AA] notation) |  | Color to overlay. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### CashTricklerMultiplier
**Modifies the cash given by cash tricker traits of this actor.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`CashTrickler`](#cashtrickler).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Modifier | 100 | Integer | Require | Percentage modifier to apply. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### CreatesShroudMultiplier
**Modifies the shroud range created by this actor.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Modifier | 100 | Integer | Require | Percentage modifier to apply. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### DamageMultiplier
**Modifies the damage applied to this actor. Use 0 to make actor invulnerable.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Modifier | 100 | Integer | Require | Percentage modifier to apply. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### DetectCloakedMultiplier
**Modifies the cloak detection range of this actor.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Modifier | 100 | Integer | Require | Percentage modifier to apply. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### FirepowerMultiplier
**Modifies the damage applied by this actor.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Modifier | 100 | Integer | Require | Percentage modifier to apply. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### GainsExperienceMultiplier
**Modifies the experience gathered by this actor.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Modifier | 100 | Integer | Require | Percentage modifier to apply. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### GivesExperienceMultiplier
**Modifies the experience given by this actor.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Modifier | 100 | Integer | Require | Percentage modifier to apply. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### HandicapDamageMultiplier
**Modifies the damage applied to this actor based on the owner's handicap.**

Inherits from: [`Trait`](#trait).

### HandicapFirepowerMultiplier
**Modifies the damage applied by this actor based on the owner's handicap.**

Inherits from: [`Trait`](#trait).

### HandicapProductionTimeMultiplier
**Modifies the production time of this actor based on the producer's handicap.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

### InaccuracyMultiplier
**Modifies the inaccuracy of weapons fired by this actor.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Modifier | 100 | Integer | Require | Percentage modifier to apply. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### PowerMultiplier
**Modifies the power usage/output of this actor.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Modifier | 100 | Integer | Require | Percentage modifier to apply. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### ProductionCostMultiplier
**Modifies the production cost of this actor for a specific queue or when a prerequisite is granted.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Multiplier | 100 | Integer |  | Percentage modifier to apply. |
| Prerequisites |  | Collection of String |  | Only apply this cost change if owner has these prerequisites. |
| Queue |  | Set of String |  | Queues that this cost will apply. |
### ProductionTimeMultiplier
**Modifies the production time of this actor for a specific queue or when a prerequisite is granted.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Multiplier | 100 | Integer |  | Percentage modifier to apply. |
| Prerequisites |  | Collection of String |  | Only apply this time change if owner has these prerequisites. |
| Queue |  | Set of String |  | Queues that this time will apply. |
### RangeMultiplier
**Modifies the range of weapons fired by this actor.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Modifier | 100 | Integer | Require | Percentage modifier to apply. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### ReloadAmmoDelayMultiplier
**Modifies the reload time of ammo pools on this actor.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Modifier | 100 | Integer | Require | Percentage modifier to apply. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### ReloadDelayMultiplier
**Modifies the reload time of weapons fired by this actor.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Modifier | 100 | Integer | Require | Percentage modifier to apply. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### ResourceValueMultiplier
**Modifies the value of resources delivered to this actor.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Modifier | 100 | Integer | Require | Percentage modifier to apply. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### RevealsShroudMultiplier
**Modifies the shroud range revealed by this actor.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Modifier | 100 | Integer | Require | Percentage modifier to apply. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### SpeedMultiplier
**Modifies the movement speed of this actor.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Modifier | 100 | Integer | Require | Percentage modifier to apply. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### MustBeDestroyed
**Actors with this trait must be destroyed for a game to end.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| RequiredForShortGame | False | Boolean |  | In a short game only actors that have this value set to true need to be destroyed. |
### OwnerLostAction
**Perform an action when the actor's owner is defeated.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Action | Kill | OwnerLostActionType | Require | What does this unit do when its owner loses. Allowed values are 'ChangeOwner', 'Dispose', 'Kill' |
| Owner | Neutral | String |  | Map player to use when 'Action' is 'ChangeOwner'. |
| DeathTypes |  | Collection of DamageType |  | The deathtypes used when 'Action' is 'Kill'. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### CloakPaletteEffect
Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

### FlashPaletteEffect
**Used for bursted one-colored whole screen effects. Add this to the world actor.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ExcludePalettes | cursor, chrome, colorpicker, fog, shroud | Set of String |  |  |
| Length | 20 | Integer |  | Measured in ticks. |
| Color | FFFFFF | Color (RRGGBB[AA] notation) |  |  |
| Type |  | String |  | Set this when using multiple independent flash effects. |
### GlobalLightingPaletteEffect
**Used for day/night effects.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ExcludePalettes | cursor, chrome, colorpicker, fog, shroud, alpha | Set of String |  | Do not modify graphics that use any palette in this list. |
| ExcludePalettePrefixes |  | Set of String |  | Do not modify graphics that start with these letters. |
| Red | 1 | Real Number |  |  |
| Green | 1 | Real Number |  |  |
| Blue | 1 | Real Number |  |  |
| Ambient | 1 | Real Number |  |  |
### MenuPaletteEffect
**Fades the world from/to black at the start/end of the game, and can (optionally) desaturate the world**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| FadeLength | 10 | Integer |  | Time (in ticks) to fade between states |
| Effect | None | EffectType |  | Effect style to fade to during gameplay. Accepts values of None or Desaturated. |
| MenuEffect | None | EffectType |  | Effect style to fade to when opening the in-game menu. Accepts values of None, Black or Desaturated. |
### RotationPaletteEffect
**Palette effect used for sprinkle "animations".**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Palettes |  | Set of String |  | Defines to which palettes this effect should be applied to. If none specified, it applies to all palettes not explicitly excluded. |
| Tilesets |  | Set of String |  | Defines for which tileset IDs this effect should be loaded. If none specified, it applies to all tileset IDs not explicitly excluded. |
| ExcludePalettes |  | Set of String |  | Defines which palettes should be excluded from this effect. |
| ExcludeTilesets |  | Set of String |  | Don't apply the effect for these tileset IDs. |
| RotationBase | 96 | Integer |  | Palette index of first RotationRange color. |
| RotationRange | 7 | Integer |  | Range of colors to rotate. |
| RotationStep | 0.25 | Real Number |  | Step towards next color index per tick. |
### ColorPickerPalette
**Create a color picker palette from another palette.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Name |  | String | PaletteDefinition(False), Require | Internal palette name. |
| BasePalette |  | String | PaletteReference(False), Require | The name of the palette to base off. |
| RemapIndex |  | Collection of Integer |  | Remap these indices to player colors. |
| AllowModifiers | True | Boolean |  | Allow palette modifiers to change the palette. |
### FixedColorPalette
**Add this to the World actor definition.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Base | terrain | String | PaletteReference(False) | The name of the palette to base off. |
| Name | resources | String | PaletteDefinition(False) | The name of the resulting palette |
| RemapIndex |  | Collection of Integer |  | Remap these indices to pre-defined colors. |
| Color | 00000000 | Color (RRGGBB[AA] notation) |  | The fixed color to remap. |
| AllowModifiers | True | Boolean |  | Allow palette modifiers to change the palette. |
### IndexedPalette
**Define a palette by swapping palette indices.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Name |  | String | PaletteDefinition(False), Require | Internal palette name |
| BasePalette |  | String | PaletteReference(False) | The name of the palette to base off. |
| Index |  | Collection of Integer | Require | Indices from BasePalette to be swapped with ReplaceIndex. |
| ReplaceIndex |  | Collection of Integer | Require | Indices from BasePalette to replace from Index. |
| AllowModifiers | True | Boolean |  | Allow palette modifiers to change the palette. |
### IndexedPlayerPalette
**Define a player palette by swapping palette indices.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| BasePalette |  | String | PaletteReference(False) | The name of the palette to base off. |
| BaseName | player | String | PaletteDefinition(True) | The prefix for the resulting player palettes |
| RemapIndex |  | Collection of Integer |  | Remap these indices to player colors. |
| AllowModifiers | True | Boolean |  | Allow palette modifiers to change the palette. |
| PlayerIndex |  | Dictionary with Key: String, Value: Collection of Integer |  |  |
### PaletteFromEmbeddedSpritePalette
Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Name |  | String | PaletteDefinition(False), Require | Internal palette name |
| Image |  | String | Require | Sequence image holding the palette definition |
| Sequence |  | String | Require, SequenceReference(Image) | Sequence holding the palette definition |
| AllowModifiers | True | Boolean |  | Allow palette modifiers to change the palette. |
| CursorPalette | False | Boolean |  | Whether this palette is available for cursors. |
### PaletteFromFile
**Load VGA palette (.pal) registers.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Name |  | String | PaletteDefinition(False), Require | Internal palette name |
| Tileset |  | String |  | If defined, load the palette only for this tileset. |
| Filename |  | String | Require | filename to load |
| TransparentIndex | 0 | Collection of Integer |  | Map listed indices to transparent. Ignores previous color. |
| ShadowIndex |  | Collection of Integer |  | Map listed indices to shadow. Ignores previous color. |
| AllowModifiers | True | Boolean |  |  |
| CursorPalette | False | Boolean |  | Whether this palette is available for cursors. |
### PaletteFromGimpOrJascFile
**Load a GIMP .gpl or JASC .pal palette file. Supports per-color alpha.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Name |  | String | PaletteDefinition(False), Require | Palette name used internally. |
| Tilesets |  | Set of String |  | Defines for which tileset IDs this palette should be loaded. If none specified, it applies to all tileset IDs not explicitly excluded. |
| ExcludeTilesets |  | Set of String |  | Don't load palette for these tileset IDs. |
| Filename |  | String | Require | Name of the file to load. |
| Premultiply | True | Boolean |  | Premultiply colors with their alpha values. |
| AllowModifiers | True | Boolean |  |  |
| TransparentIndex | 0 | Integer |  | Index set to be fully transparent/invisible. |
| CursorPalette | False | Boolean |  | Whether this palette is available for cursors. |
### PaletteFromGrayscale
**Creates a greyscale palette without any base palette file.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Name |  | String | PaletteDefinition(False), Require | Internal palette name |
| Tileset |  | String |  | If defined, load the palette only for this tileset. |
| AllowModifiers | True | Boolean |  |  |
| TransparentIndex | 0 | Integer |  | Index set to be fully transparent/invisible. |
### PaletteFromPaletteWithAlpha
**Create a palette by applying alpha transparency to another palette.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Name |  | String | PaletteDefinition(False), Require | Internal palette name |
| BasePalette |  | String | PaletteReference(False), Require | The name of the palette to base off. |
| AllowModifiers | True | Boolean |  | Allow palette modifiers to change the palette. |
| Alpha | 1 | Real Number |  | Alpha component that is applied to the base palette. |
| Premultiply | True | Boolean |  | Premultiply color by the alpha component. |
### PaletteFromPlayerPaletteWithAlpha
**Create player palettes by applying alpha transparency to another player palette.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| BaseName |  | String | Require, PaletteDefinition(True) | The prefix for the resulting player palettes |
| BasePalette |  | String | Require, PaletteReference(True) | The name of the player palette to base off. |
| AllowModifiers | True | Boolean |  | Allow palette modifiers to change the palette. |
| Alpha | 1 | Real Number |  | Alpha component that is applied to the base palette. |
| Premultiply | True | Boolean |  | Premultiply color by the alpha component. |
### PaletteFromPng
**Load a PNG and use its embedded palette.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Name |  | String | PaletteDefinition(False), Require | Internal palette name |
| Tileset |  | String |  | If defined, load the palette only for this tileset. |
| Filename |  | String | Require | Filename to load |
| ShadowIndex |  | Collection of Integer |  | Map listed indices to shadow. Ignores previous color. |
| AllowModifiers | True | Boolean |  |  |
| CursorPalette | False | Boolean |  | Whether this palette is available for cursors. |
### PaletteFromRGBA
**Creates a single color palette without any base palette file.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Name |  | String | PaletteDefinition(False), Require | Internal palette name |
| Tileset |  | String |  | If defined, load the palette only for this tileset. |
| R | 0 | Integer |  | red color component |
| G | 0 | Integer |  | green color component |
| B | 0 | Integer |  | blue color component |
| A | 255 | Integer |  | alpha channel (transparency) |
| AllowModifiers | True | Boolean |  |  |
| TransparentIndex | 0 | Integer |  | Index set to be fully transparent/invisible. |
### PlayerColorPalette
**Add this to the World actor definition.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| BasePalette |  | String | PaletteReference(False) | The name of the palette to base off. |
| BaseName | player | String | PaletteDefinition(True) | The prefix for the resulting player palettes |
| RemapIndex |  | Collection of Integer |  | Remap these indices to player colors. |
| AllowModifiers | True | Boolean |  | Allow palette modifiers to change the palette. |
### Parachutable
**Can be paradropped by a ParaDrop actor.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| KilledOnImpassableTerrain | True | Boolean |  | If we land on invalid terrain for my actor type should we be killed? |
| DamageTypes |  | Collection of DamageType |  | Types of damage that this trait causes to self when 'KilledOnImpassableTerrain' is true. Leave empty for no damage types. |
| Image | explosion | String |  | Image where Ground/WaterCorpseSequence is looked up. |
| GroundCorpseSequence |  | String | SequenceReference(Image) |  |
| GroundCorpsePalette | effect | String | PaletteReference(False) |  |
| GroundImpactSound |  | String |  |  |
| WaterCorpseSequence |  | String | SequenceReference(Image) |  |
| WaterCorpsePalette | effect | String | PaletteReference(False) |  |
| WaterTerrainTypes | Water | Set of String |  | Terrain types on which to display WaterCorpseSequence. |
| WaterImpactSound |  | String |  |  |
| FallRate | 13 | Integer |  |  |
| ParachutingCondition |  | String | GrantedConditionReference | The condition to grant to self while parachuting. |
### ParaDrop
**This unit can spawn and eject other actors while flying.**

Inherits from: [`Trait`](#trait).

Requires trait(s): [`Cargo`](#cargo).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| DropRange | 4c0 | 1D World Distance |  | Distance around the drop-point to unload troops. |
| DropInterval | 5 | Integer |  | Wait at least this many ticks between each drop. |
| ChuteSound |  | String |  | Sound to play when dropping. |
### Passenger
**This actor can enter Cargo actors.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| CargoType |  | String |  |  |
| CustomPipType |  | String |  | If defined, use a custom pip type defined on the transport's WithCargoPipsDecoration.CustomPipSequences list. |
| Weight | 1 | Integer |  |  |
| CargoCondition |  | String | GrantedConditionReference | The condition to grant to when this actor is loaded inside any transport. |
| CargoConditions |  | Dictionary with Key: String, Value: String | ActorReference(None) | Conditions to grant when this actor is loaded inside specified transport. A dictionary of [actor name]: [condition]. |
| Voice | Action | String | VoiceReference |  |
| TargetLineColor | 008000 | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| RequireForceMoveCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition under which the regular (non-force) enter cursor is disabled. |
| EnterCursor | enter | String | CursorReference(0) | Cursor to display when able to enter target actor. |
| EnterBlockedCursor | enter-blocked | String | CursorReference(0) | Cursor to display when unable to enter target actor. |
### AllyRepair
**Attach this to the player actor to allow building repair by team mates.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

### BaseAttackNotifier
**Plays an audio notification and shows a radar ping when a building is attacked. Attach this to the player actor.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| NotifyInterval | 30000 | Integer |  | Minimum duration (in milliseconds) between notification events. |
| RadarPingColor | FF0000 | Color (RRGGBB[AA] notation) |  |  |
| RadarPingDuration | 250 | Integer |  | Length of time (in ticks) to display a location ping in the minimap. |
| Notification | BaseAttack | String | NotificationReference(Speech) | Speech notification type to play. |
| AllyNotification |  | String | NotificationReference(Speech) | Speech notification to play to allies when under attack. Won't play a notification to allies if this is null. |
### ClassicParallelProductionQueue
**Attach this to the player actor (not a building!) to define a new shared build queue. Will only work together with the Production: trait on the actor that actually does the production. You will also want to add PrimaryBuildings: to let the user choose where new units should exit. The production speed depends on the number of production buildings and units queued at the same time.**

Inherits from: [`ProductionQueue`](#productionqueue), [`Trait`](#trait).

Requires trait(s): [`PlayerResources`](#playerresources), [`TechTree`](#techtree).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| SpeedUp | False | Boolean |  | If you build more actors of the same type, the same queue will get its build time lowered for every actor produced there. |
| BuildingCountBuildTimeMultipliers | 100, 86, 75, 67, 60, 55, 50 | Collection of Integer |  | Every time another production building of the same queue is constructed, the build times of all actors in the queue modified by a percentage of the original time. |
| ParallelPenaltyBuildTimeMultipliers | 100, 116, 133, 150, 166, 183, 200, 216, 233, 250 | Collection of Integer |  | Build time modifier multiplied by the number of parallel production for producing different actors at the same time. |
| Type |  | String | Require | What kind of production will be added (e.g. Building, Infantry, Vehicle, ...) |
| DisplayOrder | 0 | Integer |  | The value used when ordering this for display (e.g. in the Spectator UI). |
| Group |  | String |  | Group queues from separate buildings together into the same tab. |
| Factions |  | Set of String |  | Only enable this queue for certain factions. |
| Sticky | True | Boolean |  | Should the prerequisite remain enabled if the owner changes? |
| DisallowPaused | False | Boolean |  | Should right clicking on the icon instantly cancel the production instead of putting it on hold? |
| BuildDurationModifier | 100 | Integer |  | This percentage value is multiplied with actor cost to translate into build time (lower means faster). |
| ItemLimit | 999 | Integer |  | Maximum number of a single actor type that can be queued (0 = infinite). |
| QueueLimit | 0 | Integer |  | Maximum number of items that can be queued across all actor types (0 = infinite). |
| LowPowerModifier | 100 | Integer |  | The build time is multiplied with this percentage on low power. |
| InfiniteBuildLimit | -1 | Integer |  | Production items that have more than this many items in the queue will be produced in a loop. |
| ReadyAudio |  | String | NotificationReference(Speech) | Notification played when production is complete. The filename of the audio is defined per faction in notifications.yaml. |
| ReadyTextNotification |  | String |  | Notification displayed when production is complete. |
| BlockedAudio |  | String | NotificationReference(Speech) | Notification played when you can't train another actor when the build limit exceeded or the exit is jammed. The filename of the audio is defined per faction in notifications.yaml. |
| BlockedTextNotification |  | String |  | Notification displayed when you can't train another actor when the build limit exceeded or the exit is jammed. |
| LimitedAudio |  | String | NotificationReference(Speech) | Notification played when you can't queue another actor when the queue length limit is exceeded. The filename of the audio is defined per faction in notifications.yaml. |
| LimitedTextNotification |  | String |  | Notification displayed when you can't queue another actor when the queue length limit is exceeded. |
| CannotPlaceAudio |  | String | NotificationReference(Speech) | Notification played when you can't place a building. Overrides PlaceBuilding.CannotPlaceNotification for this queue. The filename of the audio is defined per faction in notifications.yaml. |
| QueuedAudio |  | String | NotificationReference(Speech) | Notification played when user clicks on the build palette icon. The filename of the audio is defined per faction in notifications.yaml. |
| QueuedTextNotification |  | String |  | Notification displayed when user clicks on the build palette icon. |
| OnHoldAudio |  | String | NotificationReference(Speech) | Notification played when player right-clicks on the build palette icon. The filename of the audio is defined per faction in notifications.yaml. |
| OnHoldTextNotification |  | String |  | Notification displayed when player right-clicks on the build palette icon. |
| CancelledAudio |  | String | NotificationReference(Speech) | Notification played when player right-clicks on a build palette icon that is already on hold. The filename of the audio is defined per faction in notifications.yaml. |
| CancelledTextNotification |  | String |  | Notification displayed when player right-clicks on a build palette icon that is already on hold. |
### ClassicProductionQueue
**Attach this to the player actor (not a building!) to define a new shared build queue. Will only work together with the Production: trait on the actor that actually does the production. You will also want to add PrimaryBuildings: to let the user choose where new units should exit.**

Inherits from: [`ProductionQueue`](#productionqueue), [`Trait`](#trait).

Requires trait(s): [`PlayerResources`](#playerresources), [`TechTree`](#techtree).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| SpeedUp | False | Boolean |  | If you build more actors of the same type, the same queue will get its build time lowered for every actor produced there. |
| BuildTimeSpeedReduction | 100, 86, 75, 67, 60, 55, 50 | Collection of Integer |  | Every time another production building of the same queue is constructed, the build times of all actors in the queue decreased by a percentage of the original time. |
| Type |  | String | Require | What kind of production will be added (e.g. Building, Infantry, Vehicle, ...) |
| DisplayOrder | 0 | Integer |  | The value used when ordering this for display (e.g. in the Spectator UI). |
| Group |  | String |  | Group queues from separate buildings together into the same tab. |
| Factions |  | Set of String |  | Only enable this queue for certain factions. |
| Sticky | True | Boolean |  | Should the prerequisite remain enabled if the owner changes? |
| DisallowPaused | False | Boolean |  | Should right clicking on the icon instantly cancel the production instead of putting it on hold? |
| BuildDurationModifier | 100 | Integer |  | This percentage value is multiplied with actor cost to translate into build time (lower means faster). |
| ItemLimit | 999 | Integer |  | Maximum number of a single actor type that can be queued (0 = infinite). |
| QueueLimit | 0 | Integer |  | Maximum number of items that can be queued across all actor types (0 = infinite). |
| LowPowerModifier | 100 | Integer |  | The build time is multiplied with this percentage on low power. |
| InfiniteBuildLimit | -1 | Integer |  | Production items that have more than this many items in the queue will be produced in a loop. |
| ReadyAudio |  | String | NotificationReference(Speech) | Notification played when production is complete. The filename of the audio is defined per faction in notifications.yaml. |
| ReadyTextNotification |  | String |  | Notification displayed when production is complete. |
| BlockedAudio |  | String | NotificationReference(Speech) | Notification played when you can't train another actor when the build limit exceeded or the exit is jammed. The filename of the audio is defined per faction in notifications.yaml. |
| BlockedTextNotification |  | String |  | Notification displayed when you can't train another actor when the build limit exceeded or the exit is jammed. |
| LimitedAudio |  | String | NotificationReference(Speech) | Notification played when you can't queue another actor when the queue length limit is exceeded. The filename of the audio is defined per faction in notifications.yaml. |
| LimitedTextNotification |  | String |  | Notification displayed when you can't queue another actor when the queue length limit is exceeded. |
| CannotPlaceAudio |  | String | NotificationReference(Speech) | Notification played when you can't place a building. Overrides PlaceBuilding.CannotPlaceNotification for this queue. The filename of the audio is defined per faction in notifications.yaml. |
| QueuedAudio |  | String | NotificationReference(Speech) | Notification played when user clicks on the build palette icon. The filename of the audio is defined per faction in notifications.yaml. |
| QueuedTextNotification |  | String |  | Notification displayed when user clicks on the build palette icon. |
| OnHoldAudio |  | String | NotificationReference(Speech) | Notification played when player right-clicks on the build palette icon. The filename of the audio is defined per faction in notifications.yaml. |
| OnHoldTextNotification |  | String |  | Notification displayed when player right-clicks on the build palette icon. |
| CancelledAudio |  | String | NotificationReference(Speech) | Notification played when player right-clicks on a build palette icon that is already on hold. The filename of the audio is defined per faction in notifications.yaml. |
| CancelledTextNotification |  | String |  | Notification displayed when player right-clicks on a build palette icon that is already on hold. |
### ConquestVictoryConditions
Inherits from: [`Trait`](#trait).

Requires trait(s): [`MissionObjectives`](#missionobjectives).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| NotificationDelay | 1500 | Integer |  | Delay for the end game notification in milliseconds. |
| Objective | Destroy all opposition! | String |  | Description of the objective. |
| SuppressNotifications | False | Boolean |  | Disable the win/loss messages and audio notifications? |
### DeveloperMode
**Attach this to the player actor.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| CheckboxLabel | Debug Menu | String |  | Descriptive label for the developer mode checkbox in the lobby. |
| CheckboxDescription | Enables cheats and developer commands | String |  | Tooltip description for the developer mode checkbox in the lobby. |
| CheckboxEnabled | False | Boolean |  | Default value of the developer mode checkbox in the lobby. |
| CheckboxLocked | False | Boolean |  | Prevent the developer mode state from being changed in the lobby. |
| CheckboxVisible | True | Boolean |  | Whether to display the developer mode checkbox in the lobby. |
| CheckboxDisplayOrder | 0 | Integer |  | Display order for the developer mode checkbox in the lobby. |
| Cash | 20000 | Integer |  | Default cash bonus granted by the give cash cheat. |
| ResourceGrowth | 100 | Integer |  | Growth steps triggered by the grow resources button. |
| FastBuild | False | Boolean |  | Enable the fast build cheat by default. |
| FastCharge | False | Boolean |  | Enable the fast support powers cheat by default. |
| DisableShroud | False | Boolean |  | Enable the disable visibility cheat by default. |
| UnlimitedPower | False | Boolean |  | Enable the unlimited power cheat by default. |
| BuildAnywhere | False | Boolean |  | Enable the build anywhere cheat by default. |
| PathDebug | False | Boolean |  | Enable the path debug overlay by default. |
### DummyBot
**A placeholder bot that doesn't do anything.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Name | Unnamed Bot | String |  | Human-readable name this bot uses. |
| Type |  | String | Require | Internal id for this bot. |
### EnemyWatcher
**Tracks neutral and enemy actors' visibility and notifies the player. Attach this to the player actor. The actors to track need the 'AnnounceOnSeen' trait.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ScanInterval | 25 | Integer |  | Interval in ticks between scanning for enemies. |
| NotificationInterval | 750 | Integer |  | Minimal ticks in-between notifications. |
### GameSaveViewportManager
Inherits from: [`Trait`](#trait).

### GrantConditionOnPrerequisiteManager
**Attach this to the player actor.**

Inherits from: [`Trait`](#trait).

Requires trait(s): [`TechTree`](#techtree).

### HarvesterAttackNotifier
**Plays an audio notification and shows a radar ping when a harvester is attacked. Attach this to the player actor.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| NotifyInterval | 30000 | Integer |  | Minimum duration (in milliseconds) between notification events. |
| RadarPingColor | FF0000 | Color (RRGGBB[AA] notation) |  |  |
| RadarPingDuration | 250 | Integer |  | Length of time (in ticks) to display a location ping in the minimap. |
| Notification | HarvesterAttack | String | NotificationReference(Speech) | Speech notification type to play. |
### LobbyPrerequisiteCheckbox
**Enables defined prerequisites at game start for all players if the checkbox is enabled.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ID |  | String | Require | Internal id for this checkbox. |
| Label |  | String | Require | Display name for this checkbox. |
| Description |  | String |  | Description name for this checkbox. |
| Enabled | False | Boolean |  | Default value of the checkbox in the lobby. |
| Locked | False | Boolean |  | Prevent the checkbox from being changed from its default value. |
| Visible | True | Boolean |  | Display the checkbox in the lobby. |
| DisplayOrder | 0 | Integer |  | Display order for the checkbox in the lobby. |
| Prerequisites |  | Set of String | Require | Prerequisites to grant when this checkbox is enabled. |
### MissionObjectives
Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Cooperative | False | Boolean |  | Set this to true if multiple cooperative players have a distinct set of objectives that each of them has to complete to win the game. This is mainly useful for multiplayer coop missions. Do not use this for skirmish team games. |
| EarlyGameOver | False | Boolean |  | If set to true, this setting causes the game to end immediately once the first player (or team of cooperative players) fails or completes his objectives.  If set to false, players that fail their objectives will stick around and become observers. |
| GameOverDelay | 1500 | Integer |  | Delay between the game over condition being met, and the game actually ending, in milliseconds. |
| WinNotification |  | String | NotificationReference(Speech) |  |
| WinTextNotification |  | String |  |  |
| LoseNotification |  | String | NotificationReference(Speech) |  |
| LoseTextNotification |  | String |  |  |
| LeaveNotification |  | String | NotificationReference(Speech) |  |
| LeaveTextNotification |  | String |  |  |
### ObjectivesPanel
**Provides game mode progress information for players. Goes on WorldActor - observers don't have a player it can live on. Current options for PanelName are 'SKIRMISH_STATS' and 'MISSION_OBJECTIVES'.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| PanelName |  | String |  |  |
| ExitDelay | 1400 | Integer |  | in ms |
### ModularBot
**Bot that uses BotModules.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Type |  | String | Require | Internal id for this bot. |
| Name | Unnamed Bot | String |  | Human-readable name this bot uses. |
| MinOrderQuotientPerTick | 5 | Integer |  | Minimum portion of pending orders to issue each tick (e.g. 5 issues at least 1/5th of all pending orders). Excess orders remain queued for subsequent ticks. |
### ParallelProductionQueue
Inherits from: [`ProductionQueue`](#productionqueue), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Type |  | String | Require | What kind of production will be added (e.g. Building, Infantry, Vehicle, ...) |
| DisplayOrder | 0 | Integer |  | The value used when ordering this for display (e.g. in the Spectator UI). |
| Group |  | String |  | Group queues from separate buildings together into the same tab. |
| Factions |  | Set of String |  | Only enable this queue for certain factions. |
| Sticky | True | Boolean |  | Should the prerequisite remain enabled if the owner changes? |
| DisallowPaused | False | Boolean |  | Should right clicking on the icon instantly cancel the production instead of putting it on hold? |
| BuildDurationModifier | 100 | Integer |  | This percentage value is multiplied with actor cost to translate into build time (lower means faster). |
| ItemLimit | 999 | Integer |  | Maximum number of a single actor type that can be queued (0 = infinite). |
| QueueLimit | 0 | Integer |  | Maximum number of items that can be queued across all actor types (0 = infinite). |
| LowPowerModifier | 100 | Integer |  | The build time is multiplied with this percentage on low power. |
| InfiniteBuildLimit | -1 | Integer |  | Production items that have more than this many items in the queue will be produced in a loop. |
| ReadyAudio |  | String | NotificationReference(Speech) | Notification played when production is complete. The filename of the audio is defined per faction in notifications.yaml. |
| ReadyTextNotification |  | String |  | Notification displayed when production is complete. |
| BlockedAudio |  | String | NotificationReference(Speech) | Notification played when you can't train another actor when the build limit exceeded or the exit is jammed. The filename of the audio is defined per faction in notifications.yaml. |
| BlockedTextNotification |  | String |  | Notification displayed when you can't train another actor when the build limit exceeded or the exit is jammed. |
| LimitedAudio |  | String | NotificationReference(Speech) | Notification played when you can't queue another actor when the queue length limit is exceeded. The filename of the audio is defined per faction in notifications.yaml. |
| LimitedTextNotification |  | String |  | Notification displayed when you can't queue another actor when the queue length limit is exceeded. |
| CannotPlaceAudio |  | String | NotificationReference(Speech) | Notification played when you can't place a building. Overrides PlaceBuilding.CannotPlaceNotification for this queue. The filename of the audio is defined per faction in notifications.yaml. |
| QueuedAudio |  | String | NotificationReference(Speech) | Notification played when user clicks on the build palette icon. The filename of the audio is defined per faction in notifications.yaml. |
| QueuedTextNotification |  | String |  | Notification displayed when user clicks on the build palette icon. |
| OnHoldAudio |  | String | NotificationReference(Speech) | Notification played when player right-clicks on the build palette icon. The filename of the audio is defined per faction in notifications.yaml. |
| OnHoldTextNotification |  | String |  | Notification displayed when player right-clicks on the build palette icon. |
| CancelledAudio |  | String | NotificationReference(Speech) | Notification played when player right-clicks on a build palette icon that is already on hold. The filename of the audio is defined per faction in notifications.yaml. |
| CancelledTextNotification |  | String |  | Notification displayed when player right-clicks on a build palette icon that is already on hold. |
### PlaceBeacon
**A beacon that is constructed from a circle sprite that is animated once and a moving arrow sprite.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Duration | 750 | Integer |  |  |
| NotificationType | Sounds | String |  |  |
| Notification | Beacon | String | NotificationReference(None) |  |
| IsPlayerPalette | True | Boolean |  |  |
| Palette | player | String | PaletteReference(IsPlayerPalette) |  |
| BeaconImage | beacon | String |  |  |
| BeaconSequence |  | String | SequenceReference(BeaconImage) |  |
| ArrowSequence | arrow | String | SequenceReference(BeaconImage) |  |
| CircleSequence | circles | String | SequenceReference(BeaconImage) |  |
### PlaceBuilding
**Allows the player to execute build orders.  Attach this to the player actor.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| NewOptionsNotificationDelay | 10 | Integer |  | Play NewOptionsNotification this many ticks after building placement. |
| NewOptionsNotification |  | String | NotificationReference(Speech) | Speech notification to play after building placement if new construction options are available. |
| NewOptionsTextNotification |  | String |  | Text notification to display after building placement if new construction options are available. |
| CannotPlaceNotification |  | String | NotificationReference(Speech) | Speech notification to play if building placement is not possible. |
| CannotPlaceTextNotification |  | String |  | Text notification to display if building placement is not possible. |
| ToggleVariantKey | OpenRA.HotkeyReference | HotkeyReference |  | Hotkey to toggle between PlaceBuildingVariants when placing a structure. |
### PlayerExperience
**This trait can be used to track player experience based on units killed with the `GivesExperience` trait. It can also be used as a point score system in scripted maps, for example. Attach this to the player actor.**

Inherits from: [`Trait`](#trait).

### PlayerRadarTerrain
Inherits from: [`Trait`](#trait).

Requires trait(s): [`Shroud`](#shroud).

### PlayerResources
Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| DefaultCashDropdownLabel | Starting Cash | String |  | Descriptive label for the starting cash option in the lobby. |
| DefaultCashDropdownDescription | The amount of cash that players start with | String |  | Tooltip description for the starting cash option in the lobby. |
| SelectableCash | 2500, 5000, 10000, 20000 | Collection of Integer |  | Starting cash options that are available in the lobby options. |
| DefaultCash | 5000 | Integer |  | Default starting cash option: should be one of the SelectableCash options. |
| DefaultCashDropdownLocked | False | Boolean |  | Force the DefaultCash option by disabling changes in the lobby. |
| DefaultCashDropdownVisible | True | Boolean |  | Whether to display the DefaultCash option in the lobby. |
| DefaultCashDropdownDisplayOrder | 0 | Integer |  | Display order for the DefaultCash option. |
| InsufficientFundsNotification |  | String | NotificationReference(Speech) | Speech notification to play when the player does not have any funds. |
| InsufficientFundsTextNotification |  | String |  | Text notification to display when the player does not have any funds. |
| InsufficientFundsNotificationInterval | 30000 | Integer |  | Delay (in ticks) during which warnings will be muted. |
| CashTickUpNotification |  | String | NotificationReference(Sounds) |  |
| CashTickDownNotification |  | String | NotificationReference(Sounds) |  |
| ResourceValues |  | Dictionary with Key: String, Value: Integer |  | Monetary value of each resource type. Dictionary of [resource type]: [value per unit]. |
### PlayerStatistics
**Attach this to the player actor to collect observer stats.**

Inherits from: [`Trait`](#trait).

### UpdatesPlayerStatistics
**Attach this to a unit to update observer stats.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| AddToArmyValue | False | Boolean |  | Add to army value in statistics |
| AddToAssetsValue | True | Boolean |  | Add to assets value in statistics |
| OverrideActor |  | String | ActorReference(None) | Count this actor as a different type in the spectator army display. |
### ProductionQueue
**Attach this to an actor (usually a building) to let it produce units or construct buildings. If one builds another actor of this type, he will get a separate queue to create two actors at the same time. Will only work together with the Production: trait.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Type |  | String | Require | What kind of production will be added (e.g. Building, Infantry, Vehicle, ...) |
| DisplayOrder | 0 | Integer |  | The value used when ordering this for display (e.g. in the Spectator UI). |
| Group |  | String |  | Group queues from separate buildings together into the same tab. |
| Factions |  | Set of String |  | Only enable this queue for certain factions. |
| Sticky | True | Boolean |  | Should the prerequisite remain enabled if the owner changes? |
| DisallowPaused | False | Boolean |  | Should right clicking on the icon instantly cancel the production instead of putting it on hold? |
| BuildDurationModifier | 100 | Integer |  | This percentage value is multiplied with actor cost to translate into build time (lower means faster). |
| ItemLimit | 999 | Integer |  | Maximum number of a single actor type that can be queued (0 = infinite). |
| QueueLimit | 0 | Integer |  | Maximum number of items that can be queued across all actor types (0 = infinite). |
| LowPowerModifier | 100 | Integer |  | The build time is multiplied with this percentage on low power. |
| InfiniteBuildLimit | -1 | Integer |  | Production items that have more than this many items in the queue will be produced in a loop. |
| ReadyAudio |  | String | NotificationReference(Speech) | Notification played when production is complete. The filename of the audio is defined per faction in notifications.yaml. |
| ReadyTextNotification |  | String |  | Notification displayed when production is complete. |
| BlockedAudio |  | String | NotificationReference(Speech) | Notification played when you can't train another actor when the build limit exceeded or the exit is jammed. The filename of the audio is defined per faction in notifications.yaml. |
| BlockedTextNotification |  | String |  | Notification displayed when you can't train another actor when the build limit exceeded or the exit is jammed. |
| LimitedAudio |  | String | NotificationReference(Speech) | Notification played when you can't queue another actor when the queue length limit is exceeded. The filename of the audio is defined per faction in notifications.yaml. |
| LimitedTextNotification |  | String |  | Notification displayed when you can't queue another actor when the queue length limit is exceeded. |
| CannotPlaceAudio |  | String | NotificationReference(Speech) | Notification played when you can't place a building. Overrides PlaceBuilding.CannotPlaceNotification for this queue. The filename of the audio is defined per faction in notifications.yaml. |
| QueuedAudio |  | String | NotificationReference(Speech) | Notification played when user clicks on the build palette icon. The filename of the audio is defined per faction in notifications.yaml. |
| QueuedTextNotification |  | String |  | Notification displayed when user clicks on the build palette icon. |
| OnHoldAudio |  | String | NotificationReference(Speech) | Notification played when player right-clicks on the build palette icon. The filename of the audio is defined per faction in notifications.yaml. |
| OnHoldTextNotification |  | String |  | Notification displayed when player right-clicks on the build palette icon. |
| CancelledAudio |  | String | NotificationReference(Speech) | Notification played when player right-clicks on a build palette icon that is already on hold. The filename of the audio is defined per faction in notifications.yaml. |
| CancelledTextNotification |  | String |  | Notification displayed when player right-clicks on a build palette icon that is already on hold. |
### ProvidesPrerequisite
Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Prerequisite |  | String |  | The prerequisite type that this provides. If left empty it defaults to the actor's name. |
| RequiresPrerequisites |  | Collection of String |  | Only grant this prerequisite when you have these prerequisites. |
| Factions |  | Set of String |  | Only grant this prerequisite for certain factions. |
| ResetOnOwnerChange | False | Boolean |  | Should it recheck everything when it is captured? |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### ProvidesTechPrerequisite
Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Id |  | String |  | Internal id for this tech level. |
| Name |  | String |  | Name shown in the lobby options. |
| Prerequisites |  | Collection of String |  | Prerequisites to grant when this tech level is active. |
### ResourceStorageWarning
**Provides the player with an audible warning when their storage is nearing full.**

Inherits from: [`Trait`](#trait).

Requires trait(s): [`PlayerResources`](#playerresources).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| AdviceInterval | 20000 | Integer |  | Interval (in milliseconds) at which to check if more storage is needed. |
| Threshold | 80 | Integer |  | The percentage threshold above which a warning is played. |
| Notification | SilosNeeded | String | NotificationReference(Speech) | Speech to play for the warning. |
| TextNotification |  | String |  | Text to display for the warning. |
### StrategicPoint
**Used to mark a place that needs to be in possession for StrategicVictoryConditions.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

### StrategicVictoryConditions
**Allows King of the Hill (KotH) style gameplay.**

Inherits from: [`Trait`](#trait).

Requires trait(s): [`MissionObjectives`](#missionobjectives).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| HoldDuration | 7500 | Integer |  | Amount of time (in game ticks) that the player has to hold all the strategic points. Defaults to 7500 ticks (5 minutes at default speed). |
| ResetOnHoldLost | True | Boolean |  | Should the timer reset when the player loses hold of a strategic point. |
| RatioRequired | 50 | Integer |  | Percentage of all strategic points the player has to hold to win. |
| NotificationDelay | 1500 | Integer |  | Delay for the end game notification in milliseconds. |
| Objective | Hold all the strategic positions! | String |  | Description of the objective |
| SuppressNotifications | False | Boolean |  | Disable the win/loss messages and audio notifications? |
### TechTree
**Manages build limits and pre-requisites.  Attach this to the player actor.**

Inherits from: [`Trait`](#trait).

### Plug
Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Type |  | String | Require | Plug type (matched against Conditions in Pluggable) |
### Pluggable
Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Offset | 0,0 | 2D Cell Vector |  | Footprint cell offset where a plug can be placed. |
| Conditions |  | Dictionary with Key: String, Value: String | Require | Conditions to grant for each accepted plug type. Key is the plug type. Value is the condition that is granted when the plug is enabled. |
| Requirements |  | Dictionary with Key: String, Value: BooleanExpression |  | Requirements for accepting a plug type. Key is the plug type that the requirements applies to. Value is the condition expression defining the requirements to place the plug. |
| EditorOptions |  | Dictionary with Key: String, Value: String |  | Options to display in the map editor. Key is the plug type that the requirements applies to. Value is the label that is displayed in the actor editor dropdown. |
| EmptyOption | Empty | String |  | Label to use for an empty plug socket. |
| EditorDisplayOrder | 5 | Integer |  | Display order for the dropdown in the map editor |
### AffectedByPowerOutage
**Disables the actor when a power outage is triggered (see `InfiltrateForPowerOutage` for more information).**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Condition |  | String | GrantedConditionReference | The condition to grant while there is a power outage. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### PowerManager
**Attach this to the player actor.**

Inherits from: [`Trait`](#trait).

Requires trait(s): [`DeveloperMode`](#developermode).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| AdviceInterval | 10000 | Integer |  | Interval (in milliseconds) at which to warn the player of low power. |
| SpeechNotification |  | String | NotificationReference(Speech) |  |
| TextNotification |  | String |  |  |
### Power
Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Amount | 0 | Integer |  | If negative, it will drain power. If positive, it will provide power. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### ScalePowerWithHealth
**Scale power amount with the current health.**

Inherits from: [`Trait`](#trait).

Requires trait(s): [`Power`](#power).

### PowerTooltip
**Shown power info on the build palette widget.**

Inherits from: [`Trait`](#trait).

### ProducibleWithLevel
**Actors possessing this trait should define the GainsExperience trait. When the prerequisites are fulfilled,  this trait grants a level-up to newly spawned actors.**

Inherits from: [`Trait`](#trait).

Requires trait(s): [`GainsExperience`](#gainsexperience).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Prerequisites |  | Collection of String |  |  |
| InitialLevels | 1 | Integer |  | Number of levels to give to the actor on creation. |
| SuppressLevelupAnimation | True | Boolean |  | Should the level-up animation be suppressed when actor is created? |
### Production
**This unit has access to build queues.**

Inherits from: [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Produces |  | Collection of String | Require | e.g. Infantry, Vehicles, Aircraft, Buildings |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### ProductionFromMapEdge
**Produce a unit on the closest map edge cell and move into the world.**

Inherits from: [`Production`](#production), [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Produces |  | Collection of String | Require | e.g. Infantry, Vehicles, Aircraft, Buildings |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### ProductionParadrop
**Deliver the unit in production via paradrop.**

Inherits from: [`Production`](#production), [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`Exit`](#exit).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ActorType | badr | String | ActorReference(OpenRA.Mods.Common.Traits.AircraftInfo, OpenRA.Mods.Common, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null) | Cargo aircraft used. Must have Aircraft trait. |
| ChuteSound |  | String |  | Sound to play when dropping the unit. |
| ReadyAudio |  | String | NotificationReference(Speech) | Speech notification to play when dropping the unit. |
| ReadyTextNotification |  | String |  | Text notification to display when dropping the unit. |
| Produces |  | Collection of String | Require | e.g. Infantry, Vehicles, Aircraft, Buildings |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### ProductionQueueFromSelection
Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ProductionTabsWidget |  | String |  |  |
| ProductionPaletteWidget |  | String |  |  |
### ProximityCaptor
**Actor can capture ProximityCapturable actors.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Types |  | Collection of CaptureType | Require |  |
### ProximityCapturable
**Actor can be captured by units in a specified proximity.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Range | 5c0 | 1D World Distance |  | Maximum range at which a ProximityCaptor actor can initiate the capture. |
| CaptorTypes | Player, Vehicle, Tank, Infantry | Collection of CaptureType |  | Allowed ProximityCaptor actors to capture this actor. |
| MustBeClear | False | Boolean |  | If set, the capturing process stops immediately after another player comes into Range. |
| Sticky | False | Boolean |  | If set, the ownership will not revert back when the captor leaves the area. |
| Permanent | False | Boolean |  | If set, the actor can only be captured via this logic once. This option implies the `Sticky` behaviour as well. |
### QuantizeFacingsFromSequence
**Derive facings from sprite body sequence.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`RenderSprites`](#rendersprites).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Sequence | idle | String | SequenceReference(None) | Defines sequence to derive facings from. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### Rearmable
Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| RearmActors |  | Set of String | ActorReference(None), Require | Actors that this actor can dock to and get rearmed by. |
| AmmoPools | primary | Set of String |  | Name(s) of AmmoPool(s) that use this trait to rearm. |
### RejectsOrders
**Can be used to make a unit partly uncontrollable by the player.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Reject |  | Set of String |  | Explicit list of rejected orders. Leave empty to reject all minus those listed under Except. |
| Except |  | Set of String |  | List of orders that should *not* be rejected. Also overrides other instances of this trait's Reject fields. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### ReloadAmmoPool
**Reloads an ammo pool.**

Inherits from: [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| AmmoPool | primary | String |  | Reload ammo pool with this name. |
| Delay | 50 | Integer |  | Reload time in ticks per Count. |
| Count | 1 | Integer |  | How much ammo is reloaded after Delay. |
| ResetOnFire | False | Boolean |  | Whether or not reload timer should be reset when ammo has been fired. |
| Sound |  | String |  | Play this sound each time ammo is reloaded. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### Contrail
**Draw a colored contrail behind this actor when they move.**

Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

Requires trait(s): [`BodyOrientation`](#bodyorientation).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Offset | 0,0,0 | 3D World Vector |  | Position relative to body |
| ZOffset | 0 | Integer |  | Offset for Z sorting. |
| TrailLength | 25 | Integer |  | Length of the trail (in ticks). |
| TrailWidth | 0c64 | 1D World Distance |  | Width of the trail. |
| Color | FFFFFF | Color (RRGGBB[AA] notation) |  | RGB color of the contrail. |
| UsePlayerColor | True | Boolean |  | Use player remap color instead of a custom color? |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### CustomTerrainDebugOverlay
**Displays custom terrain types.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Font | TinyBold | String |  |  |
### DrawLineToTarget
**Renders target lines between order waypoints.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Delay | 2400 | Integer |  | Delay (in milliseconds) before the target lines disappear. |
| LineWidth | 1 | Integer |  | Width (in pixels) of the target lines. |
| QueuedLineWidth | 1 | Integer |  | Width (in pixels) of the queued target lines. |
| MarkerWidth | 2 | Integer |  | Width (in pixels) of the end node markers. |
| QueuedMarkerWidth | 2 | Integer |  | Width (in pixels) of the queued end node markers. |
### RenderJammerCircle
Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Color | FF000080 | Color (RRGGBB[AA] notation) |  | Range circle color. |
| Width | 1 | Real Number |  | Range circle line width. |
| BorderColor | 00000060 | Color (RRGGBB[AA] notation) |  | Range circle border color. |
| BorderWidth | 3 | Real Number |  | Range circle border width. |
### RenderShroudCircle
Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Color | 00FFFF80 | Color (RRGGBB[AA] notation) |  | Color of the circle. |
| Width | 1 | Real Number |  | Range circle line width. |
| BorderColor | 00000060 | Color (RRGGBB[AA] notation) |  | Border color of the circle. |
| BorderWidth | 3 | Real Number |  | Range circle border width. |
### Repairable
**This actor can be sent to a structure for repairs.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| RepairActors |  | Set of String | ActorReference(None), Require |  |
| Voice | Action | String | VoiceReference |  |
| HpPerStep | -1 | Integer |  | The amount the unit will be repaired at each step. Use -1 for fallback behavior where HpPerStep from RepairsUnits trait will be used. |
| RequireForceMoveCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition under which the regular (non-force) enter cursor is disabled. |
| EnterCursor | enter | String | CursorReference(0) | Cursor to display when able to be repaired at target actor. |
| EnterBlockedCursor | enter-blocked | String | CursorReference(0) | Cursor to display when unable to be repaired at target actor. |
### RepairableNear
Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| RepairActors |  | Set of String | ActorReference(None), Require |  |
| CloseEnough | 4c0 | 1D World Distance |  |  |
| Voice | Action | String | VoiceReference |  |
| RequireForceMoveCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition under which the regular (non-force) enter cursor is disabled. |
| EnterCursor | enter | String | CursorReference(0) | Cursor to display when able to be repaired near target actor. |
| EnterBlockedCursor | enter-blocked | String | CursorReference(0) | Cursor to display when unable to be repaired near target actor. |
### RepairsBridges
**Can enter a BridgeHut or LegacyBridgeHut to trigger a repair.**

Inherits from: [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Voice | Action | String | VoiceReference |  |
| TargetLineColor | FFFF00 | Color (RRGGBB[AA] notation) |  | Color to use for the target line. |
| EnterBehaviour | Dispose | EnterBehaviour |  | Behaviour when entering the structure. Possible values are Exit, Suicide, Dispose. |
| TargetCursor | goldwrench | String | CursorReference(0) | Cursor to display when targeting an unrepaired bridge. |
| TargetBlockedCursor | goldwrench-blocked | String | CursorReference(0) | Cursor to display when repairing is denied. |
| RepairNotification |  | String | NotificationReference(Speech) | Speech notification to play when a bridge is repaired. |
| RepairTextNotification |  | String |  | Text notification to display when a bridge is repaired. |
### RepairsUnits
Inherits from: [`PausableConditionalTrait`](#pausableconditionaltrait), [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ValuePercentage | 20 | Integer |  | Cost in % of the unit value to fully repair the unit. |
| HpPerStep | 10 | Integer |  |  |
| Interval | 24 | Integer |  | Time (in ticks) between two repair steps. |
| RepairDamageTypes |  | Collection of DamageType |  | Damage types used for the repair. |
| StartRepairingNotification |  | String | NotificationReference(Speech) | Speech notification played when starting to repair a unit. |
| StartRepairingTextNotification |  | String |  | Text notification displayed when starting to repair a unit. |
| FinishRepairingNotification |  | String | NotificationReference(Speech) | Speech notification played when repairing a unit is done. |
| FinishRepairingTextNotification |  | String |  | Text notification displayed when repairing a unit is done. |
| PlayerExperience | 0 | Integer |  | Experience gained by the player owning this actor for repairing an allied unit. |
| PauseOnCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to pause this trait. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### Replaceable
Inherits from: [`ConditionalTrait`](#conditionaltrait), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| Types |  | Set of String | Require | Replacement types this Replaceable actor accepts. |
| RequiresCondition |  | BooleanExpression | ConsumedConditionReference | Boolean expression defining the condition to enable this trait. |
### Replacement
Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ReplaceableTypes |  | Set of String | Require | Replacement type (matched against Types in Replaceable). |
### RequiresSpecificOwners
**Can be used to enforce specific owners (like 'Neutral' or 'Creeps') for this actor.**

Inherits from: [`TraitInfo`1`](#traitinfo`1), [`Trait`](#trait).

| Property | Default Value | Type | Attributes | Description |
| -------- | ------------- | ---- | ---------- | ----------- |
| ValidOwnerNames |  | Set of String | Require | Only allow players listed here as owners. |