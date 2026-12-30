# Pascal Editor

Describe a space or start from a processed room scan. Claude can build an editable model, check dimensions and make targeted changes in your Pascal workspace. Open the resulting project in Pascal Editor to keep designing in 3D.

### Try a design workflow

| Skill | Ask Claude |
| --- | --- |
| Floor plan | “Draw a 4 by 6 metre studio with a bathroom in the northeast corner. Keep the south wall for windows.” |
| 3D building | “Create a two-storey house with a stair opening, a gable roof and a covered entrance.” |
| Renovation | “Compare two ways to open the kitchen to the dining room. Leave the model unchanged for now.” |
| Furniture layout | “Find a sofa that fits along the east wall and leaves a 90 cm route to the balcony.” |
| Design check | “Check the ground floor for overlapping objects and list the narrowest passages.” |
| Scan to model | “Open my latest processed kitchen scan and compare its door widths with my measurements.” |

### Connect your workspace

Add Pascal Editor in Claude, select **Connect**, sign in with a verified Pascal account and review the permissions for the workspace you choose. See the [setup guide](https://editor.pascal.app/docs/developers/claude). In Claude Code, install with

```text
/plugin install pascal-editor --marketplace pascalorg/claude-plugins
```

### How edits work

The connector sends requests and edits to editor.pascal.app. Claude can receive project geometry, scans, files and other workspace data you request. Access includes creating, changing, saving and deleting project content. Changes can appear in the editor while you work. Ask for a review only if you want suggestions before making edits. Some visual checks require an open editor tab. Server-rendered views may cost Pascal credits if you separately enable spending.

Review dimensions and assumptions on site before construction or purchasing. Model checks cannot certify structural safety, code compliance or survey accuracy. You can disconnect in Pascal under **Settings → Connected apps**.

[Pascal Group Inc.](https://pascal.app) · [Editor support](https://editor.pascal.app/contact) · [Privacy](https://editor.pascal.app/privacy) · [Terms](https://editor.pascal.app/terms)
