# Lighthouse WSL Fix using Google Chrome Stable

If Lighthouse fails inside Windows Subsystem for Linux (WSL) because Chrome does not launch correctly, this guide shows the simplest working fix: point Lighthouse to `Google Chrome Stable` with `CHROME_PATH` and run it with compatible headless flags.

This is especially useful when Lighthouse throws browser launcher errors such as `ECONNREFUSED 127.0.0.1` or when it cannot detect a usable Chrome binary automatically.

## Problem

Lighthouse often works out of the box on a regular Linux machine, but WSL can behave differently. In some WSL setups, Lighthouse cannot launch Chrome automatically, cannot detect the right browser binary, or starts Chrome in a way that immediately fails.

The most reliable fix is to manually tell Lighthouse which browser to use:

```bash
export CHROME_PATH=/usr/bin/google-chrome-stable
```

Then run Lighthouse with headless flags that are usually more stable in WSL:

```bash
lighthouse https://example.com --chrome-flags="--headless --no-sandbox --disable-gpu"
```

## Symptoms

Common signs of this problem include:

- Lighthouse prints an error similar to:

```bash
LH:ChromeLauncher:error connect ECONNREFUSED 127.0.0.1:XXXXX
```

- Lighthouse starts but never opens Chrome successfully.
- Lighthouse cannot find a browser even though Chrome is installed.
- Chromium is missing, incompatible, or detected incorrectly.
- The command fails before generating the HTML or JSON report.

## Solution

Follow these steps in WSL.

### 1. Check whether `CHROME_PATH` is already defined

```bash
echo "$CHROME_PATH"
ls -l "$CHROME_PATH"
```

If everything is already configured correctly, you should see a value similar to:

```bash
/usr/bin/google-chrome-stable
lrwxrwxrwx 1 root root ... /usr/bin/google-chrome-stable -> /opt/google/chrome/google-chrome
```

If the variable is empty, missing, or points to the wrong binary, continue with the next step.

### 2. Set `CHROME_PATH` manually to Google Chrome Stable

```bash
export CHROME_PATH=/usr/bin/google-chrome-stable
```

This tells Lighthouse to stop guessing and use the known stable Chrome binary directly.

### 3. Confirm that the Chrome binary exists

```bash
echo "$CHROME_PATH"
ls -l "$CHROME_PATH"
```

Expected result:

```bash
/usr/bin/google-chrome-stable
lrwxrwxrwx 1 root root ... /usr/bin/google-chrome-stable -> /opt/google/chrome/google-chrome
```

If the file does not exist, Lighthouse cannot use that path and you will need to install Google Chrome Stable or correct the path on your system.

### 4. Run Lighthouse with WSL-friendly Chrome flags

```bash
lighthouse https://example.com --chrome-flags="--headless --no-sandbox --disable-gpu"
```

This is the main fix. In many WSL environments, the following combination is the working solution:

```bash
export CHROME_PATH=/usr/bin/google-chrome-stable
lighthouse https://example.com --chrome-flags="--headless --no-sandbox --disable-gpu"
```

### Why this works

Lighthouse depends on launching a Chrome-compatible browser. In WSL, automatic browser detection can fail or pick a browser that does not launch properly. Setting `CHROME_PATH` removes that ambiguity.

The flags also help:

- `--headless` runs Chrome without a visible UI.
- `--no-sandbox` is often required in restricted or container-like environments.
- `--disable-gpu` avoids GPU-related issues that are unnecessary for headless audits.

## Verification

After applying the fix, verify that Lighthouse is really working and not just failing silently.

### Basic validation

Run:

```bash
echo "$CHROME_PATH"
ls -l "$CHROME_PATH"
which lighthouse
lighthouse https://example.com --chrome-flags="--headless --no-sandbox --disable-gpu"
```

### Expected result

The fix is confirmed when:

- Lighthouse runs without the Chrome launcher connection error.
- The audit completes successfully.
- Lighthouse generates its normal output, such as an HTML report, JSON report, or full terminal result.
- WSL uses `Google Chrome Stable` as the browser for the audit.

## Permanent fix

If the temporary `export` command solves the issue, make it persistent so you do not have to set it again in every shell session.

Add this line to the end of your `~/.bashrc`:

```bash
export CHROME_PATH=/usr/bin/google-chrome-stable
```

Reload your shell:

```bash
source ~/.bashrc
```

Then verify:

```bash
echo "$CHROME_PATH"
```

## Troubleshooting

If the fix still does not work, check the following:

- `CHROME_PATH` is empty.
Set it again with:

```bash
export CHROME_PATH=/usr/bin/google-chrome-stable
```

- The file does not exist at `/usr/bin/google-chrome-stable`.
Your Chrome installation may be missing or installed in a different location. Confirm the correct binary path before retrying.

- Lighthouse still shows `ECONNREFUSED 127.0.0.1`.
This usually means Chrome did not start correctly, even if Lighthouse itself is installed correctly.

- You are relying on Chromium instead of Google Chrome Stable.
In WSL, Chromium is not always the most reliable choice for Lighthouse launcher issues.

- You changed the variable only in one terminal tab.
If you open a new shell session, the variable may be gone unless you added it to `~/.bashrc`.

- The audit still fails with custom project scripts.
Test Lighthouse directly against a real URL first. If the direct command works, the problem may be in the wrapper script rather than Lighthouse itself.

## Keywords

Lighthouse WSL fix, Lighthouse Chrome launcher error, `ECONNREFUSED 127.0.0.1` Lighthouse, `CHROME_PATH` WSL, Google Chrome Stable WSL, Lighthouse headless flags, Windows Subsystem for Linux Lighthouse fix.
