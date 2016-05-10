[https://github.com/google/closure-library/wiki/Team-Meeting-notes](https://github.com/google/closure-library/wiki/Team-Meeting-notes)

Agenda May 10, 2016
* ES6
  * Transpiling debug loader still in the works. Hopefully done soon.
  * still refactoring polyfill runtimes: next step is consolidate tests w/ other runtime tests, then split up the actual libraries
* Internal discussions

Agenda April 26, 2016
* Meeting canceled.

Agenda March 29, 2016
* Mostly internal planning disucssions
* Documentation: Making a lot of progress converting devguide to markdown, Converted something like 18 pages, including revision of A11y/I18n docs. Then we can scrub and publish externally.
* Closure book: having trouble getting rights to make it public. 

Agenda March 15, 2016
* Need to rework ES6 polyfills => Compiler rolled back. Polyfills add to native array prototype and this breaks “for-in” loops.
  * Can we add properties and make them non-enumerable? The only problem with this is, no IE8 support. We still have IE8 required support. IE8 non-trivial market share.
  * Only discovered issue when tried to enable the polyfill by default in new compiler release.
  * ES6 TranspilingBundler is broken due to this as well. 
* Putting closure book online & free -> still working out issues. 

Notes March 1, 2016
* Synchronous ES6 module loading doesn’t work per current spec
  * key resolution is asynchronous, unfortunately :-(
  * but still unclear what parts of this spec is going to actually be implemented
  * browsers are implementing the level 0 spec, which supports simple modules but no late loading, nor bridge            between scripts and modules
  * pushback when trying to get a synchronous piece into the spec
  * upshot: likely to end up with a simple System.loader.import but nothing else; important to not be married to the loader spec
* Modules in new Closure Library
  * goog.module(‘es:google3/some/path’), goog.require(‘es:./some/path’);
  * desugar ES6 modules into this, should work w/ debug loader, able to migrate individual files
  * need to post to closure lists about this
  * offline: can we make goog.module no-arg?
* Development server
  * startup is 10-15 seconds, but loading the initial bundle might also be slow so might not matter
  * might be able to do these in parallel
    * A-F is just the skin, so moving away would be easy if we need to
    * file watcher picks up new files, so that helps

Notes Feb 16, 2016
* Development server
  * Slow example from talk (4s for single-file bundle) → talked with team - 2s is build dep detection, 2s is JVM/Compiler (which is doing some redundant parse work to wrap modules, etc) → filed two bugs
  * Bulk of time is parsing flags, generating options, etc
  * Don’t want to recommend bundle mode long-term: (1) slow, (2) not suitable for production, (3) not great for debugging
  * Still working through how to merge test vs dev infrastructure
  * Want to get test server release coupled with compiler release → no response yet
* Documentation
  * Jon is still working on internal docs, will eventually push over wall/scrub
* External node tools
  * Needs to pass a bunch of exclusion flags to compile library, replicating our internal config
  * Considering converting compilation step to a node script, which understands exclusions and various modes
  * Also want to expose depswriter script as node → should coordinate
* Open-sourcing JSPB
  * Their tests have some special handling to test in both CommonJS and Closure - we have a solution with     bootstrap script, but worried about creating a hard dependency on our bootstrap, which isn’t maintained as   actively/closely as it could be
  * If we break them, they’ll hopefully complain loudly enough
  * Can we replicate the JSPB CommonJS unit test in our own codebase?
  * Would this dependency make it harder for us to move away from the bootstrap down the line?
    * Could be addressed by NPM versioning
* ES6
  * Sending out polyfill email today, hopefully

Agenda Feb 2:
* External Documentation
  * Being improved across the board
  * Exporting internal docs to external GH pages almost ready
* Closure release process is now complete
  * Synced with compiler release
  * Releases found under GH release UI
  * Release notes are automatically generated from internal API changes
  * Should benefit many external users
* ES6
  * Working on build plumbing - two steps forward, one step back; working through lots of global errors
  * Polyfills almost ready to go, missed this release but hopefully will release mid-February
  * Why didn’t we just use some external polyfill library? (external thread asking this) don’t remember the details, but they’re written now. Responded to external closure-library-discuss thread.
* Clang-format
  * Whole library is formatted and Travis checks are set up externally
* Added code mirror editor to compiler web service https://closure-compiler.appspot.com/home will be released soon

(Holidays, limited meetings)

Agenda Dec 8:
* ES6
  * Polyfills coming together
  * Working on language detection
  * Demo of Closure to ES6 class rewriting working

Agenda Nov 24:
* ES6
  * Polyfills out for review

(No other externally relevant discussion)

Agenda Nov 10:
* MS Edge tests are fixed.
* Sauce labs contract is completed.
* clang-format all Closure code internally - few remaining blockers.
* Talk about formal Closure release process
  * Tag releases to match compiler
  * Good for external Alphabet customers
  * Need release log, similar to what compiler does
* Closure fork?
  * Unhappy about goog.provide/require
  * NPM incompatibility 
  * Can't "pick things out" of the lib
  * Other options
    * Fork and change
    * We make changes
* John's response:
  * things we're concerned/thinking about.
  * we don't want to go to NPM and then ES6
  *we don't want apps to have two copies of things.

Agenda Sept 1:

  * closure browser support policy
  * use of goog.module for new closure classes
  * ES6
  * PR, bug scrubbing status
  * i18n update.
  * external testing infra
     * (sauce labs, …)

Notes Sept 1

  * John Lenz sent out closure-support-policy document for internal review
     * overview of Closure policy on what/how we do support.
     * goal to formally state what people don't care about anymore.
     * sent to select group + closure-team
     * needs some polish and incorporation of feedback,
     * then publish, external version sans internal things.
     * Joel: even think it's a bit lenient.
        * if web search says we need IE6, we need ie6.
     * Andy:
        * web search  probably not going to get off IE6 any time soon.
        * but no need to be wildly paranoid.
     * Nathan:
        * browser support flags and the like, though this is out of scope.
     * Drawing line between active support and best effort.
        * also determines what we are pushing web infra to support.
     * Mostly exists to delineate and document a policy.
        * then we can debate over a documented policy.
     * Joel: what's the feedback loop?
        * we should expect to revisit regularly.
     * Nathan: will we ever move this to .md?
        * John: it's currently partially internal
           * can move to markdown in future.
     * John:
        * getting rid of a few things:
           * before some Chrome Version
           * before some Safari
           * before some FF
           * before IE6
  * John: use of goog.module for new closure classes
     * should we force this yet?
     * Andy:
        * downsides?
     * 1) JSTD doesn't work with non-bundled stuff.
     * Andy: lack of 3rd party test support should block
     * Closure the library can use goog.module
        * anything using the goog.module needs appropriate support
        * JSTD does not have this.
        * Nathan: who uses jstd.
           * tactile, docs.
        * John: want to look at use history of jstd.
        * Nathan: how hard to migrate?
           * John: possibly can add support to JSTD.
              * fixed this in JSTD for bundles, could do for legacy serve individual files.
           * Tyler: careful to not become de facto owner of JSTD.
           * John:
              * unit tests themselves are migratable.
              * the webdriver tests are harder.
     * TL;DR Let's work to eliminate JSTD
  * i18n update.
     * got an update
  * ES6
     * transpiler updates
  * PR, bug scrubbing status
  * external testing infra
     * (sauce labs, …)
     * need to discuss.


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