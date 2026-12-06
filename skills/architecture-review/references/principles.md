# Методология и примеры

Two conceptual inspirations: Nolan Lawson's discussion of epicycles in AI coding and Ilya Birman's Telegram essay «Баги из-за плохого устройства кода и объяснительное программирование» (the latter supplied in the conversation on which this plugin is based). The examples here are illustrative reconstructions, not claims about actual Apple source code. This is not an endorsement by either author.

## Example: paused stopwatch and power-saving display

Initial hypothetical implementation: `showHundredths = !isLowPowerMode`. A compensating patch: `showHundredths = !isLowPowerMode || isPaused`. It handles one case but binds a display-wide policy to the details of a stopwatch. A possible explanatory model: the element reports its required update frequency and the display policy decides visibility using the permitted frequency. A paused value has frequency zero. The invariant is that an element requiring more updates than the display permits is hidden, assuming that this is actually the product requirement. If some high-frequency elements should instead be sampled, use a different explicit policy; the example is not a universal rule. Check that the frequency property reflects changes in state and that the screen reacts to them. Verify running/paused and normal/reduced-refresh combinations and unrelated elements.

## Example: duplicate derived state

A UI stores both `items` and `filteredItems`, then adds watchers and manual refreshes to compensate when items or filter change. If filtered items are a pure function of current items and filter, express that relationship as derived state (e.g. computed in Vue). This removes a source of divergence, rather than adding a watcher. If the result is server-paginated, asynchronous or an intentional snapshot, separate state may be legitimate; inspect the requirements first.

## Example: legitimate exception

A role-based rule may explicitly deny sensitive operations to an administrator in a regulated workflow. That exception is part of the domain, not necessarily a patch. Centralizing the authorization policy may prevent inconsistent application, but removing the exception or pretending all roles behave identically would change the requirements. Never trade security for aesthetic simplicity.

## Example: overengineering

Two branches in a single well-owned function do not justify a plugin architecture, class hierarchy or state machine by themselves. Prefer straightforward expressions of stable domain rules. The aim is to reduce the number of independent assumptions and places that need to change together, not to maximize reuse or minimize visible conditionals.

## Tests and explanation

Use a good causal explanation as the basis for a solution, then use regression tests, invariant/property-based tests, types, static analysis, and integration checks as appropriate to verify it. A passing test is evidence, not a complete proof. A convincing explanation is not evidence that its implementation is correct. Do not prohibit browser checks; use them to validate a proposed model rather than to iteratively fit patches to symptoms.
