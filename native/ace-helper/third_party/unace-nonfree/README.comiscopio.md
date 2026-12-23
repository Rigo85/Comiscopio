## Vendored Source Notes

This directory contains a vendored snapshot of Debian's `unace-nonfree` source package.

Origin:

- package: `unace-nonfree`
- source copied from a Debian-patched working tree, not from raw upstream
- Debian source package: https://packages.debian.org/source/sid/unace-nonfree
- Debian source repository: https://salsa.debian.org/fabian/unace-nonfree
- Debian hosted sources: https://sources.debian.org/src/unace-nonfree/2.5-12/

Comiscopio-specific adjustments:

- keep the Debian patchset applied
- add a small downstream patch in `source/apps/exe/acefuncs/acefuncs.c`
  to emit machine-readable listing lines when
  `COMISCOPIO_UNACE_LIST_PREFIX` is set
- listing records contain `<prefix><unpacked bytes>\t<directory 0/1>\t<hex filename>`;
  an explicit newline separates them from legacy terminal output. Hex encoding
  prevents control characters in names from forging records. All file headers,
  including directories and non-images, participate in entry/declared-byte limits.
- preserve `source/comiscopio_limits.h` and the checks in `acefuncs.c` and
  `source/base/all/state/state.c`: the helper passes internal
  `COMISCOPIO_UNACE_MAX_ENTRIES`, `COMISCOPIO_UNACE_MAX_ENTRY_BYTES`,
  `COMISCOPIO_UNACE_MAX_TOTAL_BYTES` for listing, and
  `COMISCOPIO_UNACE_MAX_OUTPUT_BYTES` for each extraction process. The latter
  checks remaining budget **before** each filesystem write, counting all files
  that process writes. Failures emit `COMISCOPIO_LIMIT:<reason>` and exit 10.
  The helper translates the error and removes partial output. Rebuild helper
  and decoder together; their listing protocol is version-coupled.
- harden `source/base/all/lfn/lin.c`
  to avoid `sprintf` overflow and null `PATH` dereference in
  `BASE_LFN_CompleteArg0`

This vendored code is used only for ACE decompression support.

When updating this snapshot:

- reapply or verify the Comiscopio-specific adjustments above
- rebuild `comiscopio-unace` and `comiscopio-ace-helper`
- re-run the ACE smoke tests against real `.ace/.cba` inputs and
  ACE files disguised as `.cbr`

Update 0.3.1: imported Debian 2.5-12 (archive SHA256 `464c828a5e3fe0b9b75806c66e52159b4f2b18f03f247f62ce88de639c78adef`). Applied the revised patches 18/25 and new patches 28/29. The `lin.c` hunk of patch 25 is superseded by our existing checked `snprintf` and null-PATH handling; retain that downstream implementation. Entry/output limits and listing protocol are unchanged.
