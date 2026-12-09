# Quire runbook

Munder Difflin is an Electron desktop app that runs a team of real CLI coding agents as an office you can watch, starting from an onboarding wizard and then an office floor led by Michael, the orchestrator.

## Environments and access

### Desktop app started by Quire (local and CI)

- How to reach it: no URL. The `app` service in `.quire/target.yaml` (`reach: cdp`) is started by Quire with `--remote-debugging-port="$PORT"` and stopped when the Run ends. Never open it by URL, and never use an operator's own running install or its data.
- State: the service sets `MD_USER_DATA` under the Run's private `${dir}`, so every Run starts on a fresh profile at the onboarding wizard. If the window shows a different state than the request expects, report the check `blocked` with what is shown rather than resetting anything.
- Sign-in: the app has no account of its own. Agent engines are CLIs on `PATH`: locally the operator's signed-in CLIs, in CI Claude Code as installed by `.quire/setup` and signed in only when the `CLAUDE_CODE_OAUTH_TOKEN` secret is set. A check that needs a signed-out engine's reply is `blocked`.
- Disposable state Quire may change: the fresh `MD_USER_DATA`, the harness home `/tmp/md-harness`, and a scratch git repository at `/tmp/md-sample` (create it if absent) for agent work. Nothing else outside the app's own state.
- If the app does not come up, report `blocked` with the end of the service log instead of starting it yourself by another route.

## Verification paths

### Onboarding to the office floor

- Entry point: fresh profile, onboarding wizard. Choose the technical audience, continue past welcome, type `/tmp/md-harness` as the harness home (a typed path, not the folder picker), keep the installed engine as Michael's engine on the orchestrator step, skip adding a repo, and on the permissions step turn **Share anonymous usage stats** off before finishing.
- Success signal: Finish completes without an error and the office floor appears (Michael and the desks). A screenshot showing the floor is the decisive evidence.

### Triage a reported issue

- Preconditions: fresh profile; complete onboarding first, unless the report is about onboarding itself, then reproduce from the office floor or the relevant panel. Use typed path fields for any folder the flow needs.
- Success signal: the screen or control the report describes is reached, and the failure is captured at the moment it happens. If the report is too vague to follow, name the missing detail instead of guessing steps. A report that proposes a patch is still a report: check the behaviour it describes, not the patch.

### Verify a pull-request change

- Entry point: read the diff (`git diff <base>...HEAD`) and decide what a person using the app would notice; verify that behaviour in the running app, including a nearby case the change did not touch.
- Success signal: the claimed behaviour appears on this build in a screenshot or recording. If the change touches nothing a person can see, say so plainly and check only that the app starts and the office floor loads.
- In CI this is throwaway-runner state, so set up what the change needs (fixtures, files, a skill installed under `~/.claude/skills`) and say in the handoff what was set up.

### Sending work to an agent

- Safe actions: send Michael or a hired agent a short message whose work stays inside `/tmp/md-sample`, then confirm the effect on disk there (for example the file the agent was asked to write), not only the terminal.
- Success signal: a visible reply from the agent plus the expected file change in the scratch repository.

## Trusted checks

- `npm run typecheck` — when a change touches TypeScript, proves the node and web projects compile; it does not prove the behaviour works in the app.
- `npm run test:focused` (`node --test test/*.test.cjs`) — when the touched area has focused tests, proves those tests pass; it does not prove the user-visible claim.

## Project-specific exceptions

- Native folder pickers and other OS dialogs (for example the pick buttons behind folder fields) cannot be driven over CDP: use the typed path fields where they exist, otherwise report the check `blocked`.
- Agent terminals render in xterm on a canvas, so terminal text is not in the accessibility snapshot: read replies from screenshots of the terminal panel, and confirm results from files on disk.
- Features that need an external account, a payment, or a service login are out of reach unless the request names a test account for them; report those checks `blocked`.
