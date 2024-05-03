Many objects in The Sims use flipped sprites for 2 rotations. All 4 rotations can easily be added to an object by modifying the draw groups. Lets add these to the table from the [[Starter Tutorial]].

TS1 Renderer does not have any way to edit the draw groups of an object, but you can easily do this by editing the XML file in a good text editor.

The draw groups in our object use flipped sprites from both tiles, we need to modify these to use all four rotations from each tile. As draw groups always have 12 entries in the same order, and our object only uses one item per entry, the easiest thing to do is simply replace them with this premade draw group list. You need to change the spriteid to reference the correct sprite. In this case the left side draw group uses 100, and the right side draw group uses 101. You don't need to worry about any of the other values.

Once the draw groups are correct, we can now render our object in Blender with all 4 rotations enabled.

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