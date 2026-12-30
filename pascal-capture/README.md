# Pascal Capture

Turn a walkthrough into a report you can check against the original photos, measurements, voice notes and documents. Pascal Capture works with an existing project even if you haven’t made a 3D model.

### Try a field workflow

| Skill | Ask Claude |
| --- | --- |
| Site report | “Summarize Tuesday’s walkthrough by room. Put the photo or note beside each observation.” |
| Punch list | “What still needs work in the kitchen? Show who agreed to each fix and what would prove it’s done.” |
| Coverage check | “Before I leave, which rooms still need a wide shot or a measurement?” |
| Inspection summary | “Compare the two bathroom visits. Which original findings have follow-up evidence?” |
| Client update | “Draft a short progress email for the owner. Flag decisions we need from them.” |
| Evidence log | “Index this week’s door measurements and flag any conflicting readings.” |

### Connect your workspace

Add Pascal Capture in Claude, choose **Connect**, sign in with a verified Pascal account and select the workspace that holds your field records. See the [setup guide](https://editor.pascal.app/docs/capture/assistants). In Claude Code, install with

```text
/plugin install pascal-capture --marketplace pascalorg/claude-plugins
```

### What Claude can access

The read-only connector sends queries to editor.pascal.app and returns selected workspace content to Claude. This can include private photos, addresses, messages and transcripts. Ask for a specific job and visit to limit what you bring into the conversation. Reports stay in the conversation unless you share them. The connector can prepare an invitation link for your review. Only you can confirm sending it in Pascal.

A missing photo means the work is unconfirmed. Check the original records and site conditions before relying on a report. Revoke access in Pascal under **Settings → Connected apps**.

[Pascal Group Inc.](https://pascal.app) · [Capture support](https://editor.pascal.app/capture/support) · [Privacy](https://editor.pascal.app/privacy) · [Terms](https://editor.pascal.app/terms)
