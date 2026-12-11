# Privacy Policy

**Unofficial Trailblazer Plugin**
Last updated: 11 December 2026

This plugin is an unofficial, community-made project by Tom ([CRMTom92](https://github.com/CRMTom92)). It is not created, endorsed or supported by Salesforce, Slack or Anthropic.

## Summary

The plugin does not collect, store or send any personal data to the author or to any third party. It has no servers, analytics or tracking.

## What the plugin is

The plugin is a set of written instructions (a "skill") that tells Claude how to carry out a task. It contains no MCP servers, hooks, background scripts or network calls of its own.

## What happens when you use it

When you ask Claude to flag messages, Claude uses Claude in Chrome to work in the Trailblazer Community Slack tab you already have open. During a run, Claude:

- reads the search results on the page (sender, channel names, message text) to summarise them for you before anything is flagged
- runs JavaScript in that tab to open each message's menu and submit Slack's "Flag message" form, using your own Slack session
- sends each flag, with the reason you chose, to the workspace's Content Admins through Slack's normal flagging feature

All of this happens in your browser, under your own Slack account. The author never receives any of it.

## Who handles your data

- **Anthropic** processes your conversation with Claude, including page content Claude reads, under [Anthropic's Privacy Policy](https://www.anthropic.com/legal/privacy).
- **Slack** processes your flags and your activity in the workspace under [Slack's Privacy Policy](https://slack.com/trust/privacy/privacy-policy) and the workspace's own rules.

The plugin does not change how either company handles data.

## Data the author receives

None, unless you choose to contact the author. If you open a GitHub issue or discussion, what you write is public and handled under [GitHub's Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). Please do not include usernames, message text, channel names or screenshots of Slack search results.

## Children

The plugin is not intended for people under 18.

## Changes

Changes to this policy will be published in this file, with the date above updated. The full history is in the repository's commit log.

## Contact

Open an issue or discussion at https://github.com/CRMTom92/unofficial-trailblazer-plugin.
