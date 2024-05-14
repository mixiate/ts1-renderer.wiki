Many objects in The Sims use flipped sprites for 2 rotations. All 4 rotations can be added to the draw groups of an object by pressing the Add Rotations button in the add-on. It will attempt to convert all draw groups to ones that use all 4 rotations of a sprite. In some cases where the draw groups are too complicated, it will not be able to convert it, and a message will be outputted with the draw group id and name.

If you need to manually edit the draw groups of an object, you can do so by editing the xml file. Draw groups and sprites have a consistent order so if you want to add all 4 rotations manually you can copy from this example draw group with a single item per list.

```
      <drawgroupitemlist dirflags="1" zoom="1">
        <drawgroupitem spriteid="xxx" spritenum="8" pixelx="0" pixely="0" xoffset="0" yoffset="0" zoffset="0" flags="0"/>
      </drawgroupitemlist>
      <drawgroupitemlist dirflags="4" zoom="1">
        <drawgroupitem spriteid="xxx" spritenum="9" pixelx="0" pixely="0" xoffset="0" yoffset="0" zoffset="0" flags="0"/>
      </drawgroupitemlist>
      <drawgroupitemlist dirflags="16" zoom="1">
        <drawgroupitem spriteid="xxx" spritenum="10" pixelx="0" pixely="0" xoffset="0" yoffset="0" zoffset="0" flags="0"/>
      </drawgroupitemlist>
      <drawgroupitemlist dirflags="64" zoom="1">
        <drawgroupitem spriteid="xxx" spritenum="11" pixelx="0" pixely="0" xoffset="0" yoffset="0" zoffset="0" flags="0"/>
      </drawgroupitemlist>
      <drawgroupitemlist dirflags="1" zoom="2">
        <drawgroupitem spriteid="xxx" spritenum="4" pixelx="0" pixely="0" xoffset="0" yoffset="0" zoffset="0" flags="0"/>
      </drawgroupitemlist>
      <drawgroupitemlist dirflags="4" zoom="2">
        <drawgroupitem spriteid="xxx" spritenum="5" pixelx="0" pixely="0" xoffset="0" yoffset="0" zoffset="0" flags="0"/>
      </drawgroupitemlist>
      <drawgroupitemlist dirflags="16" zoom="2">
        <drawgroupitem spriteid="xxx" spritenum="6" pixelx="0" pixely="0" xoffset="0" yoffset="0" zoffset="0" flags="0"/>
      </drawgroupitemlist>
      <drawgroupitemlist dirflags="64" zoom="2">
        <drawgroupitem spriteid="xxx" spritenum="7" pixelx="0" pixely="0" xoffset="0" yoffset="0" zoffset="0" flags="0"/>
      </drawgroupitemlist>
      <drawgroupitemlist dirflags="1" zoom="3">
        <drawgroupitem spriteid="xxx" spritenum="0" pixelx="0" pixely="0" xoffset="0" yoffset="0" zoffset="0" flags="0"/>
      </drawgroupitemlist>
      <drawgroupitemlist dirflags="4" zoom="3">
        <drawgroupitem spriteid="xxx" spritenum="1" pixelx="0" pixely="0" xoffset="0" yoffset="0" zoffset="0" flags="0"/>
      </drawgroupitemlist>
      <drawgroupitemlist dirflags="16" zoom="3">
        <drawgroupitem spriteid="xxx" spritenum="2" pixelx="0" pixely="0" xoffset="0" yoffset="0" zoffset="0" flags="0"/>
      </drawgroupitemlist>
      <drawgroupitemlist dirflags="64" zoom="3">
        <drawgroupitem spriteid="xxx" spritenum="3" pixelx="0" pixely="0" xoffset="0" yoffset="0" zoffset="0" flags="0"/>
      </drawgroupitemlist>
```