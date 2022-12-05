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
  
> Optional parameters:  
> camera.ytension.enable = bool  
> camera.boundleft = int  
> camera.boundright = int  
> camera.boundhigh = int  
> camera.boundlow = int  
> camera.verticalfollow = float  
> camera.floortension = int  
> camera.tensionhigh = int  
> camera.tensionlow = int  
> camera.tension = int  
> camera.startzoom = float  
> camera.zoomout = float  
> camera.zoomin = float  
> playerinfo.leftbound = float  
> playerinfo.rightbound = float  
> scaling.topscale = float (<mugen 1.0)  
> bound.screenleft = int  
> bound.screenright = int  
> stageinfo.zoffset = int  
> stageinfo.zoffsetlink = int  
> stageinfo.xscale = float  
> stageinfo.yscale = float  
> shadow.intensity = int  
> shadow.color = r (int), g (int), b (int) (<mugen 1.1)  
> shadow.yscale = float  
> shadow.fade.range = end (int), begin (int)  
> shadow.xshear = float  
> reflection.intensity = int  

## Changes to State Controllers
### AssertSpecial
**New flags:**
> **RoundFreeze**: While asserted, round related lifebar actions and internal timers are frozen (allows maintaining current roundstate).

### ChangeState/SelfState
Now, redirecting this SCTRL to an ID different from the owner will keep the execution of the current state code.

### Explod
**New parameters:**
> window = x1, y1, x2, y2 (float)  
> This parameter takes four numbers in the format of clsn which forms a rectangle  
> where pixels beyond the rectangle are not rendered.  

### HitDef
Redlife now accepts an additional second value, which assigns an ammout of guard red life to P2.

### New Zoom parameters
> CameraBound:

# Triggers

## 

# Stage Features

## New background parameters
### Roundpos
> Roundpos = round_flag (boolean)  
> Set to 1 to round the position of the background element to floor. Defaults to 0.  

This parameter can be used in an individual background element, or in BGDef itself to apply globally. In mugen versions prior to 1.0, it defaults to 1 (true).

# Misc Info

## New Command-line settings

> -windowed: Disables fullscreen

## CNS/ZSS Syntax Changes

### Constant parsing in Statedef
Constants can now be parsed in Statedef headers using `const()` trigger. This allows to easily change character state numbers to avoid conflicts between characters and gameplay systems.

### Map assignation
Map can get values via assignation. The syntax follows the rules of var assign, so, basically, it's used like this: `map(someMap) := 10`. This assignation can be used in all conditionals, as an individual call in ZSS, or inside mapSet/mapAdd SCTRLs in CNS.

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

## Assert flag redirection (AssertSpecial, AssertInput, PosFreeze, Screenbound, etc)
Assert flag SCTRLs can now be redirected to other players to apply its flags to them instead. This is due to changes in how characters are processed.