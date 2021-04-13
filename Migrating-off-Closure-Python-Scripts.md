We are planning to deprecate and remove the Python helper scripts `closure/bin/**/*.py` from the Closure Library GitHub repository. These are old scripts that have obsoleted by other, actively maintained solutions:

* `closure/bin/build/closurebuilder.py`: A convenience wrapper around Closure Compiler itself; users are encouraged to move to directly invoking Closure Compiler (this is mentioned in a [warning](https://github.com/google/closure-library/blob/7d07947d3f1e8a9a10626d9b57a10f793c2f96a7/closure/bin/build/closurebuilder.py#L263-L271) emitted by the Python script).
* `closure/bin/build/depswriter.py`: A tool to write `deps.js` files; users are encouraged to use [`google-closure-deps`](https://www.npmjs.com/package/google-closure-deps) (a re-implementation in JavaScript) instead.
* `closure/bin/build/*.py` (remaining files): These are helpers for the other scripts in the same directory. If you have scripts that depend on these files, please fork them into your own repository.
* `closure/bin/calcdeps.py`: Obsoleted by `closure/bin/build/closurebuilder.py`, which is listed above.

For anyone who is using any of these files, please move to the suggested alternatives as soon as possible. If you find that your usage is not covered by the suggested alternatives, please let us know by filing a GitHub issue.

We will keep this GitHub Wiki article up-to-date with details on migration as they come up.