[https://github.com/google/closure-library/wiki/Team-Meeting-notes](https://github.com/google/closure-library/wiki/Team-Meeting-notes)

Agenda Aug 18:

  * general policy on reviews for “corner cases”, old supported browsers
  * bug bankruptcy?
  * i18n updates?
  * goog.ui roadmap

Notes Aug 18

  * Webkit + Edge + Modern FF should be the default code path
  * Questions around which browsers we should still support
     * Basically, anything that our customers still need (which unfortunately it still
sometimes IE6)
        * We can’t test on these easily… how feasible is it? Error reports in the wild
are only signal. 
     * GWS definitely still uses some low level libs for heirloom plus
        * Can we audit what’s used? 
  * Corner cases => closure’s value… TL;DR don’t be paralyzed by super obscure edge
cases. 
  * goog.ui => get a goog.ui owner to review external PRs/bugs
     * do we need to spin goog.ui off into its own thing?
        * does this fit into Closure the good parts split?
        * bhaskar: I like idea of splitting off into own thing
        * putting into its own repo sends a message => these are separate. 
        *      * In general, people wonder what UI framework to use.
        * Do we need to be advocating for people to use a particular one?
        * We don’t really know which is best atm. Wiz => web components => Angular =>
goog.ui?
        * We, as Closure team, can maybe at least outline the trade offs between each.
           * Create a doc to compare?
  * Bug bankruptcy??
     * Old bugs represent the state of things
     * Internally: not as concerned about closing things
     * Bug scrub session? 
        * once a week have a dedicated time to triage/resolve bugs
        * Use labels/hotlists for active/inactive bugs
        * John: see what works for people
     * Long bug list hard to reason about -> trying to decide what’s relevant what’s
not




Agenda Aug 4:

* note taking and sharing them

* closure-reviews@ recommended reviewer?

* ES6 polyfills update 

* compiler errors in tests not always appearing up as test breakages. 

* external testing

    * compiler errors (test only files without _test.js)

    * travis unit tests

    * jscompiler based linter externally

    * clang format externally

* internal testing

    * structure: genjsdeps generated tests

* notes - sending internal/external

* github pull requests

Notes Aug 4:

* Regarding note taking:

    * designate note takers at the beginning.

    * for today.

* Re closure-reviews:

    * auto-add closure-reviews coming in Q3.

* polyfills

    * sdh:

        * not much time to work on it lately

    * actually worked on ES6/ES3 compilation in blaze

        * haven't gotten far.

* Compiler errors:

    * compile=check_only on every test in Closure

    * bug in blaze: only compiles the test file.

    * compiler errors in tests should show up as breakages.

    * john: rules historically maintained by web testing people.

    * missing many compiler errors.

    * Tyler digging into it.

    * John:

        * in interim -- any fix?

        * Tyler: best course of action -- see if it's a regression, find the regression, revert.

* John: External testing.

    * tests external -- warning flags.

    * turning it on -- some test files used in unit tests but not in _test.js have compilation errors

        * have to iron these out.

    * When we moved from _test.html -> _test.js

        * ended up dropping some unit tests.

    * These need to be cleaned up before we turn on stricter compilation externally.

    * Joel update re: travis:

        * worked with "* cross" on Angular team about github/travis

        * worked out basis  automated testing.

        * hacky approach

            * using "protractor" -- wrapper around web driver

            * runs tests on firefox.

            * parses the output to find success/failure.

            * In future: hit some of the exposed hooks.

            * in future: employ karma & "sauce lab"

        * you can pay travis for dedicated resources.

            * we should probably do this.

    * nathan:

        * would also be nice to get node working to do this command line

        * john: also phantom js would be 

        * nathan: continued inquisition regarding running tests

        * john: there is some facilities for this with karma.

    * Joel: some failures.

        * john: specifics about needing to POST and other things.

            * subdomain, file urls, etc.

        * right now we disable a lot of these in internal runner.

        * just need to look into these for the external world

            * possbile to skip them, moe strip, internal only, expected errors, rather than trying to debug specicific conditions.

* John:

    * question for Andy re: clang-format

    * long thread on clang-format re: bad formatting.

* John: <Internal testing>

* Sending notes externally:

* Discussion of github, issues, pulling PRs and interactions with MOE, single-CL ingestion, etc.

    * this all expected to improve.
