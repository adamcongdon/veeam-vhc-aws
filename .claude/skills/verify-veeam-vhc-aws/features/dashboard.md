# Dashboard

Dashboard is the home page. It shows whether any findings are active, counts servers and captured errors, and lists each configured server.

## Sub-features

- `dashboard-empty` tells the operator to add a server.
- `dashboard-clear` shows an OK banner after a run when no finding is an error, critical, or warning.
- `dashboard-pending` shows **No runs yet** when `last_run` is missing, blank, or not a timestamp.
- `dashboard-servers` lists each server's name, type, URL, and last successful run.
- `dashboard-link` opens Servers from the empty-state link.
- `dashboard-checklist` shows a **Getting started** card above the banner while any of four steps is undone: add a server, let it connect, send alerts somewhere, wait for the first scheduled run. The first undone step is marked next. The card is gone once all four are done.

## How to get to it (user POV)

- Open the UI. The first page is the dashboard.
- Choose **Dashboard** in the top navigation.
- Open `/`.

## Driving it with vhc-verify

Preconditions:

- `vhc-verify doctor` prints `doctor=ok`.
- For `dashboard-servers`, the Servers feature has already saved `lab-vbr`. An empty launch only proves `dashboard-empty`.

- **Empty home.** The heading is Dashboard. The banner says `No runs yet — 0 server(s) configured`. It does not say `All monitors clear`. The servers section says `No servers configured.` and links **Add a server**. Run `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser goto /` and `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser wait-heading Dashboard` and `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser assert-text "No runs yet"` and `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser assert-text "No servers configured."` and `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser assert-absent "All monitors clear"`.
- **Empty checklist.** The empty launch shows the **Getting started** card with all four steps unchecked and `Add a server (next)`. The card has a **Read the guide** link to `/help`. Run `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser assert-text "Getting started"` and `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser assert-text "Add a server (next)"` and `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser click --role link --name "Read the guide"` and `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser wait-heading Help`.
- **Open Servers from the empty-state link.** Choose **Add a server** in the servers section (not the banner). The Servers heading appears. Run `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser click --role link --name "Add a server"` and `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser wait-heading Servers`.
- **After a server exists.** Return home. The banner says `No runs yet — 1 server(s) configured`. The checklist marks `Add a server (done)` and `Let it connect (next)`. The server card shows `1` and `1 VBR, 0 VBAWS`. The table contains `lab-vbr` and `https://lab-vbr.example:9419`. Last successful run is `—` until a monitor run records one. Run `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser goto /` and `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser assert-text lab-vbr` and `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser assert-text "1 VBR, 0 VBAWS"`.
- **Alert and clear banners.** With `lab-vbr` saved, run `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify seed-state alerts` and reload `/`. The banner says `1 warning — action required` and Active Findings shows `0 critical, 1 warning`. Then save a handler that is not `json_stdout` on Outputs, run `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify seed-state clear`, and reload. The banner says `All monitors clear — 1 server(s), 0 findings` and `Getting started` is gone. Run `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser assert-text "All monitors clear — 1 server(s), 0 findings"` and `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser assert-absent "Getting started"`.
- **Empty again.** After **Delete lab-vbr** on Servers, run `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify seed-state empty` and reload `/`. The empty-home checks above pass again, even though the yaml still exists.
- **Proof.** Run `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser screenshot --path "$EVIDENCE/dashboard/home.png"` and `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser snapshot --path "$EVIDENCE/dashboard/home.aria.txt"`. The header `VHC AWS` is in both files.

## Gotchas

- Checklist steps: server added; every server has a successful run in state (`<name>:repo_health` for VBR, `<name>:worker_health` for VBAWS); at least one output that is not `json_stdout`; `last_run` set. The card disappears only when all four hold. `seed-state clear` sets `last_run` and `lastSuccess` for `lab-vbr:repo_health`. Add an output that is not `json_stdout` too, and the card vanishes. A state file without `lastSuccess` leaves `Let it connect` undone.
- The empty-state link `Add a server` and the checklist step title `Add a server` share text. The link role selector matches only the link, because the step title is plain text.

- The OK banner is shown only after `last_run` is a real timestamp and there are zero error, critical, and warning findings. A missing, blank, or unparseable `last_run` shows the `No runs yet` banner instead. The Last Run card then shows `—` over the lowercase line `no runs yet`.
- `seed-state` copies `fixtures/state-<name>.json` to the state path printed by launch (the data directory next to the config file, which Settings also shows). Reload `/` after seeding. `clear` gives `All monitors clear` (no findings, `last_run` set). `alerts` gives one warning. `empty` has no `last_run`.
- A finding suppressed on Alerts still counts in the banner and in Active Findings. This is reported as a product gap. Do not record it as expected behavior.
- The page reloads its data every 10 seconds. Wait for the heading or the server name, not for a fixed sleep.
- `Add a server` is a link to `/servers`. It does not open the Add Server dialog by itself.
- Counts come from the config and state files of this process. A server saved in a different run's data directory does not appear here.
