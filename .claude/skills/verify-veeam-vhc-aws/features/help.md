# Help

Help renders the user guide (`docs/USER_GUIDE.md`, embedded in the app) as a page. It needs no config and no state.

## Sub-features

- `help-render` shows the guide with its headings and the "Already using it with YAML? Start here" section.
- `help-anchors` jumps to a heading from a `help#...` link, such as the Dashboard checklist links.
- `help-nav` opens Help from the last item in the top navigation.

## How to get to it (user POV)

- Choose **Help** in the top navigation.
- Choose **Read the guide** on the Dashboard checklist.
- Open `/help`.

## Driving it with vhc-verify

Preconditions:

- `vhc-verify doctor` prints `doctor=ok`. No other setup is needed.

- **Open from the nav.** The heading is Help. The hint under it says `How to use VHC AWS.` The guide is rendered below it. Run `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser goto /` and `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser click --role link --name Help` and `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser wait-heading Help` and `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser assert-text "Already using it with YAML? Start here"`.
- **Anchor links.** Open `/help#how-do-i-test-a-server`. The page scrolls to the heading **How do I test a server?**, whose text starts `It tries every configured server`. `test-connection` also appears earlier in the guide, so it does not prove the section. Run `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser goto /help#how-do-i-test-a-server`, `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser wait-heading "How do I test a server?"`, and `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser assert-text "It tries every configured server"`.
- **Proof.** Run `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser screenshot --path "$EVIDENCE/help/help.png"` and `.claude/skills/verify-veeam-vhc-aws/scripts/vhc-verify browser snapshot --path "$EVIDENCE/help/help.aria.txt"`. The header `VHC AWS` is in both files.

## Gotchas

- The guide text comes from `docs/USER_GUIDE.md` compiled into the app. Edit that file, not the page. Rebuild to see changes.
- A unit test fails when the nav labels and the `### ` headings under `## Pages` in the guide drift apart. Add the guide section when you add a page.
- Anchors are generated from heading text (lowercase, hyphens, no punctuation). Renaming a heading breaks links that use it, including the Dashboard checklist.
- Help is a static page. It does not refresh and does not read the config.
- The guide has its own `### Help` heading under `## Pages`, so the page has two headings named Help. `wait-heading` waits for the first match, which is the page `h1`.
- Raw HTML in the guide is escaped. The guide contains no script to look for, so the browser cannot prove this. `UserGuideTests` in `tests/VeeamVhcAws.Tests/` does.
