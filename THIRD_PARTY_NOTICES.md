# Third-party notices

The skills in `file-pr/`, `babysit-pr/`, `sol-loop/`, `full-send/`, `full-stop/`,
`council/`, `catch-up/`, and `leaving-pr-comments/` are sourced from
[t3dotgg/tstack](https://github.com/t3dotgg/tstack/tree/b4260d887cf22bd26617cdf86847138577d46414/skills),
revision `b4260d887cf22bd26617cdf86847138577d46414`, verified against upstream
`main` on 15 December 2026. This includes the `babysit-pr/scripts/pr-wait`
executable and upstream `agents/openai.yaml` files where supplied.

All imported files are unchanged from that revision except:

- `sol-loop/SKILL.md`, which retains this repository's preference for high
  effort and fast mode (priority service tier) unless the user specifies
  otherwise, and reports when either is unavailable.
- `babysit-pr/SKILL.md`, which adds an Azure DevOps CLI fallback outside T3
  Code and uses T3 Code's native watcher for both hosts.
- `council/SKILL.md`, which keeps the rule to report an unavailable provider or
  model instead of substituting another.

The `babysit-pr/scripts/pr-wait-azure-devops` script is original to this
repository, not imported.
The local `file-pr/agents/openai.yaml` and `babysit-pr/agents/openai.yaml`
metadata is retained; upstream does not supply those two files.

`sol-loop`, `full-send`, and `full-stop` were originally imported on 30 October
2026 after being featured in
[this video](https://www.youtube.com/watch?v=5Bmp9cz1JN8&t=257s).
These are the published source files, not a transcript of the video.
`catch-up` was imported on 15 December 2026.

The following upstream license applies to the eight imported skills. A copy is
also included in each skill directory for individual installations:

```text
MIT License

Copyright (c) 2026 Theo Browne

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
