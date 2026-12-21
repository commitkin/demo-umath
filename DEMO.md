# Commitkin historical replay for umath and Plurimath maintainers

[Commitkin](https://www.commitkin.com) packages the umath library change in this repository and runs the original Plurimath UnicodeMath grammar spec in [demo-plurimath](https://github.com/commitkin/demo-plurimath). This independent replay implies no endorsement by the original projects.

The main branch snapshots [plurimath/umath at 2d16f98](https://github.com/plurimath/umath/tree/2d16f98bd3bb91562cd75eb7683d722ee521d3ee). The engine branch snapshots [the merge of PR #38](https://github.com/plurimath/umath/tree/d244f8c54f6c40f97149d92e4406e11c7c0f44e7). The internal Engine.run signature changed in [232d431](https://github.com/plurimath/umath/commit/232d431c013b1d79d63181edb419f651f65182bf). Both snapshots identify as 0.2.7. Each omits the upstream .github directory and adds this note. The gemspec and packaged sources are unchanged.

Copyright 2026 Ribose Inc. See [the original BSD 2-clause license](LICENSE.md).
