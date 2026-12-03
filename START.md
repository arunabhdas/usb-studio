Build USBStudio, a Linux desktop application that makes creating a bootable
USB flash drive easy for someone who has never installed Linux.

Use “USBStudio” exactly, with that capitalization and no spaces, for the
window title, application launcher, package display name, About dialog,
README, and all user-facing text. Use `usbstudio` for the Linux executable
and Debian package name.

Implement the working application in the current repository, test it, and
build an installable Ubuntu .deb. The finished workflow should let me open
USBStudio from the application launcher, plug in a flash drive, select my
Linux images, and prepare the drive entirely through the GUI.

## 1. Development environment

Use Rust, Tauri 2, Svelte, TypeScript, and Vite. Target Ubuntu 24.04 LTS
Desktop on x86-64 for the first release. The USB drives it creates should
target x86-64 PCs with UEFI firmware.

The laptop currently runs Ubuntu 18.04 LTS. Build and test USBStudio on
Ubuntu 24.04 LTS Desktop. Check the host version before installing
dependencies. If the current environment is still 18.04, provide setup
instructions for a 24.04 desktop VM with USB passthrough. Leave any host
OS upgrade to me.

Check the actual host version and architecture first. If the machine is
literally running Ubuntu 18.04 LTS, explain how to set up a supported Ubuntu
24.04 development environment before proceeding. Do not attempt to upgrade
the host OS.

Inspect the existing repository and preserve the user's work. Give me a
short implementation plan, then carry it through to the working build.
Run the GUI as the logged-in user. Bundle frontend assets locally. Once
installed, both USB creation modes must work offline with local ISO files.

## 2. Opening screen and visual design

The window title is “USBStudio.” The first screen asks:

    What would you like your USB drive to do?

Present two large, keyboard-accessible choices:

    Start one Linux installer
    Create a dedicated USB for Omarchy, Ubuntu, or another Linux installer.

    Choose from several Linux versions
    Put several Linux images on one USB and pick one when the PC starts.

Use a four-step wizard:

    Choose images → Choose USB drive → Review → Create

Keep one clear primary action per screen. Preserve selections when the
person goes Back. Use the system light or dark theme, readable text,
generous spacing, visible keyboard focus, and accessible progress updates.
Use text alongside icons and colors. Keep device paths, checksums, and logs
under an expandable “Technical details” section.

Design for an ordinary laptop display. Make long filenames wrap cleanly.
When no USB drive is present, show “Plug in the USB drive you want to use”
and update the screen automatically when a device appears. Never preselect
a drive, even when only one is connected.

## 3. Choosing Linux images

Support a native file picker and drag-and-drop. Accept one local ISO for a
dedicated installer, and one or more ISOs for a multiboot USB. Show image
names, individual sizes, and total space needed. Allow removal of an image
before continuing.

Provide official download-page shortcuts for Omarchy, Ubuntu, Fedora, and
Arch Linux. A user should be able to open an official download page, return
to USBStudio, and select the downloaded ISO. Custom local ISOs should work
without a catalog entry.

Check that each source is a readable, nonempty regular file. Inspect its
contents and validate suitability for the selected mode as far as practical.
Document the USB-writable hybrid image formats supported by direct imaging.
For uncertain compatibility, explain what USBStudio was able to check.
Do not infer boot compatibility from a filename.

Call the Omarchy image an “Omarchy installer.” Explain that creating the USB
prepares installation media. When the user later boots from it, the Omarchy
installer separately asks where to install the operating system. Link to
Omarchy’s official installation guide for current firmware requirements.

Offer an optional expected SHA-256 field per image. If provided, require a
match before making changes to the USB. Display the outcomes separately:

    Matches the supplied checksum.
    The copy on the USB matches your selected file.

Only display “Boot tested” for combinations actually tested. Record the
image version, architecture, firmware mode, and Ventoy version where relevant.

## 4. Dedicated installer mode

Write the selected hybrid ISO to the whole selected USB device using bounded
streaming I/O in Rust. Keep memory use independent of ISO size. Unmount
eligible target volumes before writing and prevent conflicting operations
while writing. Do not format the drive before writing the hybrid image.

Flush pending writes. Reopen the same validated device for reading and
verify exactly the number of bytes written. Compare the read-back SHA-256
with the digest of the source bytes used for the job. Handle short reads,
short writes, source changes, and device removal. Report completion only
after verification succeeds.

## 5. Multiboot mode

Use a pinned official Ventoy Linux release. Check its upstream documentation,
verify the release archive against a pinned upstream digest at packaging
time, and include its required runtime files and license notices. The
installed application must be able to prepare a USB without downloading
or executing a remote script.

Support two workflows:

A. Prepare a new multiboot USB

   Explain that preparation erases the selected drive. After the user
   confirms, install Ventoy using the pinned version’s supported interface.
   Wait for partition discovery. Identify the data partition on the same
   physical device. Check actual free space before copying the ISOs.

B. Add images to an existing Ventoy USB

   Detect the Ventoy installation using its supported detection interface.
   Offer “Add images to this USB.” Preserve the existing bootloader,
   partitions, and files. If detection is ambiguous, stop with an explanation.
   A failed add-images operation must never fall back to formatting.

Copy each ISO to a temporary filename that Ventoy will not list as a boot
image. Flush and verify the copy before publishing its final filename.
Skip identical images. If different images share a filename, let the user
keep both with distinct names. Never silently replace an existing file.

