# Revising and testing runtime motion

Read this when a user rejects a dash's feel, asks to retain an earlier version, adds combat to
movement, or needs help editing AnimSaves. These are integration lessons, not new API promises
for the bundled controllers. Adapt the existing project instead of installing another driver.

## Preserve what was accepted

Save the current clip and controller before editing. Identify the approved source and the
requested change: silhouette, limb path, timing, root travel, or an unwanted action. Change
that part first, then compare at the same time and camera angle. Repeated requests for the old
vibe are evidence to restore that motion, not to add more anticipation or stronger easing.

For “the old dash without its punch”, retain the flight keys, easing and limb offsets through
the last flight pose. Cut before the strike starts and author only the return to locomotion.
Removing damage or a Hit marker leaves a visible punch. Keep the complete striking variant
under a separate name when requested. Compare the retained frames numerically; inspect the
new seam at full speed, since matching endpoints alone does not prevent a visible brake.

Do not silently retime a sampled reference with a weight preset or thin away a brief asymmetry.
Choose reduction tolerance by comparing the exported clip too. An exact match to the project's
previous clip is a narrower claim than an exact match to a commercial game's animation.

## Diagnose the silhouette and the phase

- **Legs in flight:** track each shin's top, sole and distance from the torso across takeoff,
  coast and landing. A foot clear of the floor can still have its upper block inside the torso.
  If both feet fly in the reference, the apparent support leg flies too. Keep visible shin
  length and separation; do not invent a planted foot to satisfy a ground check. Preserve
  reference-specific asymmetry: a back dash may have both shins forward at different heights,
  while a side dash may carry one higher and the other below the rolled torso.
- **Arms:** compare each forearm independently from front, side and rear. Folding a forearm
  inward does not mean translating its fist through the chest. Check the path as well as the
  peak pose; a symmetric pair or a mirrored whole body can erase the intended balance.
- **Weight and smoothness:** compare launch, sustained flight and recovery separately. Keep
  the reference's uneven timing and offsets without manufacturing a bounce, counter-lean or
  punch. A strong impulse can lead into a quiet coast; stopping at every key feels rigid.
- **Jump revisions:** when asked to reuse the first jump for double jump, reuse its impulse
  pose and rhythm before changing the post-launch leg release. Avoid adding a deeper tuck;
  check the shins remain visibly below the torso through the transition to Fall.

An audit passing does not settle a visual complaint. Inspect the reported skipped checks and
compare the actual blocks in runtime views. Airborne metadata describes intentional flight;
it does not excuse limb intersection or a budget increase.

## Root motion, animation and input must agree

Keep root travel, pose playback and recovery as separate timings. Reaching the target distance
does not necessarily end the clip. Confirm whether a requested floating beat is visual torso
lift, actual root lift, or both. Apply a ground takeoff impulse only when grounded; an air dash
must retain gravity unless the requested mechanic explicitly suspends it. Check wall stops
with the live character volume, not only a root ray or an offline pose.

Every completion and interruption path must release the ability and restore the settings it
owns: rotation constraint, AutoRotate, speed, collision and temporary forces. Death/respawn
must not retain an old controller or delayed hit. After a dash, verify Idle, Walk, reverse Walk
and Fall as appropriate; a non-nil animation name does not prove its playhead is advancing.

For rapid left/right changes with camera lock, preserve gait phase and ease the facing/lean
direction rather than restarting the clip on each sign flip. Treat near-zero direction and
angle wrapping explicitly. Keep diagonal input normalized and independent of the selected
cardinal clip. Verify the user's bindings across keyboard, native mouse lock and custom input;
Shift sprint / Ctrl lock is a project choice, not a rule for every game.

## Combining a plain dash with fist combat

Use the project's existing action arbitration and animation owner. Define which inputs select
plain dash versus dash-punch, including either press order and the startup window. Upgrading
an active dash should preserve its elapsed phase and distance; restarting it can teleport or
double the travel. Cancelling an early fist into dash-punch must invalidate the fist's pending
hit. Plain dash has neither a strike pose nor damage when the user requested neither.

For a four-hit string, derive hit/cancel timings from the clips and include hit-stop in readiness.
The server chooses combo index, timing and targets, and validates state, cooldown, payload,
range, facing and obstruction. Client prediction must reconcile acceptance/rejection without
leaving a frozen pose. Each victim receives at most one hit per swing. Stun and death invalidate
pending hits and buffered input; finisher recovery must not permit an extra fifth hit.

Test an accepted buffered press relative to the current ready time, not a guessed sleep after
the previous click. Hit-stop and the server acknowledgement can move that boundary. Verify
one buffered press yields exactly one next attack, as well as reset after a pause, spam, a late
dash-punch request, an interrupted hit and attacking after respawn. Test the implementation's
chosen window; do not widen it merely to make a test pass.

## Verify and hand over the version that actually runs

Use a small regression set selected for the change: altered dash phases, return to locomotion,
rapid camera-locked A/D, diagonal speed, airborne gravity, wall stop, affected jumps and combat
cancels. In Studio, inject a temporary LocalScript when a plugin evaluation cannot access the
live controller; its require cache may differ from the player's. Disable PlayerModule controls
and sink competing action bindings during automatic movement tests, then restore both. Record
runtime pose, travel and advancing playheads, not just the result of an API call.

For visuals, compare source and revision at the same playback speed and camera. Confirm the
preview file's encoded duration (GIF delays use 10 ms units; see `weight-and-feel.md`). Test the
runtime fade separately; pose-only previews do not include root travel or prove gameplay feel.

Before replacing saves, inspect the real rig and follow `AnimSaves.Value` when AnimSaves is an
ObjectValue pointing to a holder elsewhere. Preserve Automatic Save, user-authored poses and
unrelated clips. Back up only the assets being replaced. Update the runtime modules, editor
saves, import model, demo, preview and documented controls that this project actually ships;
rebuilding a clean demo must not discard the user's editing rig. Read back the live sources and
clip names to confirm the delivered package matches the tested version.

When teaching an editor workflow, inspect the user's installed editor and current selection.
Show one short step with a screenshot of the actual button, selected rig or save at that step.
Do not invent menu names or substitute a generic tutorial when the UI differs. Keep the final
handover brief: what changed, controls, preview/package links, checks run and any untested mode.
