This will be a guide collecting page, each Guide will be split via headlines.
But since there is already most stuff covered by others on different platforms,
I will copy & paste (+adjustments), with the author's permission, content of certain guides to lessen the work on stuff which is already exists.
I also will give credits and link to the original source.

I could write it myself, but that would be dumb (except the author doesn't give me permission...).

So until I have found good guides, this will be a placeholder.


# Custom Items
> Basic Setup
## Headgears
  ### Costume Headgears
## Weapons
## Garments (Robes)
## Hat Effect
Note: I will use `c_hateffect` and `HAT_EF_c_hateffect` as example
> 1. Open `data/texture/effect` folder
> 2. Move your files in a seperate folder in there
> 3. Open `data/luafiles514/lua files/hateffectinfo/hateffectinfo.lub`
> 4. Go the last entry of the `HatEFID` table (Example: `HAT_EF_SERPENT_SHADOW = 180`)
> 5. Add a `,` after it and add in the same way your hateffect with an sequential ID (**=Don't skip ID's**)
> 6. Go to the last entry of `hatEffectTable`
> 7 . Use the following layout entry as base (remember to put an `,` after the last entry):  
        `[HatEFID.HAT_EF_c_hateffect] = {`  
        `resourceFileName = "c_hateffect\\c_hateffect.str",`  
        `hatEffectPos = -1,`  
        `hatEffectPosX = 0,`  
        `isRenderBeforeCharacter = false,`  
        `isIgnoreRiding = false,`  
        `isAdjustPositionWhenShrinkState = true,`  
        `isAdjustSizeWhenShrinkState = true`  
    `},`
#### Explanation:
resourceFileName: path to the data/texture/effect folder `(effect name/effect_name.str)`  
IsIgnoreRiding: true makes the hateffect not to adjust to your mount  
isRenderBeforeCharacter: true makes the effect appear over the character  
hatEffectPos: Y Position (up and down) of the hateffect  
hatEffectPosX: X Position (left and right) of the hattect  
isAdjustPositionWhenShrinkState: put always true  
isAdjustSizeWhenShrinkState: put always true  

***

[Original by khyle650](https://rathena.org/board/topic/132752-guide-add-new-hateffect-aura-style/#comment-412723)
# Custom NPC/Mob/Pet
> Basic Setup
## NPC
## Mob
## Pet