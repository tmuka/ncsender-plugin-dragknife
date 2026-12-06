# Changelog

## Unreleased

- **ncsender-unit-input 0.1.9:** the -/+ buttons are named after their field for screen readers ("Increase Blade offset (mm)"), a touch that turns into a scroll no longer steps, and a press that changes nothing doesn't save.

## 0.1.10: Two balanced columns, steppers and toggles

- **Landscape fits the window again:** the settings flow into two balanced columns of cards beside the preview (also on a tall 1080 px wide screen), so nothing scrolls at 1920 x 1080.
- **-/+ buttons on the number fields** for a touch screen (ncsender-unit-input 0.1.6), also on angles, percentages and counts.
- **Toggles instead of checkboxes** for the on/off settings (Lead into sharp corners, Remove spindle starts, Turn the blade in place, Line up the blade, Also cut tile 0).

## 0.1.9: New icon

- New icon: a blade holder swiveling over its tip.

## 0.1.8: Lead-ins off by default

- **Lead into sharp corners is off by default:** every sharp corner swivels in place. Lead-ins leave short slits past the corners, which surprise people cutting vinyl or paper, most of all on busy programs. Turn it on (Job page, Corners) for thick material where a swivel can't turn the blade. Saved settings keep their choice.

## 0.1.7: Ask as a drag knife program loads

