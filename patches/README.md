# samplomaticport patches

## pyproject.patch
Replaces the dynamic `setuptools_scm` versioning with a static version
(`0.21.0`): the build environment has no git metadata for the source tree,
and setuptools_scm is not needed when the version is pinned. The
`samplomatic/_version.py` module that setuptools_scm would generate is
written by `zopen_init` instead.

## Notes
samplomatic itself is pure Python; the interesting z/OS work is in its
dependencies, all cross-compiled and linked on z/OS:
- qiskit (zopencommunity/qiskitport)
- rustworkx (zopencommunity/rustworkxport)
- orjson (zopencommunity/orjsonport)
- numpy/scipy (zopen wheel index)

The check phase runs a real workload: a twirl-annotated Bell circuit is
built into a template + samplex and 15 randomizations are sampled, with
measurement-flip arrays produced — exercising qiskit's Rust core,
rustworkx's graph engine and orjson's serialization end to end.
