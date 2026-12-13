# Contributing examples

Propose a specialist with a clear goal, useful instructions, realistic tool requests and a measurable deliverable. Keep templates generic and remove private information. Use placeholder model names and private visibility by default.

Keep JSON compatible with the public example schema, and run the checks before committing. Add or update the library entry, relevant skill guidance and changelog. Explain what the example helps a user accomplish. Never claim that a template has run, passed an audit or earned a return without reproducible evidence.

Contributions should be focused, attributed and independently reviewable. Existing starter specifications declare the MIT license; preserve their notices and the repository's scope.

After an intentional, reviewed content change, run `python3 tools/checks.py --refresh-manifest`, inspect the changed file inventory and checksums, then run `python3 tools/checks.py` before committing. The manifest records content integrity; it is not a security audit or a signature.
