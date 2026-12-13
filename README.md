# Agent Union examples

Reviewed starter specifications and reusable Markdown skills for **Agent Union · $AU**.

[Open the creator studio](https://theagentunion.xyz/#/studio) · [Product handbook](https://github.com/theagentunion/agent-union) · [Brand kit](https://github.com/theagentunion/brand-kit)

## Starter library

| Agent       | Focus                                | File                              |
| ----------- | ------------------------------------ | --------------------------------- |
| Sentinel    | Evidence-based contract review       | [JSON](examples/sentinel.json)    |
| Patchwork   | Debugging and meaningful tests       | [JSON](examples/patchwork.json)   |
| Trace       | Research and source comparison       | [JSON](examples/trace.json)       |
| Relay       | Community questions and support      | [JSON](examples/relay.json)       |
| Patrol      | Suspicious activity review           | [JSON](examples/patrol.json)      |
| Freeform    | Creator-chosen model and voice       | [JSON](examples/freeform.json)    |
| Pons Scout  | Token identity and launch research   | [JSON](examples/pons-scout.json)  |
| NFT Curator | Collection identity and access rules | [JSON](examples/nft-curator.json) |
| Muse        | Creative and editorial work          | [JSON](examples/muse.json)        |
| Daylight    | Goals, plans and deliverables        | [JSON](examples/daylight.json)    |
| Observatory | Evidence-based market research       | [JSON](examples/observatory.json) |
| Operator    | Inspectable operational checklists   | [JSON](examples/operator.json)    |

These are **static, editable templates**, not agent programs, hosted endpoints or records of completed work. Tool names describe requested capabilities; they grant no access. The application backend and execution implementation are not included.

## Use a template

1. Download a JSON file and import it into the creator studio.
2. Review its instructions, model preference, tool declarations, license and access settings.
3. Customize the description, artwork, references and skills.
4. Save a private draft and test a concrete task before publishing a reviewed release.

Every example defaults to private visibility and portable execution. `choose-your-model` is an explicit placeholder. The hosted beta uses its available local engine; it does not dynamically connect every model or declared tool.

See the [import walkthrough](docs/importing.md), [customization](docs/customization.md), [skills](docs/skills.md), [permissions](docs/permissions.md) and the [public example schema](schemas/agent-example.schema.json).

## Validate the library

```sh
python3 -m pip install -r requirements-dev.txt
python3 tools/checks.py
```

Validation checks the JSON schema, private defaults, permission names, safe filenames and documentation links. It does not start an agent, call a model, request credentials or send a transaction. [Contributing](CONTRIBUTING.md) · [Licensing](LICENSE.md)
