---
tags: [technique, blender, modeling, wings, workflow]
updated: 2026-12-18
source: Zonic's 45-minute screen recording of modeling a pair of wings in Blender 4.5.3 LTS and uploading them to Roblox Studio (recorded 2025-10-15, file "Adobe Express - 2025-10-15 15-47-42.mp4")
---
# How Zonic models wings

Zonic's own hand workflow for a pair of feather wings, from a pencil drawing to a textured Roblox accessory, in about 45 minutes. Every feather is a flat ribbon made from a curve, placed by hand over a reference drawing, layered back to front, then joined, UV'd onto one gradient, bent round the body and mirrored. The finished pair in the video is **3,012 triangles**.

**Builds on:** nothing. **Used by:** [[Feather card wings]] (the style, and the generator that copies it), [[Adaptable rigged feather wings]] (the rigged version of the same build).

## What you need
- A side-on drawing of one wing (Zonic used a pencil sketch of an open angel wing on a white background).
- A gradient picture for the colour, light at the top and darker at the bottom (Zonic used a white-to-grey one first, then a pink-to-purple one).
- The Roblox blocky mannequin as an OBJ or FBX, to fit the wings to the back.

## Step by step

### 1. Put the drawing behind the work
- Drag the drawing into the viewport as a reference image (it comes in as an **Empty** with the picture).
- Work in **Right Orthographic** view, with the wing lying flat on the view.

### 2. Make the first feather from a curve
- **Add > Curve > Path** (a NURBS path with 5 points).
- In the curve's **Geometry** panel set **Extrude** to about **0.15 m** and leave Bevel Depth at 0. The line becomes a flat ribbon: that ribbon is the feather.
- Keep **Radius** ticked under Curve Deform, so shrinking a point's radius (**Alt+S**) narrows the ribbon there.
- In Edit Mode move the points so the ribbon follows one feather in the drawing, and narrow the last point so it ends in a tip.
- Turn on the viewport **Outline** option (Viewport Shading menu) so each feather's edge reads clearly against the others.

### 3. Fan out the long flight feathers first (the back layer)
- **Copy/paste or Shift+D** the feather and **rotate it in view (R)** so the copies fan out from the arm, one per long feather in the drawing.
- Start at the body end and work toward the tip. Near the tip the feathers get longer, slimmer and more pointed, so edit each copy's points to match.
- Long feathers are bent gently along their length; each one is its own object (`NurbsPath.001`, `.002`...).

