## Summary

<!-- Briefly describe what this PR fixes or adds and why. -->

## Changes

-
-

## Verification Checklist

- [ ] `pywer/` keeps zero external runtime dependencies (Python 3.10+ standard library only)
- [ ] Passed `python -m compileall -q pywer tests tools examples`
- [ ] Passed `python -m unittest discover tests/ -v`
- [ ] Passed relevant smoke tests (`tools/smoke_test_*.py`) and `tools/pywer_pack.py`
- [ ] Added `# SPDX-License-Identifier: Apache-2.0` header to newly authored Python files
- [ ] Committed with DCO `Signed-off-by:` trailer (`git commit -s`)
- [ ] Updated `NOTICE` / `THIRD_PARTY_LICENSES.md` if any third-party code or protocol data changed