## 6. Make the correct USB drive easy to recognize

Use Linux block-device metadata and UDisks2 where appropriate. Show the
manufacturer, model, capacity, and existing volume labels. In Technical
details, show the device path and available serial information. Refresh the
list on insertion and removal without transferring a selection to another
drive.

Only offer positively identified USB whole drives. Verify USB transport and
device ancestry because some USB flash drives report themselves as fixed
disks. Exclude internal disks, standalone partitions, and devices backing
the running OS, boot files, active swap, live-session media, or any selected
source ISO. Resolve physical parents through stacked block devices. If the
app cannot establish eligibility, disable that target and explain why.

Make Review specific enough for someone to recognize a mistake. Example:

    You are about to erase Kingston DataTraveler · 64 GB
    Current volume: FAMILY_BACKUP
    Image to write: Omarchy installer
    All files currently on this USB drive will be erased.

    [Go back]                     [Erase this USB and create installer]

For an existing Ventoy drive, use wording that reflects the actual operation:

    Add 2 images to Kingston DataTraveler · 64 GB
    Existing images will stay on the USB.

    [Go back]                     [Add 2 images]

## 7. Privileges and device identity

Keep the Tauri GUI and file picker unprivileged. Use UDisks2 and narrowly
scoped polkit authorization where appropriate. If a privileged helper is
necessary, package it as a root-owned component with fixed operations and
typed requests. Validate the caller, source, target, and device eligibility
on the privileged side. Never accept arbitrary shell commands, executable
paths, or frontend-supplied destination paths.

Bind each confirmation to the specific device and operation shown on Review.
Revalidate identity, capacity, eligibility, and source location after
authorization and immediately before destructive work. A replacement drive
that reuses a path such as `/dev/sdb` must require a new selection and
confirmation. Hold a validated device handle where possible. Explicitly
address the device-replacement race when invoking an external installer
that reopens a path. Fail closed if identity becomes uncertain.

Prevent simultaneous jobs on the same device. Keep Tauri permissions
minimal and disk operations off the UI thread.

## 8. Progress, cancellation, and completion

Display the real stage of each job, for example:

    Preparing your USB
    Copying Ubuntu — 1 of 3
    Writing the Omarchy installer
    Checking the USB copy
    Ready to eject

Show measured byte progress when available. Use an indeterminate indicator
when a stage has no measurable percentage. Keep the window responsive.

Cancellation before writing must leave the drive untouched. After writing
starts, explain whether interruption would leave an incomplete installer.
Handle cancellation at safe boundaries. During an add-images job, preserve
verified images and clean up the current partial copy when possible. Never
automatically resume writing after a disconnect or restart.

Handle insufficient space, denied authorization, a busy drive, read-only
media, source changes, unplugging, failed verification, and eject failure.
For each error, explain what happened, what is known about the drive’s
state, and one concrete recovery action.

The completion screen should name the USB and the images successfully
written. Offer “Safely eject.” If verification passed but eject failed,
preserve the verification result and offer “Retry eject.”

After a successful eject, display brief boot instructions:

    1. Plug the USB into the PC you want to start.
    2. Restart that PC and open its one-time boot menu.
    3. Choose the USB drive.
    4. For a multiboot drive, choose the Linux image from the menu.

For a dedicated Omarchy installer, tell the user to expect the Omarchy
installer and to review its destination-drive choice carefully.

## 9. Tests and acceptance criteria

Keep imaging and device-selection logic testable independently of the GUI.
Provide a clearly labeled demo mode for UI development. Production must use
the real backend and must never silently switch to simulated success.

Automated development tests may write only to temporary files, disposable
virtual disks, or virtual-device fixtures created for the test. Never use
a physical drive for an automated write test. The first physical write
must happen in the installed GUI after I select and confirm the named USB.

Cover at least these cases:

- A protected system drive is unavailable, including through stacked devices.
- A USB containing a selected source ISO cannot become the destination.
- Unplugging one drive and inserting another invalidates confirmation.
- A wrong expected checksum stops the job before any destructive operation.
- Direct imaging verifies the written region of a larger destination.
- Adding an ISO to a Ventoy USB preserves an existing ISO byte-for-byte.
- Interrupted copies and filename collisions preserve existing files.
- The GUI remains responsive and reports verification and eject separately.

Where available, boot disposable USB disk images in QEMU using OVMF and
USB mass-storage emulation. For a dedicated Omarchy USB, check that the
installer reaches its first interactive screen. For multiboot, check that
the Ventoy menu appears and that each tested ISO reaches its own startup
screen. Stop before installing an operating system. Record precisely which
checks ran and which remain unverified.

## 10. Deliverables and handoff

Deliver the source code, lockfiles, tests, Ubuntu application launcher,
USBStudio icon, required authorization policy, and installable .deb.
Make sure the installed package can locate its privileged components and
Ventoy runtime when launched from the desktop, independently of the
working directory.

Include a concise README with prerequisites, local development commands,
test commands, package build commands, and a beginner walkthrough for both
USB creation modes. Where feasible, install the package and launch it in a
clean Ubuntu 24.04 desktop VM.

Finish with the actual package path, exact install and launch commands,
the workflows you verified, and any remaining hardware or boot checks.
Do not claim a physical USB was created during development. My final step
should be to launch USBStudio and create it through the GUI.
