This page is for keeping track of small cleanup tasks that need to be done to the code.  They should generally be easy to do.  Someone just needs to find the time to do them.

* Eliminate `SemanticsCommon.re` and follow the code style guide about type definitions
* Break `Dynamics.re` into a separate `dynamics` directory and break it out into separate modules for `DHExp`, `DHPat`, etc.
* Enable left bar (i.e., "Edit Actions") in `dev`.
* Delete or make compile `HistoryPanel.re`
* Delete or make compile `Helper.re`
* Split modules in `GeneralUtil.re` into separate files
* In `SvgShapes.re`, "get svg stuff working with incr_dom"
* In `master` branch, rename "Danger Zone" to "Use Development Version" or something.
* Ensure all links are `https` instead of `http`.  The "Danger Zone" link doesn't for some reason.
* Commented `action_input_button` in `ActionPanel.re`
* Simplify "Skel" parsers
  * Use shunting yard algorithm?
  * Good starter project?
  * Move into own folder?
* Eliminate need for serialization?
* `[@deriving show]`?
* `Monad.re` is unused?
* `Deserialized.block_of_string` is unused.  Delete it?

* Flaten-away `hazelcore/semantics` and `hazelweb/gui`

Large files to consider refactoring or breaking up (with line count):
- 1268 src/hazelcore/semantics/ZExp.re
- 1788 src/hazelcore/semantics/CursorInfo.re
- 1824 src/hazelweb/gui/CursorIndicators.re
- 2046 src/hazelcore/semantics/CursorPath.re
- 2205 src/hazelcore/semantics/Dynamics.re
- 2216 src/hazelcore/semantics/Statics.re
- 3206 src/hazelweb/gui/Code.re
- 7071 src/hazelcore/semantics/Action.re
