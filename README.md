Juumpei Drawing Pad 
— CollabA single-file, browser-based raster drawing and comic-inking application with real-time WebRTC (PeerJS) collaboration, layered PSD import/export, pressure-sensitive brushes, 
Smart Shape snapping, speed lines, lettering guides, and retro tool presets.
Key Features - No Installation Required: Runs entirely in the browser as a single HTML file (jdrawingpad.html).

Real-Time Collaboration (PeerJS / WebRTC): Host or join a drawing session with a room code (JMP-XXXX-XXXX) or shareable #room= invite link—no server setup or IP address needed.

Built-in Session Chat: Dockable chat panel with a live user list and HOST badge.

PSD Support: Import 8-bit RGB PSD v1 files (up to 5 layers decoded, PackBits or uncompressed) and export multi-layer PSDs with layer names, visibility, opacity, and blend modes (Normal / Multiply) preserved.

Stylus, Velocity & Fixed Pressure: Supports Windows Ink/stylus pressure, speed-based velocity pressure, or fixed width.

Smart Shape Snapping: Hold your stylus/mouse still at the end of a Brush, Pencil, or Outline stroke to automatically snap into lines, arcs, polylines, ellipses/circles, rectangles, triangles, quadrilaterals, or polygons—then drag to scale and rotate before releasing.
Comic & Illustration Tools: Procedural halftone screen-tone patterns, focal & curved speed lines, lettering guide stamps, smudge with optional color drop, and an outline brush with transparent or white cores.

5 Retro Tool Preset Tabs per Tool: Independently store and cycle through 5 presets for each drawing tool, with JSON save/load support.Built-in Focus Timer: Clickable 15:00 / 30:00 / 60:00 countdown timer with Start/Pause and Stop controls in the top toolbar.

Tools & Behaviors
Drawing & Inking 

Tools Tool Hotkey Behavior Brush 'B' Smooth pressure-sensitive brush with adjustable Hardness, Min/Max Size, Opacity, Smooth, Pressure curve, Angle, Roundness, and Spacing. Press 'B' again to toggle Eraser. 
Supports Smart Shape.
Pencil 'P' Textured graphite-style brush pattern. Press 'P' again to toggle Pencil Eraser. Supports Smart Shape.

Line / Line Erase I Click and drag to draw a straight line. Press 'I' again to switch to Line Erase (dashed red preview, erases along the line).
Eraser 'E' Erases on the active layer using the current brush tip settings. Press 'E' again to return to your previous tool.
Smudge 'R' Blends pixels along your stroke using Strength, tip shape, and optional Sample All layers. Hold 'Alt' while smudging to gently drop the active color.
Outline Brush 'O' Draws a filled stroke bordered by an outline of configurable Weight. Enable Transparent to punch out the inner core instead of filling it with white. Supports Smart Shape and live collab sync.
Speed Lines 'K' Focal mode: Click to generate radial comic speed lines around the point. Curved mode: Click (1) focal point, (2) curve start, (3) curve end; drag the red control dot to bend the arc; press Enter or double-click to render. Controlled by Freq and Gap.
Lettering Guide 'G' Live ghost preview of horizontal parallel guide lines. Click to stamp onto the active layer. Controlled by Lines, Length, and Weight.Selection, 

Transform & Utility Tools Tool Hotkey Behavior Rect Marquee U Click and drag to create a rectangular selection mask.
Lasso Cycle L Cycles through 4 modes in order: Lasso Select (freehand) → Geo Select (polygon) → Lasso Fill (freehand fill) → Geo Fill (polygon fill). 
For Geo modes, press Enter or double-click to close/commit.
Selection Modifiers Shift / Alt When a selection already exists: hold Shift to Add, Alt to Subtract, or Shift + Alt to Intersect.Transform 'Shift + T' Transforms the active selection contents: drag corners to scale, edges to distort, red dot to rotate, inside to move. 
Press Enter to apply or Esc to cancel.
Move 'M' Drags the entire active layer, or only the selected pixels + mask if a selection is active. 
Eyedropper 'Shift (hold)' Samples the composited canvas color under the cursor (also available via the toolbar Dropper button).
Zoom 'Z' / 'Ctrl ±' Press 'Z' to toggle Zoom In / Zoom Out tool (click or scroll wheel over the canvas to step through 25%–400%).
Flip Canvas 'F' Horizontally mirrors the viewport without altering layer data (drawing coordinates automatically account for the flip).

