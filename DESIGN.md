# wetip-date-offset-scan design notes

These design notes explain why wetip-date-offset-scan keeps its date offset scan report sorted, small and free of runtime dependencies.

Goal: date offset scan for image metadata. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- GPS coordinates in EXIF are rationals in degrees, minutes and seconds, so this case is handled explicitly.
