| Header | JK2MV Version | Supported since |
| ------ | ------------- | --------------- |
| [Level 3](../blob/b50b231fd409fe2f9377f5a0fc4a9865611501fb/src/api/mvapi.h) | 1.4 | – |

# SysCalls
SysCalls available with this API-Level.

| Declaration                    | Number | ASM    | game                     | cgame                    | ui                      |
| ------------------------------ | ------:| ------:|:------------------------:|:------------------------:|:-----------------------:|
| [MVAPI_FS_FLOCK](#mvapi_fs_flock)                                   | 708    | -709   | :ballot_box_with_check:  | :ballot_box_with_check:  | :ballot_box_with_check: |
| [MVAPI_R_ADDREFENTITYTOSCENE2](#mvapi_r_addrefentitytoscene2)       | 706    | -707   |                          | :ballot_box_with_check:  | :ballot_box_with_check: |
| [MVAPI_SETVIRTUALSCREEN](#mvapi_setvirtualscreen)                   | 707    | -708   |                          | :ballot_box_with_check:  | :ballot_box_with_check: |

## MVAPI_R_ADDREFENTITYTOSCENE2
```C
void trap_R_AddRefEntityToScene2(const refEntity_t *re);
```

`shaderTime` field of `refEntity_t` will be read as int, rather than float. For refEntities that use this field (none in original basejk modules), use this syscall instead of original `trap_R_AddRefEntityToScene` to avoid bugs on high server time.

## MVAPI_SETVIRTUALSCREEN
```C
trap_MVAPI_SetVirtualScreen(float w, float h);
```
Set virtual screen size (default 640x480) used by following SysCalls: R_FONT_STRLENPIXELS, R_FONT_STRHEIGHTPIXELS, R_FONT_DRAWSTRING, R_DRAWSTRETCHPIC, R_ROTATEPIC, R_ROTATEPIC2. Changing virtual screen size won't affect other modules and it's a very cheap operation performance-wise. It can be used to handily correct aspect ratio of HUD/UI elements. Exemplary implementation of the former can be seen here: https://github.com/aufau/SaberMod/commits/widescreen