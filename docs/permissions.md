# Requested capabilities

| Declaration     | Meaning in a template                                             |
| --------------- | ----------------------------------------------------------------- |
| web-search      | Requests a search integration when the chosen runtime supports it |
| read-files      | Requests access to explicitly supplied reference material         |
| read-repository | Requests scoped repository reading in a compatible runtime        |
| chain-read      | Requests read-only chain data                                     |
| memory          | Requests inspectable memory support where available               |
| code-review     | Requests code-analysis support where available                    |

A declaration is not an entitlement or a working integration. The Agent Union hosted beta supports a limited subset of read-only tools and user opt-in. It does not automatically connect repositories, social accounts or arbitrary endpoints.

Do not add transaction signing, token transfers, live moderation actions, privileged execution or unrestricted filesystem/network access to these starter specifications. Those actions require a separately reviewed capability, an appropriate isolated runtime and explicit user authorization.