### 4. Lay the covert rows over them
- Add the next rows of shorter, broader feathers on top, each row closer to the viewer than the one under it (Zonic's rows sit about **0.1 m** in front of the flight feathers, the top row about 0.25 m).
- For the smaller feathers near the arm, copy a feather and **scale it down** (around 0.4-0.7) instead of drawing a new one.
- Rotate the copies so every row follows the curve of the arm, and let each feather overlap its neighbour like roof tiles.
- Orbit round often: from the front the wing looks flat, but from the side it curves in depth.

### 5. The top row: an Array along a curve
- Take one small feather and add an **Array** modifier (Fit Type **Fixed Count**, Count about **8**, Relative Offset set so the copies sit side by side).
- Add a **Curve** modifier after it, pointing at a curve drawn along the top edge of the wing (Deform Axis **X**). The row of copies now bends along the top edge.
- Apply both modifiers, then go into the curve's points and nudge single feathers (proportional editing on) so the row doesn't look stamped.
- Add a few loose single feathers standing up at the shoulder for the fluffy top.

### 6. Tidy every row
- Select several feathers at once and edit them together, with **Proportional Editing** (Smooth falloff) to move a group of points gently.
- Hide layers (eye icon) to reach the feathers underneath.
- Check the outline against the drawing from the front, then check the depth from the top and from the edge.

### 7. Turn it into one mesh
- Select the feathers and **Convert To > Mesh**. Join them into a few layer objects first (flight feathers, covert rows, top row), then join everything into **one object**.
- Turn on the **Face Orientation** overlay. Red faces point the wrong way: in Edit Mode select them (**Select Linked**) and use **Mesh > Normals > Flip** so the whole front of the wing shows blue.
- One covert layer also gets a **Mirror** modifier (X, Merge on at 0.001 m) that is applied before joining.
- **Set Origin > Origin to Geometry** on the finished wing.

### 8. UV onto one gradient
- Switch to the **UV Editing** tab and open the gradient picture in the image editor.
- **Long flight feathers:** unwrap so each one is a strip running from the top of the gradient (root) to the bottom (tip). All the strips are stacked on top of each other over nearly the whole picture, so every long feather fades from light at the root to dark at the tip.
- **Covert rows and top feathers:** select them in Right Orthographic view and **Project From View**, then scale and move that island into the **upper, lighter** part of the gradient. The top of the wing then stays light and the colour darkens down the wing.
- Material: one **Principled BSDF** with the gradient as an Image Texture in Base Color (Roughness 0.5, Metallic 0).
- To recolour, only the picture changes (Zonic swapped the white-to-grey gradient for a pink-to-purple one without touching the UVs).

### 9. Fit it to a Roblox body
- Import the blocky **mannequin** and place the wing at the upper back.
- Add a **Lattice** around the wing (a 5x5 grid), give the wing a **Lattice** modifier, and move the lattice points so the inner end curves in to the spine and the wing sweeps back round the body.
- Below the Lattice add **Mirror** on **X** (Merge on) to make the second wing. Edit with **Mirror Editing** on so both sides change together.
- Check from the front, back, top and side with the mannequin showing, then apply Lattice and Mirror and delete the lattice.
- The finished pair in the video: 3,444 vertices, 1,628 faces, **3,012 triangles** (under Roblox's 4,000 limit for accessories).

### 10. Into Roblox
- Save the .blend, then **File > Export > Wavefront (.obj)**.
- In Roblox Studio use **Import 3D** (Studio Default preset) to bring in the OBJ as a MeshPart.
- Set the MeshPart's **TextureID** to the gradient picture. Because every version shares the same UVs, a new colour is just another gradient upload: Zonic's place has *blue wings*, *red wings* and *black half wings* textures on the same mesh.
- Fit it on the Rig and turn it into an accessory.

## Rules worth keeping
- **Back to front:** long flight feathers first, then each covert row on top, then the top row. Every layer sits a step closer to the viewer, so feathers lie over each other without cutting through.
- **One curve = one feather.** Extrude, not bevel, so each feather is a single flat ribbon.
- **Reuse, don't redraw:** copy, rotate and scale one feather; use Array + Curve for long even rows.
- **One gradient, stacked UVs:** root light, tip dark; colour changes are just a new picture.
- **Build one wing, fit it with a lattice, mirror it last.**

## Pictures from the video
![[Wing video 01 path curve settings.jpg]]
![[Wing video 02 ribbon on the reference.jpg]]
![[Wing video 03 flight feathers fanned.jpg]]
![[Wing video 04 long feathers to the tip.jpg]]
![[Wing video 05 small coverts at the top.jpg]]
![[Wing video 06 covert rows done.jpg]]
![[Wing video 07 array along a curve for the top row.jpg]]
![[Wing video 08 top feathers.jpg]]
![[Wing video 09 tidying the rows.jpg]]
![[Wing video 10 flip red faces.jpg]]
![[Wing video 11 wing thickness from the top.jpg]]
![[Wing video 12 one mesh.jpg]]
![[Wing video 13 flight feathers on the gradient.jpg]]
![[Wing video 14 coverts projected on the gradient.jpg]]
![[Wing video 15 lattice round the back.jpg]]
![[Wing video 16 lattice then mirror.jpg]]
![[Wing video 17 finished pair.jpg]]
![[Wing video 18 in Roblox with colour swaps.jpg]]
