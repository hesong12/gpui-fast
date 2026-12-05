# gpui-fast core: duplicate accessibility ids name their element

Commit `1fd882f` imports the published `gpui-fast` 0.1.19 crate unchanged from crates.io.

The only change is in builds with debug assertions: the abort on "Duplicate a11y node id" now names the element that
repeats the id (the path of element ids above it, the view that drew it and where it was built in source) and the
element that already held the id, where the published message gave the numeric id alone. A build without debug
assertions behaves as before: the repeated node is silently discarded.

Consumer evidence: https://github.com/hesong12/kiweely/issues/6733
