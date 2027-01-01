# VerusMiner for Apple Silicon

An independent Verus (VRSC) CPU miner for Apple Silicon Macs running macOS 12 or later.

**[Download v1.5.0 Share Kit (ZIP)](https://github.com/dudezmobi-grp/VerusMiner-Apple-Silicon-Downloads/releases/download/v1.5.0/VerusMiner-v1.5.0-Share-Kit.zip)** · [Quick Start (PDF)](https://github.com/dudezmobi-grp/VerusMiner-Apple-Silicon-Downloads/releases/download/v1.5.0/VerusMiner-v1.5.0-Quick-Start.pdf) · [Release notes and checksums](https://github.com/dudezmobi-grp/VerusMiner-Apple-Silicon-Downloads/releases/tag/v1.5.0)

The Share Kit contains the guide and a second ZIP with the executable, launcher, source code, tests and GPL license. GitHub’s automatic source archives contain only this downloads repository.

## Get started

1. Save the Share Kit in Downloads. Run the command below in Terminal and compare the result with the SHA-256 shown here. Stop if it differs.
2. Extract the kit. Follow the PDF to verify the inner ZIP, then extract it and open `Start.command`. If upgrading, stop your old miner first and copy only your own `config.json` into the new folder if needed.
3. Choose **1** for a short offline benchmark or **4** to tune the batch size for your Mac and thread count. Tuning takes about 72 seconds and saves the result automatically. Both tests stay offline.
4. Choose **2** for first-time setup or **3** to use saved settings. Press Return at the pool and thread prompts for LuckPool Asia-Pacific and half the logical processors. Enter only your public VRSC receiving address, optionally followed by `.Mac01`. Never enter a seed phrase, wallet password or private key.
5. Check your address and pool, then review the **2% developer fee**. Mining starts only if you agree. Press **Control-C** to stop.

```sh
shasum -a 256 ~/Downloads/VerusMiner-v1.5.0-Share-Kit.zip
```

**Share Kit SHA-256**
```text
71eb82a7bdbb9ecbfa631e67fbfc5b0b434100adc47021288331e7263e7396ee
```

## Vipor and VerusHash 2.3

Open `Start.command`, select **2** for setup, then type **vipor** or select **4** at the pool prompt for [Vipor Singapore](https://vipor.net/connect/verus) (`sg.vipor.net:5040`). Option 4 on the main menu runs the offline tuner.

The miner reports `VerusMiner for Apple Silicon/1.5.0` and requires **VerusHash 2.3 on every live connection**. Older work stops the affected connection. The fee schedule is unchanged. Version 2.2 is available only in offline tests.

Use your own public VRSC receiving address with a distinct worker suffix for each rig, such as `.Mac01`. Upgrade every miner and proxy sharing the wallet and worker to VerusHash 2.3. If Vipor still refuses authorization, check `./verusminer --version` and contact the pool operator with the agent and error text. Keep login details private.

Read the reason alongside error 20. A version refusal stops the connection. An ordinary low-difficulty rejection allows mining to continue. See page 5 of the Quick Start PDF. This release passed simulated pool tests. Live Vipor acceptance and payouts remain unverified.

## Live controls

Type a command in the mining window and press Return. Changes apply to this session only.

| Command | Action |
| --- | --- |
| `+` or `-` | Add or remove a CPU worker |
| `t 5` | Use five CPU threads |
| `l 96` | Try 96 lanes per thread using a lowercase L |
| `s` | Show speed, active threads, lane width and timer |
| `q` | Stop and save active mining time |

## If macOS says “verusminer” Not Opened

If the alert says Apple could not verify `verusminer` or `Start.command`, click **Done**. This release has not been notarized by Apple. Continue only if you trust the source and verified both ZIP checksums. **Stop if macOS reports malware, damage or that the app will harm your Mac.**

1. Open the **Apple menu → System Settings → Privacy & Security**.
2. Scroll down to **Security**. Find the blocked file and click **Open Anyway**. If you see **Open** first, click it, then **Open Anyway**.
3. Confirm with **Open** if prompted. Use Touch ID or your Mac login password only in the macOS authentication window.
4. If the miner menu does not appear, double-click `Start.command` again.

The button is available for about an hour after you try to open the file. If it is missing, try opening the file again and return to **Privacy & Security**. See [Apple’s guide to opening apps safely](https://support.apple.com/en-us/102445).

## Cryptocurrency mining notice and disclaimer

The **2% developer fee** allocates 72 seconds of each active mining hour to the developer. The other 58 minutes 48 seconds use your configured pool and address. The timer resumes after restarts. The miner never withdraws funds from your wallet.

Only use a Mac you own or have permission to use. Mining consumes electricity, generates heat and can slow other apps. You are responsible for monitoring temperatures and energy costs. Use fewer threads or stop if needed. Pool traffic uses unencrypted TCP, so use a trusted network.

VerusMiner for Apple Silicon is independently developed. It is not affiliated with, endorsed by, sponsored by, or authorized by Verus or the Verus Foundation.
