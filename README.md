# Neurons plugin for Claude

Brings Neurons into Claude Code, Cowork and Claude chat:

- **Neurons MCP server** (`.mcp.json`): the person's own analyses, through the Neurons server
  (`https://mcp.neuronsinc.com/mcp`).
- **`analysing-an-asset` skill**: analyse a local image or video: upload it without passing it
  through the conversation, wait for the batch, show and fix the setup Neurons chose (objectives and AOIs), fetch results.
- **`reading-neurons-results` skill**: how to read and compare Neurons scores and turn them into
  creative recommendations. Its rules follow Neurons Lens (the results chat in the hub), and its
  metric definitions come from the Neurons app.
- **`building-neurons-reports` skill**: how to turn results into a report, page or deck where every
  key finding has its heatmap, fog map or AOI image with a caption, benchmark bars and ranked
  recommendations.
- **`building-campaign-audits` skill**: judge a campaign or any large set of assets as a whole, as
  the hub's Campaign Insights does: choose the assets, quick NIS statistics, an audit started only
  after the person confirms, and a layout with the mean NIS, the NIS distribution, band counts and
  one card per power.

## Install

Neurons is listed in the Claude directory. In Claude, open **Settings → Connectors** (or the plugin
directory in Claude Code) and install **Neurons**. You need a Neurons account with the connector
enabled for your company.

## Which server it connects to

The plugin connects to the Neurons server, `https://mcp.neuronsinc.com/mcp`, which asks you to
sign in with your Neurons account:

- **Claude Code:** the first time a tool is used, or from `/mcp`.
- **Claude Desktop, Cowork and claude.ai:** on the plugin's **Connectors** tab, with **Connect**.
  Installing the plugin doesn't start sign-in on its own.

## What the server's tools can change

Most of the server's tools only read: they find assets and return results. The tools below change
something in your Neurons account. None of them sends messages, publishes anything outside Neurons
or takes payments, and none changes anyone's permissions.

- **Delete:** `delete_folder` permanently deletes one of your folders, with every subfolder and every
  asset in it. It first answers what would be deleted and deletes only after you confirm.
- **Upload (send files to Neurons):** `create_upload`, `upload_files`, `upload_image_data`,
  `upload_video_data` and `upload_video_data_part` send images and videos you choose to Neurons,
  into the `MCP` folder of your private workspace.
- **Start work in Neurons:** `start_analysis` starts the analysis of an uploaded asset, and
  `start_campaign_audit` starts a campaign audit, which shows in the Neurons hub. The audit starts
  only after you confirm the assets.
- **Organise, which can change who sees an asset:** `create_folder`, `rename_folder`, `move_folder`
  and `move_assets` create, rename and move your folders and assets. Moving them between workspaces
  changes who can see them: everyone in the company sees a company workspace, only you see your
  private one, and a folder created in a company workspace is visible to the company.
- **Change an analysis's setup:** `set_objectives`, `fix_setup`, `aoi_editor_save` and
  `aoi_editor_video_change` change the objectives and areas of interest an analysis is scored
  against, which changes its Neurons Impact Score.
- **Save your choices:** `set_persona` saves your role (Creative, Marketing or Insights) to your
  Neurons hub profile, and `asset_picker_save` saves the assets you picked in the asset picker.

## Uploads and downloads

The plugin has no local helper. To analyse local files (images, videos and GIF files, up to 25 at once), Claude fills the links
`create_upload` hands out into the commands written out in the skills, so the files go from your machine straight to Neurons, into the `MCP`
folder of your private workspace in the company you choose. Heatmaps for reports
are downloaded the same way. This needs a shell (Claude Code, the desktop Code tab or Cowork). In chat,
the in-chat uploader takes images (JPEG, PNG and WebP); videos and GIF files need a shell.

Cowork and claude.ai run those commands in a sandbox that only reaches the domains your organization
allows (claude.ai **Settings → Capabilities**; an admin sets it on Team and Enterprise). Allow:

| Domain | For |
| --- | --- |
| `mcp.neuronsinc.com` (or the server you connect to) | uploading images and videos, downloading originals, heatmaps and fog maps for reports |

Without them, uploads fail and reports go out without heatmaps. The tools name the host to allow when
a command is blocked.

## Layout

```
.
├── .claude-plugin/plugin.json   Claude manifest
├── .mcp.json                    Claude server config
├── plugin.json                  ChatGPT and Codex manifest
├── mcp.json                     ChatGPT and Codex server config
├── assets/                      ChatGPT and Codex logo
├── LICENSE
└── skills/
    ├── analysing-an-asset/SKILL.md
    ├── building-campaign-audits/
    │   ├── SKILL.md
    │   └── references/nis-histogram.md
    ├── building-neurons-reports/
    │   ├── SKILL.md
    │   └── references/report-skeleton.md
    └── reading-neurons-results/
        ├── SKILL.md
        └── references/{metrics,objectives}.md
```

## Source and licence

This plugin is published from Neurons' own repository after each production release; changes made
here directly are overwritten. Licensed under the MIT licence (see `LICENSE`).
