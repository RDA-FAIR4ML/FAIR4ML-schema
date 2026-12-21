# Worked example for FAIR4ML 0.1.0

One trained model described with the FAIR4ML vocabulary, plus the converter and
validator used to produce and check it. Prepared in response to issue #14
(*Example annotated model card*), which also asked for a YAML-to-JSON-LD
converter.

    cards/     the model card, YAML, pinned to vocabulary version 0.1.0
    jsonld/    the same card converted to JSON-LD
    tools/     the converter and the validator

## The model

| Model | Kind | Source |
|---|---|---|
| ICU early-warning (hypotension, 4 h) | logistic regression | PhysioNet MIMIC-IV open-access demo |

Every value in the card comes from the originating project's machine-written
results file; none was entered by hand.

## Tools

`tools/yaml2jsonld.py` converts a YAML card to JSON-LD. It maps each key onto
its FAIR4ML, schema.org or codemeta term and reports any key it cannot place,
emitting it under a `local:` prefix rather than inventing an official-looking
term. It also reports keys that are present in the source but parse to null,
together with the comment text beside them.

    python examples/tools/yaml2jsonld.py examples/cards/icu_early_warning_model_card.yaml --report

`tools/validate_card.py` checks cards against the published vocabulary, read
from `release/0.1.0/fair4ml.jsonld` in this repository rather than a
hand-copied list, so it tracks whatever the group publishes.

    python examples/tools/validate_card.py --vocab release/0.1.0/fair4ml.jsonld examples/cards/*.yaml

Both need only PyYAML. The validator is plain Python for now; it could be
rewritten as SHACL shapes if the group prefers.
