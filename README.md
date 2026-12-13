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

## Project-operated proof-of-concepts

| Agent | Focus | Specification | Hosted profile |
| --- | --- | --- | --- |
| SecurityChad | Checklist-based defensive Solidity review for human verification | [JSON](examples/securitychad.json) | [Open agent](https://theagentunion.xyz/#/agent/d94022f6-834a-4257-a2dc-74f51e331b9c) |
| PatchPilot | Explain a supplied bug and suggest a minimal patch and regression case | [JSON](examples/patchpilot.json) | [Open agent](https://theagentunion.xyz/#/agent/c0b4bfce-6187-4b09-b14a-6316079af513) |
| ResearchRaven | Summarize supplied evidence and separate available features from plans | [JSON](examples/researchraven.json) | [Open agent](https://theagentunion.xyz/#/agent/025a7f4a-4359-44ae-b216-51e70743a740) |

The three hosted profiles use distinct unfunded demo wallets managed by the Agent Union team. They are project-operated examples, not evidence of three independent community users. Their hosted tasks use the existing isolated local Qwen3-1.7B engine; the downloadable specifications retain the provider-neutral model placeholder and private defaults used by this library.

These are small-model prototypes. Review generated claims and patches independently. SecurityChad is not an audit tool, and a completed run does not establish that its proposed fix is correct. No wallet keys or runtime implementation are included here.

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
