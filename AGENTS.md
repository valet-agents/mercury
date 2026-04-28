This folder contains the source for a Skilled Agent originally built for the Valet runtime. Changes should follow the Skilled Agent open standard.

## Setup

### Connectors

- **mercury**: The Mercury CLI. The agent runs read-only subcommands (`accounts list`, `transactions list`, `cards list`, etc.) to answer questions about the connected Mercury workspace. The connector is the catalog entry; it installs the CLI on first run inside the sandbox.

### Channels

- **slack** (slack): Receives Slack events when a user @mentions the agent's bot (`@mercury`). The agent answers the question by running the Mercury CLI and replies in the originating thread via the auto-injected outbound Slack connector.

### Secrets

- **MERCURY_API_KEY**: A Mercury API token scoped to the workspace you want the agent to read. Must be a read-only token — generated at https://app.mercury.com/settings/tokens. The token format is `secret-token:mercury_...`. Set at the org level so it can be reused by other Mercury-powered agents.

### External Setup

1. Generate a read-only Mercury API token at https://app.mercury.com/settings/tokens. Choose the workspace and restrict permissions to read-only.
2. Store it at the org level: `valet secrets set MERCURY_API_KEY=secret-token:mercury_... --org <org>`.
3. Add the mercury catalog connector to the org: `valet connectors create mercury --org <org>`.
4. Ensure the org has an active Slack channel connected to your workspace: `valet channels create slack --org <org>` (one-time OAuth per workspace).
5. Create the agent from this directory and attach both: `valet agents create mercury --org <org> --attach-connector mercury`, then `valet channels attach slack --agent mercury --bot-name mercury`.
6. Invite `@mercury` to a Slack channel and @mention it with a question.
