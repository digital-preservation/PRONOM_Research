# Story Loom Screenplay Project

| Field | Observed value |
| --- | --- |
| Extension | `.storyloom` |
| Format version | Schema 1. Observed in projects saved by Story Loom 0.1.3 and 0.1.4. |
| Producer | Hannes Software, [Story Loom](https://hannes-software.com/story-loom/) |
| Description | An editable screenplay document with ordered script blocks, a cast roster and rehearsal settings. |
| Encoding | UTF-8 text containing a JSON object. The underlying JSON format is [fmt/817](https://pronom.nationalarchives.gov.uk/fmt/817). |
| Media type | No format-specific media type is claimed in this submission. |

## Identification notes

The sampled writers emit an integer `schema_version` of `1`. The `blocks` array preserves screenplay order. Its entries have an `id` and a `content` object with a `type` tag. In the example, `Dialogue` blocks refer to cast members through `content.speaker`. The keys of the top-level `scene_meta` object are identifiers of scene-heading blocks. `narration` holds table-read settings.

A brace, a UUID or a field named `schema_version` is insufficient to distinguish this format from other JSON. A structural check can examine the collection of fields and their references. No fixed-offset binary signature is proposed.

## Specimen

The producer's [format notes](https://github.com/hannes-wan/story-loom-official/blob/b310194c9ca59a3fab15030ebba006279370eca5/examples/project-format/README.md) include a [native project file](https://raw.githubusercontent.com/hannes-wan/story-loom-official/b310194c9ca59a3fab15030ebba006279370eca5/examples/project-format/the-last-letter.storyloom) saved and reopened by Story Loom 0.1.4. This specimen is 5,740 bytes and contains 18 blocks, three cast members and two scenes. Its SHA-256 is `053ed430dd74e8424ca67747f6d2d91bfa7e86379dd384d4970e7c446d8a2571`. The project is hosted by the producer under its existing repository notice.
