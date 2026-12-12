# Add a custom model annotation

A modelling convention that declarative TMDL and built-ins cannot express can live in a custom Python annotation handler. Here, a small handler reads an annotation on a native measure and sets its display folder in the deployed definition.

## Before you start

This example builds on the Parcel model, shared policy and local overlay from [Share native modelling standards](shared-policy.md) (follow that page first if you are starting here).

**Annotation files are trusted executable Python.** Weaver loads them while parsing a project, including during `weaver check`, so do not run Check or Build on an untrusted project. They are executable Python code, not passive metadata, and Power BI Desktop does not run them.

## 1. Define the handler

Create `PowerBI/annotations/Parcel__DisplayFolder.py`:

```python
"""Place an annotated measure in a native display folder."""

from weaver.semantic_models import Annotation


class Parcel__DisplayFolder(Annotation):
    scopes = frozenset({"measure"})

    def apply(self, target):
        if not self.value:
            self.error("requires a non-empty display folder")
        target.displayFolder = self.value
```

Weaver discovers one self-contained subclass per file, with a matching filename stem and class name. `__` separates namespace segments: `Parcel__DisplayFolder` becomes `Parcel.DisplayFolder`. `Weaver` is reserved for built-ins. Here, `scopes` limits the handler to measures; `apply` changes the live native object and returns nothing.

## 2. Declare its use

The model overlay `PowerBI/Parcel/Parcel.tmdl` contains:

```tmdl
model Model
	annotation 'Weaver.AutoHideForeignKeys' = true

table Delivery
	measure 'Delivery Count'
		formatString: 0 "deliveries"
		annotation 'Parcel.DisplayFolder' = Parcel metrics
```

The handler's `value` reads `Parcel metrics`; assignment writes the measure's native `displayFolder`. It does not introduce a new Weaver-specific property in the deployed model.

## 3. Build and inspect

```bash
weaver check
weaver build --item SemanticModel/Parcel
```

<!-- cli-capture: {"id": "88b-annotation-build", "title": "Build · apply the custom annotation"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Build · apply the custom annotation">
<figcaption>Terminal output <span class="terminal-exit">exit 0</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Workspace  Parcel Development
Catalogue  none
Targets
  SemanticModel/Parcel


Build

  Resolve semantic data sources                                                                            0.0s
    Resolve SemanticModel/Parcel                                                                           0.0s
  Read target inventories                                                                                  0.1s
  Read semantic sources                                                                                    0.0s
  Prepare bundle                                                                                           0.0s

Install selection
  SemanticModel/Parcel
    changed                 1
    selected for build      1

→   SemanticModel/Parcel · Deploy semantic definitions · 1 action
<span class="terminal-status-green">✓   SemanticModel/Parcel · Deploy semantic definitions · 1 action                                         21.1s</span>
→   SemanticModel/Parcel · Verify deployed semantic definitions · 1 action
<span class="terminal-status-green">✓   SemanticModel/Parcel · Verify deployed semantic definitions · 1 action                                20.3s</span>
  Install                                                                                                 41.4s
<span class="terminal-status-green">✓ Build                                                                                                   41.5s</span>

Installation
<span class="terminal-status-green">    2 succeeded</span>
    0 failed
    0 skipped
  Report  [local-path]
  Bundle  b342ef06ce7697b381eb214085a49ae0ee2f2801b4d2a6ad3ce47762427e927a
</code></pre>
</figure>
<!-- /cli-capture -->

```bash
weaver load SemanticModel/Parcel
```

The deployed Delivery Count measure now has `displayFolder: Parcel metrics` and keeps its `0 "deliveries"` format; its partition is unchanged. Build applied the handler to the deployed definition only. Your authored TMDL still contains just the annotation.

## 4. Read a located diagnostic

Create `failure/Parcel.tmdl` with this complete declaration for the optional failure exercise:

```tmdl
model Model
	annotation 'Weaver.AutoHideForeignKeys' = true

table Delivery
	measure 'Delivery Count'
		annotation 'Parcel.DisplayFolder' = ""
```

Swap it in, Build, then put the normal overlay back. Build refuses before deploying anything, so there is nothing to undo in the workspace:

```bash
cp PowerBI/Parcel/Parcel.tmdl Parcel.tmdl.saved
cp failure/Parcel.tmdl PowerBI/Parcel/Parcel.tmdl
weaver build --item SemanticModel/Parcel
mv Parcel.tmdl.saved PowerBI/Parcel/Parcel.tmdl
```

<!-- cli-capture: {"id": "89-annotation-diagnostic", "title": "Build · located annotation error"} -->
<p class="terminal-intro">The command returned:</p>
<figure class="weaver-terminal" aria-label="Build · located annotation error">
<figcaption>Terminal output <span class="terminal-exit">exit 1</span></figcaption>
<pre tabindex="0" aria-label="Terminal output"><code>Workspace  Parcel Development
Catalogue  none
Targets
  SemanticModel/Parcel


Build

  Resolve semantic data sources                                                                            0.0s
    Resolve SemanticModel/Parcel                                                                           0.0s
  Read target inventories                                                                                  0.1s
  Read semantic sources                                                                                    0.0s
<span class="terminal-status-red">✗ Prepare bundle                                                                                           0.0s</span>
<span class="terminal-status-red">✗ Build                                                                                                    0.1s</span>

<span class="terminal-status-red">error: PowerBI/Parcel/Parcel.tmdl:6: Parcel.DisplayFolder: requires a non-empty display folder</span>
</code></pre>
</figure>
<!-- /cli-capture -->

Run these commands one at a time. In an interactive terminal a refused Build waits at `Enter to retry, Esc to exit`, and a pasted next line would be read as that answer. Press Esc, then run `mv`.

The handler calls `self.error(...)` on the empty value, and Weaver reports the exact file and line of the annotation. `weaver check` loads the class and checks the annotation syntax, while the handler itself runs during Build, which is why the value error appears at build time.

## Handler phases { #choose-a-phase-only-when-needed }

`weaver.semantic_models` provides the public handler base class and model objects; compiler internals are not part of that API. Calling `self.error(...)` reports a located error and stops compilation.

By default, handlers run in the `post_schema` phase, after managed-source columns have been generated (which is what this display-folder handler uses). If a handler needs to add tables, columns or a `Weaver.Source` annotation before generation runs, set `phase = "schema"` — adding a managed source during `post_schema` is rejected. When models use composition, Weaver merges the raw base models first and then runs handlers once on the final model.

These conventions also apply to models backed by a Fabric Warehouse: [Connect a managed Fabric source](managed-sources.md) adds one alongside `Parcel`, and [Validate a semantic model](validation.md) checks measure results directly.

## Related tasks

- [Look up the supported extension API](../reference/python/semantic-models.md).
- [Built-in semantic-model annotations](../reference/power-bi/annotations.md).
- [Compose model variants](composition.md).
