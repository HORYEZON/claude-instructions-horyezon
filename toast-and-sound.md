# Every action answers with a toast and its sound

Every new feature, and every change to an existing one, confirms each thing a person does (save, switch on or off, add, upload, delete, restore, publish, send, take down) with a **toast**, and the toast plays its **sound**. Same words, same look, same sound on every site and in every module. The owner, 12/12/26: "everytime na may new featured … dapat uniform na may toast and sound".

**Why:** a control that saves silently looks exactly like one that didn't work. The owner found the Screenshot switches in kalamari.arts doing nothing visible or audible (fixed in v7.22) and asked for this to be the default from now on, not something checked feature by feature.

**How to apply:**

- **Import `toast` from `@/lib/toast`**, never straight from `react-hot-toast` (kalamari.arts, scriptovernovel.music, kstudio). The wrapper plays the sound set in **Settings → Sound**: `toast.success` plays the success sound, `toast.error` the error sound. Only `<Toaster>` comes from the library.
- **Switches** use `lib/admin/toggleToast.ts`:
  - `toggleSaved(label, on, words?)` when the flip is saved at once (*"Watermark off"*, *"Logo shown"*). This is the default for a switch: flipping something on or off is a finished decision.
  - `toggleStaged(label, on, words?)` only for a switch inside a form whose whole point is one Save (*"… — remember to Save"*). Never toast "saved" for something that isn't.
  - A switch saved at once writes only itself (apply it to the last *saved* settings, not the form), so other unsaved edits stay unsaved. On failure it flips back and toasts the error.
- **Success wording decides the sound.** A success message with *delete*, *remove*, *trash* or *discard* plays the delete sound. Use those words for deletes, and avoid them elsewhere (*"Card behind the logo off"*, not *"… removed"*).
- **Errors** say what failed (*"Failed to update the watermark"*), via `toast.error`, and undo any optimistic change.
- **Warnings and confirmations** use `AdminConfirmModal` (it plays the confirm sound), or `useConfirmSound(open)` for a custom one.
- **An action that deserves its own sound** (like Take It Down) gets a new key in `lib/sound/registry.ts`, so it shows up in **Settings → Sound** with its own preset, upload and volume. Play it with `playSoundEffect(key)` where the action happens.
- **Visitor-facing actions** follow the same rule: a visitor who saves, sends, downloads or takes something down gets a toast (or the page's own message) and the sound.
- **horyezon.dev** has its own admin toast (`components/admin/toast.tsx`) and no sound engine yet. Still toast every action there; adding sounds is the owner's call.
- **When you review or test a feature**, flip every switch and press every button once: each must show a toast and play a sound. Say so in the release's "Verified" line.
