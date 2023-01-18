This is temporary space to document new features added for 0.99 (or undocumented ones). The idea is to improve what's written here until it can be moved to the main wiki.

# Character Features

## Character Definition

Now, all parameters from [Files] section in character .def file are optional. This is ideal for AttachedChars that don't want to make use of sprites, sounds or commands, just character state code. They can simply declare st files, and that's it.

## Constants

### [Size]
* z.enable
* z.width
* attack.z.width

# State Controllers

## New State Controllers
### ModifyStageVar
This SCTRL lets a character modify basic stage parameters or "stage vars", as declared in the stage .def file. Not all parameters are modifable for now, but the SCTRL could be expanded in the future to allow it.
> Required parameters:  
> none  
>  
> Optional parameters:  
> camera.ytension.enable = _enable_flag_ (bool)  
> camera.boundleft = _bound_left_ (int)  
> camera.boundright = _bound_right_ (int)  
> camera.boundhigh = _bound_high_ (int)  
> camera.boundlow = _bound_low_ (int)  
> camera.verticalfollow = _vertical_follow_ (float)  
> camera.floortension = _floor_tension_ (int)  
> camera.tensionhigh = _tension_high_ (int)  
> camera.tensionlow = _tension_low_ (int)  
> camera.tension = _tension_ (int)  
> camera.startzoom = _start_zoom_ (float)  
> camera.zoomout = _zoom_in_ (float)  
> camera.zoomin = _zoom_out_ (float)  
> playerinfo.leftbound = _left_bound_ (float)  
> playerinfo.rightbound = _right_bound_ (float)  
> scaling.topscale = _top_scale_ (float) _(<mugen 1.0)_  
> bound.screenleft = _screen_left_ (int)  
> bound.screenright = _screen_right_ (int)  
> stageinfo.zoffset = _zoffset_ (int)  
> stageinfo.zoffsetlink = _zoffset_link_ (int)  
> stageinfo.xscale = _xscale_ (float)  
> stageinfo.yscale = _yscale_ (float)  
> shadow.intensity = _intensity_ (int)  
> shadow.color = _r_ (int), _g_ (int), _b_ (int) _(<mugen 1.1)_  
> shadow.yscale = _yscale_ (float)  
> shadow.fade.range = _end_ (int), _begin_ (int)  
> shadow.xshear = _xshear_ (float)  
> reflection.intensity = _intensity_ (int)  

## Changes to State Controllers
### AssertSpecial
**New flags:**
> **RoundFreeze**: While asserted, round related lifebar actions and internal timers are frozen (allows maintaining current roundstate).

### ChangeAnim
New parameter: ReadPlayerID. This parameter lets a character get into the animation (including sprites) from another character.

### ChangeState/SelfState
Now, redirecting this SCTRL to an ID different from the owner will keep the execution of the current state code.

### Explod
**New parameters:**
> window = x1, y1, x2, y2 (float)  
> This parameter takes four numbers in the format of clsn which forms a rectangle  
> where pixels beyond the rectangle are not rendered.  

### HitDef
Redlife now accepts an additional second value, which assigns an ammout of guard red life to P2.

### ModifyBGCtrl
This SCTRL now accepts all parameters from new BGCtrls (RemapPal, PalFX).

### PlayBgm
New parameter: StartPosition. This parameter lets you choose the sample point where the music should start playing.

### PlaySnd
**New parameters:**
> priority = pri (integer)
> Sets the priority of the sound. Does nothing when channel is not specified
> A sound with higher priority will not be interrupted by sounds with lower priority
> Defaults to 0.

### ScreenBound
New parameter: stagebound. Lets a character bypass leftbound and rightbound from stage.

### Zoom
> CameraBound:

# Triggers

## New Triggers
### BgmLength

### BgmPosition

### PrevAnim

### ReversalDefAttr

### SelfCommand

## Changes to triggers
### Command
When redirecting command to another player, it will now check if that player used his own command, following MUGEN behavior.
### GetHitVar
New parameters: ground.animtype, air.animtype, fall.animtype. They return the literal value specified in the HitDef.

### StageVar
StageVar now accepts all stage parameters that ModifyStageVar can change.

# Stage Features

## New background parameters
### Roundpos
> Roundpos = round_flag (boolean)  
> Set to 1 to round the position of the background element to floor. Defaults to 0.  

This parameter can be used in an individual background element, or in BGDef itself to apply globally. In mugen versions prior to 1.0, it defaults to 1 (true).

## BGCtrls
### RemapPal
Remaps a palette from stage sff file to another palette from the same file.

> Required parameters:  
> none
>  
> Optional parameters:  
> Source = src_pal_grp (int), src_pal_item (int)  
> See below  
> Dest = dst_pal_grp (int), dst_pal_item (int)
> All of the player sprites that use the source palette will be drawn using the dest palette instead. The source and dest palettes must exist within the player's sprites, and both must be of the same color depth.  
>   
> If dst_pal_grp is -1, the mapping for the source is removed. Setting the dest pair to the same values as the source > pair has the same effect.  
>   
> The default value for source is -1,0. The default value for dest is -1,0.  

(We still have to add Source -1 effect)

### PalFX
Works like char PalFX, but for background elements instead. The effect gets applied permanently, due to how BGCtrls work, so, to reset it, you just simply have to declare it with empty parameters, as all of them are optional. Using BGPalFX in a char will temporarily override all PalFX BGCtrls.

# Misc Info

## AttachedChar
Now, AttachedChars start in standby mode (meaning, they're "Tagged Out"). They must be tagged in before being able to mess with characters via RedirectID.
AttachedChars now can also read their own fonts.

## Match BGM
BGM will now pause when the game is paused.

## Processing Priority
Characters are now processed following the next priority rule based on movetype: A > I > H.

## New Command-line settings

> -windowed: Disables fullscreen

## CNS/ZSS Syntax Changes

### Constant parsing in Statedef
Constants can now be parsed in Statedef headers using `const()` trigger. This allows to easily change character state numbers to avoid conflicts between characters and gameplay systems.

### Hitdefattr and '!=' Operator
This trigger can now be compared with an != operator in all mugenversions.

### Map assignation
Map can get values via assignation. The syntax follows the rules of var assign, so, basically, it's used like this: `map(someMap) := 10`. This assignation can be used in all conditionals, as an individual call in ZSS, or inside mapSet/mapAdd SCTRLs in CNS.

### Switch

### For loop

### While loop

### Break, Continue

### IgnoreHitPause affecting nested blocks in ZSS
IgnoreHitPause now also affects its nested blocks (like if or persistent ones), to avoid having to use it again and again to also affect subsequent ones. For example:
```coffeescript
ignorehitpause if time > 0 {
    if life < (lifemax / 2) {
        text{text: "Hurry up, your life is low!"}
    }
}
```
In this case, ignorehitpause will also get applied to the text SCTRL, when in 0.98.2, this will not happen.

### Assert flag redirection (AssertSpecial, AssertInput, PosFreeze, Screenbound, etc)
Assert flag SCTRLs can now be redirected to other players to apply its flags to them instead. This is due to changes in how characters are processed.

### New trigger redirector: Player()
This trigger redirector redirects a trigger to a player with specified PlayerNo.

### CommonFx