# jivip design notes

These design notes explain why jivip keeps its gps strip scan report sorted, small and free of runtime dependencies.

Goal: gps strip scan for image metadata. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- EXIF orientation means stored pixels may be rotated relative to display, so this case is handled explicitly.
