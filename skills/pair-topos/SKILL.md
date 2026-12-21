---
name: pair-topos
description: Link an existing local-only TOPOS node to a Dialogues account. Use when someone asks to pair their running TOPOS or get the code to connect it.
---

# Pair an existing TOPOS

Work on the computer that runs the user's TOPOS. Pairing keeps its node ID and existing data. It does not require a developer key or permission to read sources.

1. Run `topos-node status --json` on that computer. If the CLI is installed outside PATH, use the installed executable for both commands. Continue when `node.running` is true, `mode` is `local`, `paired` is false and `topos_id` is present. Keep that ID for comparison. If the node is stopped, help the owner start their existing installation and check again. If it is already paired, report its connection status and stop.

2. Run the following in a terminal the owner can see. Leave it running while you guide them through the browser step. If your shell tool hides output until exit, open a visible Terminal on their computer or give them the one command to run there.

   ```sh
   topos-node pair --wait
   ```

3. The terminal displays a web address and an eight-character code. Give the owner a clickable link to the address it prints. Ask them to sign in to the intended Dialogues account, enter the code **from that terminal**, review the computer and approve. Keep the code on the owner's screen. If either screen says it will **create a new TOPOS**, stop before approval and recheck the running node. Do not use `--fresh`. If the code expires, use the current code in the terminal or rerun the command once the prior attempt has ended. Stop if the owner denies the request.

4. When the terminal reports approval, ask the owner to confirm the masked account. If it is wrong, stop before restarting. If a restart is needed, explain the brief interruption and use the existing supervisor with the owner's agreement. For a TOPOS login service, the released CLI recommends `topos-node service install` to restart it. For Topos.app, quit and reopen the app. For a foreground node, restart it the same way it was running.

5. Check `topos-node status --json` again. Report success when the original `topos_id` is running, `mode` is `account`, `paired` is true and `control_plane` is `connected`. If reconnecting takes time, recheck status before reporting what is still pending. An approved browser page alone does not verify the connection.
