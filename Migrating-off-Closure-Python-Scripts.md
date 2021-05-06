We are planning to deprecate and remove the Python helper scripts `closure/bin/**/*.py` from the Closure Library GitHub repository. These are old scripts that have obsoleted by other, actively maintained solutions:

* `closure/bin/build/closurebuilder.py`: A convenience wrapper around Closure Compiler itself; users are encouraged to move to directly invoking Closure Compiler (this is mentioned in a [warning](https://github.com/google/closure-library/blob/7d07947d3f1e8a9a10626d9b57a10f793c2f96a7/closure/bin/build/closurebuilder.py#L263-L271) emitted by the Python script).
* `closure/bin/build/depswriter.py`: A tool to write `deps.js` files; users are encouraged to use [`google-closure-deps`](https://www.npmjs.com/package/google-closure-deps) (a re-implementation in JavaScript) instead.
* `closure/bin/build/*.py` (remaining files): These are helpers for the other scripts in the same directory. If you have scripts that depend on these files, please fork them into your own repository.
* `closure/bin/calcdeps.py`: Obsoleted by `closure/bin/build/closurebuilder.py`, which is listed above.

For anyone who is using any of these files, please move to the suggested alternatives as soon as possible. If you find that your usage is not covered by the suggested alternatives, please let us know by filing a GitHub issue.

We will keep this GitHub Wiki article up-to-date with details on migration as they come up.

# `closurebuilder.py`

This table shows mappings between arguments to the old and new commands.

| `$(CLOSURE_LIBRARY)/bin/build/closurebuilder.py -c ${closure-compiler.jar}` | `java --jar ${closure-compiler.jar}` (direct invocation) |
|:-|:-|
| `-i/--input="x"` | `--entry_point="x"` or `--js="x"` |
| `-n/--namespace="x"` | `--entry_point="goog:x"`(?) |
| `--root="x"` | `--entry_point="x"` or `--js="x"` |
| `-e/--exclude="x"` | `--js="!x"` |
| `-o/--output_mode="x"` | If `x` = `"compiled"`, no extra flag is needed. Otherwise, unknown (TODO) |
| `-f/--compiler_flags="x"` | Pass `x` directly to `closure-compiler.jar` invocation. |
| `-j/--jvm_flags="x"` | Pass `x` directly to `java` command. |
| `--output_file="x"` | `--js_output_file="x"` |

Examples:
* https://github.com/google/libphonenumber/pull/2605

# `depswriter.py`

This table shows mappings between arguments to the old and new commands.

| `$(CLOSURE_LIBRARY)/bin/build/depswriter.py` | `$(npm bin)/closure-make-deps \`<br>`  --closure-path="node_modules/google-closure-library/closure/goog" \`<br>`  --file="node_modules/google-closure-library/closure/goog/deps.js"` |
|:-|:-|
| `--output_file="x"` | closure-make-deps outputs to stdout; pipe stdout to `x`. |
| `--root="x"` | `--root="x"` |
| `--root_with_prefix="x y"` | `--root="x"`<br>root_with_prefix is commonly used to compute a path relative to Closure; this is done automatically by closure-make-deps. |
| `--path_with_depspath` | TODO |

Examples:
* https://github.com/firebase/firebaseui-web/pull/839
* https://github.com/firebase/firebase-js-sdk/pull/4849