- **Asks to convert a drag knife program as it loads:** one whose tool is a Drag Knife in the Tool Library, or that QuickCut made for a drag knife. **When a drag knife program loads** (Job page) chooses Ask to convert it, Convert it, or Do nothing. The question is ncSender's own prompt, like its other confirmations (a plugin dialog on ncSender versions without it).
  - Only programs up to 4 KB convert as they load. ncSender limits what a plugin may do there, and going over would stop jobs until the program loaded again. A bigger one loads as it is, with a notice to use **Process for drag knife**.
  - A conversion with warnings (tight arcs, shapes auto can't sort out) or with nothing to convert says so in a notice.
  - While the question is open, ncSender waits for the answer.
- The check for shapes that cross themselves is much quicker on shapes with many points.

## 0.1.6: Review fixes and a higher lift

- From an independent review of 0.1.4 and 0.1.5:
  - **Pass ramps only where a closed shape starts a new lap.** 0.1.5 ramped every straight-down move in a cut. An open path's next pass was then left shallow at its start, and a tab's end ramped back down over 12 mm, making the tab about twice as long. Those plunge again, as the program wrote them.
  - On a small shape, each pass's ramp fits within one lap (at most 80 % of it), and so does the first ramp. Before, a ramp longer than a lap ran into the next pass and left a short straight step down.
  - Leaving out the program's touch-down kept only the touch-down: anything between it and the cut (M8, a comment, a dwell, a pause) was dropped too.
  - A tiny corner arc where a closed shape starts or ends (QuickCut starts polygons on one) is a sharp corner too, so that corner gets its lead-in or lift like the rest.
  - With **Ramp in over** at 0, a corner where a new pass starts lifted like the others only in name: it swivelled at full depth.
  - Saved **Lift height** values that were only ever the default (0.1.4 and earlier with lifting off: 50 %; 0.1.5: 25 %) move to the new 75 %.
  - The depth line under **Z0 is** turned yellow with no reason when the cut went deeper than **Material thickness**; it now says so.
- **Lift height** defaults to 75 % (the blade rises three quarters of the way to the top, so it swivels at a quarter of the depth); 0.1.5's 25 % left it swivelling three quarters deep. Its tip says how it counts.

## 0.1.5: Thick material and multi-pass cuts

- **Lifted swivels by depth, on by default.** *Lift at sharp corners* has a **Lift** choice: **When deeper than** (the default) lifts the swivel only at corners cut deeper than **Deeper than** (1 mm), so thin vinyl keeps plain swivels and thick material doesn't tear at the corners; **Always**; **Off**. The defaults are now **Lift above** 30° and **Lift height** 25 %. Settings with a **Lift above** angle typed before keep lifting at every depth (**Always**).
- **QuickCut's corners are corners again.** QuickCut rounds each corner with an arc of half its bit diameter (0.015 mm for a 0.03 mm drag knife "bit"). Drag Knife took that as a smooth curve, so **Lead into sharp corners** and **Lift at sharp corners** never applied to QuickCut shapes and every corner swivelled at full depth, tearing thick material. Arcs that small between two lines now count as the sharp corner they stand for.
- **Passes ramp in.** A program that goes deeper in passes, straight down between them (QuickCut's drag-knife entry), now ramps down to each new pass over **Ramp in over** while moving on, like the first pass, instead of stopping for a slow plunge. Before, the knife also bounced there: down at full feed, back up, then down again slowly.
- **Before a cut, nothing touches down early.** A program that comes down to Z0 at the start (QuickCut does) has that touch-down left out: Drag Knife comes down itself, where the cut really starts (after the line-up, or where the blade turns in place). Where the material sits above Z0, that touch-down already cut, before the blade was lined up.
- Moves Drag Knife adds before a cut (to and from the line-up, lifting off) travel as high as the program's own travels, not **Hop height**, and the blade comes down quickly only to **Hop height**, then at the plunge feed. A spring-loaded holder zeroed pressed down, or material above Z0, still touched at 1 mm up and cut a loop above the star's top point. **Hop height**'s tip says it must clear the material (3 mm leaves room for material that isn't flat).

## 0.1.4: Your knives, Z0 and a new layout

- **One scrollbar:** on smaller screens (laptops at 1366×768 or 1280×720) the dialog scrolls as one page; cards grow to their content instead of scrolling inside. The preview card is exactly the visible height between the dialog's header and footer (a smaller close-up and legend on short windows), stays in view while the settings scroll past, and the footer with **Process** stays at the bottom. README: new screenshots of both pages.
- **Two pages of cards**, like QuickCut's: **Job** (Knife, The material, Corners, Safety) for each time, and **Knife setup** (Blade, Into and out of each cut, Lead-ins, Lift at sharp corners, Offset test) for once per knife. A loaded offset test opens Knife setup; a short-length warning shows on Job too.
- **Z0 is** (under *The material*): Auto (from the program's note, else its heights), the top of the material, the bed (with **Material thickness**), or Other (the old **Material top Z**, kept for settings that set it). A line under it shows the **depth of cut** from the loaded program, and how far above the bed, with warnings when nothing cuts below the top or a cut goes into the bed. A program with Z0 on the bed and no thickness is refused with a message instead of processed wrongly.
- **Line up the blade before the first cut** (on): the program's first cut, its blade direction unknown, used to leave a start mark up to an offset long, inside the part or outside depending on where the last job left the blade (a star: up to 5.9 mm inside). Now the blade first drags a short shallow line in clear waste beside the start; on that star the worst start mark is 0.4 mm, at the very top of the ramp.
- Shapes that start with the knife touching the top (QuickCut comes down to Z0 first) now lift by **Hop height** before moving over, so **Turn the blade in place before each cut** works on them too (it didn't on QuickCut programs).
- **Your knives:** **Save as a knife…** under **Blade** keeps a knife's **Blade offset** and how it moves under a name, to pick from the **Blade** menu (for more than one knife, or after the offset test); **Delete this knife** removes one. Picking a tile in the offset test suggests saving it.

## 0.1.3: Offset test and turning in place

- **Turn in place before each cut:** the blade keeps pointing the way it last cut; before the next cut, and where it comes down for a lead-in, the tip lands on the start, turns there at a shallow depth (*Turn at*, 25 % of the depth), then ramps in already lined up. No more scratch off the line at each start (up to the offset before). The program's first cut still only ramps in.
- **Lift-out follows the shape** over ground already cut, instead of running straight on (a long lift-out ran off the shape past the corner).
- **A warning** when the ramp (under 1 offset) or lead-in (under 2 offsets) is too short for the blade offset, with a button to set 2 and 3 offsets (picking Custom and typing a large offset kept the vinyl blade's 2 mm and 1.5 mm).
- Offset test: **Which tile cut best?** shows tile 0 (uncorrected, greyed out) when the test had it, so the tiles count the same as on the cut.
- README and Help: simulator pictures of turning in place (off and on) and of a whole offset test (the sharp tile moves with the real offset), drawn by `.scripts/diagrams.cjs` and the dialog.
- Offset test: every corner swivels (no lead-ins), where a wrong offset shows plainly, and each tile gets a ramp of 2 offsets and a lift-out of at most 1, whatever yours are; it needs far less scrap.
- **Offset test**: loads a row of test tiles in scrap, each processed with a different blade offset around yours and numbered by ticks; pick the one that cut best to set your blade offset, then **Narrow it down** for a finer row. Help shows what too small, right and too big look like.
- Help, README and the Offset test card: a first guess for large blades. Turn the blade by hand with its tip on paper; the circle it draws is twice the offset.
- Preview: an instant replay in the close-up. After a corner (a swivel or a lead-in) the close-up replays it in smooth slow motion, centred on it, for one whole pass, then again while the knife runs straight, and goes back to live where the cut bends or ends; click the close-up to skip.

## 0.1.2: Clearer preview

- Preview: the holder cylinder is see-through, so the cut lines behind it show.
- Preview: the close-up from above is sized from the blade offset (5 offsets across), so it's magnified more: 30 mm across for a 6 mm offset, was up to 84 mm.

## 0.1.1: Preview follows the knife

- Preview: zoomed in, the view follows the knife, gliding to keep the blade tip in view (it waits a moment after you zoom or pan).
- Preview: lead-in slits are strong amber and slits into a part red, so they stand out from the cut; they were too pale to see.
- The plugin's description in ncSender's plugin list now matches the registry's.

## 0.1.0: First release

- First version: a **Process for drag knife** button that rewrites the loaded program (blade offset, corner swivels,
  ramp-in, closed-shape overlap and lift-out, optional lifted swivels for thick material; arcs kept as arcs; mm and inch).
- Lead-in corners (optional): at turns sharper than a set angle, hop up, come down behind the corner on the next
  line extended and cut into the corner along it, so the blade is lined up before the cut; a *Keep lead-ins off* choice
  (inside of shapes, outside, nothing) makes corners whose lead-in would cut the part swivel instead.
- *Keep lead-ins off* defaults to **Auto**: a shape inside another is a hole (lead-ins stay inside it), a shape inside a
  hole is a part again. The dialog checks the loaded program and says when auto can't decide (open paths with sharp
  corners, overlapping shapes, a shape that crosses itself), with a button for the manual choice.
- An animation in the dialog: the knife cutting a sample part with a notch and a hole under the current corner settings,
  slits in the waste and slits into the part coloured.
- Spindle starts (M3/M4) and S speeds are removed by default; each line is left commented out and marked
  "removed by Drag Knife"; M5 stays.
- Lead-ins have an on/off switch and are **on** by default (above 60°). Settings saved while they were off by a 0
  angle get the new default.
- The animation uses the loaded program and every current setting, to scale, with a close-up that follows the knife; a sample
  part when nothing is loaded.
- A back-and-forth ramp-in at the start of a cut (QuickCut's) is dropped, so its reversals no longer become lead-ins.
- The animation is time-based (same speed on any display) with Slow / Normal / Fast (10, 30, 60 s a run; Normal by
  default, remembered in the browser).
- Turning off *Remove spindle starts* (on by default) shows a red warning.
- Full-window dialog like QuickCut's, with ncSender's own title bar hidden: settings on the left, the top and side
  views on the right filling the height (views on top on a portrait screen); *Process* at the bottom right.
- A side view: one lead-in corner in 3D, exaggerated, with the holder, the trailing blade, the hop and the slit, and
  what each step is for.
- Length fields take any unit through the ncsender-unit-input library (`1/4"`, `6mm`, `2mm+1/16"`) and show the
  operator's units.
- A *Blade* picker: 30° or 45° (0.25 mm offset, the default) or 60° (0.5 mm), setting the lead-in and ramp to suit.
- Processing again: the processed program is loaded with its original's File Manager path as the source, so opening
  Drag Knife on it offers *Process again from the original* with the current settings (the preview shows the
  original). Processing never changes the original file; a temporary original (not in File Manager) is gone once
  processed unless saved.
- *Save to File Manager* (top right, off by default, like QuickCut's): saves each result to File Manager › Drag Knife,
  and a temporary original beside it (never over a different file of the same name), so it can be processed again.
- The dialog closes after processing (warnings show beforehand: the Auto box, and tight arcs beside the preview).
- The close-up follows the knife.
- The side view shows your program in 3D with your settings (X/Y to scale, Z stretched, parts shaded, slits coloured),
  with captions from your numbers (cut 2 of 3, ramp, depth, lead-in length, hop height); the sample part when nothing
  is loaded.
- A *Help* page (button at the bottom left): the corner without the plugin, with a swivel and with a lead-in; parts and holes under
  *Keep lead-ins off*; the depth along a closed cut; the settings and tips. Its pictures are drawn by the processor.
- Defaults for a large-format CNC drag knife: 6 mm blade offset (*Blade: Custom*), lead-in 18 mm, ramp 12 mm.
- Lead-ins switched on always happen: a 0 *Lead in above* (from before the switch, or a cleared field) means 60°.
- Closed shapes entered by a ramp along their own path (as in programs made with ncCAM from an SVG) are recognised as closed: the
  ramp is replaced by Drag Knife's own, and they get the overcut, lift-out and Auto's lead-ins.
- The preview is paced by distance: the knife covers about a sixth of the program's size a second on *Normal* (a twelfth
  on *Slow*, half on *Fast*), so big programs no longer rush by; changing speed keeps its place.
- The preview zooms like ncCAM's: the wheel toward the cursor, a pinch toward the fingers; drag to move when zoomed,
  double-click or *Fit* for everything.
- One preview: the 3D view of your program with a close-up from above that follows the knife, the legend, counts and
  captions beside it (the separate top view is gone).
- Fixes from an independent review:
  - spindle starts written `M3.0` / `M03.00` are removed too, and spindle starts are removed even when no cut is
    rewritten (offset 0, nothing below *Material top Z*); the dialog says so and stays open;
  - words a cutting move would lose (`G55`, `G93`, `G90.1`, `M8`, ...) are refused with a clear message instead of
    being dropped;
  - a closed shape's overcut is at its full depth even when the program ramps out on its last edge;
  - small closed shapes and short open cuts reach full depth (the ramp fits the path);
  - every line written stays within 79 characters; comments copied from the program are made plain;
  - Auto's part/hole check stays quick with hundreds of shapes, and the dialog redraws once changes stop;
  - *Save to File Manager* never overwrites a different file: a result replaces only an earlier result from the same
    original; results name their source with its folder;
  - an emptied angle or percentage field is refused instead of saved as 0.
- Every line it writes works on Grbl, grblHAL and FluidNC: 79 characters at most (the header is split over a few
  lines, long removed lines shortened with "..."), plain ASCII, and no `!`, `?` or `~` in comments.
