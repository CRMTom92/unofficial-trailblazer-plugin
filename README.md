# Unofficial Trailblazer Slack Bulk Flag

> Unofficial, community-made Claude plugin. Not created, endorsed or supported by Salesforce or Slack.

Flags every message in an open search in the Trailblazer Community Slack (trailblazers.enterprise.slack.com) to Content Admins, with a reason you choose (default: Promotional Content). Useful for clearing out a spammer's posts.

## Install

In Claude Code (2.1.275 or later):

```
/plugin install unofficial-trailblazer-slack-bulk-flag --marketplace CRMTom92/unofficial-trailblazer-slack-bulk-flag
```

Or in two steps:

```
/plugin marketplace add CRMTom92/unofficial-trailblazer-slack-bulk-flag
/plugin install unofficial-trailblazer-slack-bulk-flag@unofficial-trailblazer-slack-bulk-flag
```

In the Claude app, download the `.plugin` file from the [Releases](https://github.com/CRMTom92/unofficial-trailblazer-slack-bulk-flag/releases) page and install it from there.

## Requirements
- Claude in Chrome, with a search open on trailblazers.enterprise.slack.com.
- You must be a member of the channels the messages are in.

## How to use
1. In Slack, search for the posts you want to report, e.g. `from:@Name keyword`.
2. Ask Claude to flag all the results, or run `/unofficial-trailblazer-slack-bulk-flag`.
3. Claude checks you're in the Trailblazer Community workspace, summarises the results and asks you to confirm before flagging anything.
4. It flags each message, one page at a time, and checks Slack's confirmation for each.
5. It reports how many were flagged, how many failed, and any it skipped. Messages in archived channels can't be flagged, so those need a workspace admin.

Other Slack workspaces may use different layouts, so the skill asks before running anywhere else. Slack's interface changes over time, so if flagging stops working, please open an issue.

## Use responsibly
Only flag content that breaks the community's rules. Flags go to the workspace's Content Admins, who make the final call.

## Feedback and issues

- **Something broke?** Open a [bug report](https://github.com/CRMTom92/unofficial-trailblazer-slack-bulk-flag/issues/new?template=bug_report.yml). Slack changes its layout from time to time, so failures usually mean the skill needs updating.
- **Have an idea?** Open an [idea or improvement](https://github.com/CRMTom92/unofficial-trailblazer-slack-bulk-flag/issues/new?template=idea.yml) issue.
- **Questions or general feedback?** Use [Discussions](https://github.com/CRMTom92/unofficial-trailblazer-slack-bulk-flag/discussions).

**Issues are public.** Don't include spammers' usernames, message text, channel names or screenshots of search results. The result counts Claude reports and the step that failed are enough.

## Updates

See [CHANGELOG.md](CHANGELOG.md) for what changed in each version. Claude Code users get new versions by updating the plugin. Claude app users can download the latest `.plugin` file from [Releases](https://github.com/CRMTom92/unofficial-trailblazer-slack-bulk-flag/releases).

## Licence
MIT. See [LICENSE](LICENSE).