Halftone Mode 'H' Cycles global halftone dot screen density: OFF → 5% → 10% → 25% → 50% → 75%. Applies to Brush, Pencil, Line, Lasso Fill, Fill Layer, and Speed Lines. 

Smart Shape Detection [juumpei_drawing_pad_collab_readme.md](https://github.com/user-attachments/files/36996167/juumpei_drawing_pad_collab_readme.md)
Enable the Smart Shape checkbox in the toolbar. While drawing with Brush, Pencil, or Outline:Draw a rough shape in one continuous stroke. Hold still for ~350ms at the end of the stroke. 
The stroke automatically snaps to the best-matching shape:Open strokes: Straight Line, smooth Arc (Kåsa circle fit), or multi-segment Polyline. 
Closed strokes: Triangle, Rectangle, Quadrilateral, Circle, Ellipse (PCA-oriented), Pentagon, Hexagon, Heptagon, or Octagon. 
Drag while holding down to scale and rotate around the shape's center; release to commit.

Layers & Canvas ManagementNew Canvas Presets: Custom, Screen Size, Square (2048×2048), A4 Paper (2480×3508 @ 300 DPI), 4K UHD (3840×2160), and Photo/Postcard (1200×1800).Canvas Dimensions: Supports 100 to 6000 px wide/high and 72 to 1200 DPI.
Layer Controls: Click ON/OFF to toggle visibility, double-click/edit the text field to rename, or switch blend mode between Normal and Multiply.
Layer Context Menu (Right-Click):Move Layer Up / DownMerge with BelowDelete Layer (with confirmation modal)

Undo / Redo: Up to 20 layer-state snapshots (Ctrl + Z / Ctrl + R).

Clipboard: Copy (Ctrl + C) copies the active layer or masked selection to both the system clipboard (as PNG) and an internal clipboard; Paste (Ctrl + V) pastes images into the active layer/selection.
Delete Key: Clears pixels inside the active selection, or prompts to clear the entire active layer if nothing is selected.

Collaborative Sessions (WebRTC)Hosting: Click Host to generate a unique room code (JMP-XXXX-XXXX) and open a PeerJS session. 
Your URL hash updates to #room=CODE so you can also share via Copy Link. 
   
    Joining: Click Join, enter the code and a username, or open a shared #room= invite link directly.
    Shared Layer Sync: All connected participants draw on the synchronized Shared Layer with live stroke previews (~80ms throttling).
    Session Locks: While in a session, adding/deleting/moving/merging layers is locked to keep everyone's layer stack aligned. 
    Hosts also have Resize, Close, and Load PSD locked during the session.
    
    Leaving: Click Leave to disconnect (with an option to Save PSD & Leave). 
    If the Host leaves, the session ends cleanly for all connected peers.
    
Tool PresetsEach of the 6 primary tools (Brush, Pencil, Line, Eraser, Smudge, Outline) has 5 independent preset tabs above the Brush Preview panel.Changes to color, size, min size, opacity, hardness, smoothing, pressure, pressure mode, angle, roundness, spacing, and smudge strength auto-save to the active preset tab.
Cycle tabs with Q (next) and W (previous). Use the Floppy Disk icon to export all 30 presets to juumpei-tool-presets.json, and the Folder icon to load them back.

Complete Hotkey Reference Key Action: 

B Brush / Eraser toggle 
P Pencil / Pencil Eraser toggle 
E Eraser toggle (returns to previous tool)
I Line / Line Erase toggle 
R Smudge (hold Alt to drop color)
O Outline Brush
K Speed LinesGLettering Guide stamp
U Rectangular Marquee Selection
L Cycle Lasso: Select → Geo Select → Fill → Geo Fill
M Move layer or selection
Shift (hold)Temporary Eyedropper
Shift + T Transform active selection 
Q / W Next / Previous preset tab
H Cycle Halftone level (OFF → 75%) 
F Flip canvas horizontally 
Z Toggle Zoom In / Zoom Out tool Ctrl + / Ctrl - Zoom In / Zoom Out 
Space + DragPan canvas
Ctrl + Z / Ctrl + R Undo / Redo
Ctrl + C / Ctrl + V Copy / Paste 
Ctrl + A / Ctrl + D Select All / Deselect 
Enter Commit Transform, Curved Speed Lines, or Geo Lasso/Select 
Esc Cancel modal, Transform, Geo path, or clear selectionDeleteClear selection (or prompt to clear active layer)
