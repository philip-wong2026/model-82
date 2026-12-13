# Example: the AI that did the work cannot mark it done

This walkthrough runs the task-ticket tool on a fresh install and shows one rule: when a ticket was handed out for an independent review, the one who did the work cannot close it. Every command and every output below was run on 2026-12-14 on a Mac with Python 3.14.7 and copied without edits. It takes about a minute and changes nothing outside the folder you install to.

这份示例在一个全新安装的文件夹里跑任务单工具，演示一条规矩：已经派出去、要独立验收的任务单，干活的人自己不能点「完成」。下面每条命令和输出都是 2026-12-14 在苹果电脑上（Python 3.14.7）真跑的，原样抄录。大约一分钟，不会改动你安装文件夹以外的任何东西。

## Set up

Install into a throwaway folder (see the main README for the full install and the self-check):

```bash
python3 houserules/setup.py --target ~/orangehouse-demo --name Test --os mac --language en --always-on no --ai Claude --chat-channel none --modules work,personal --device "MacBook|daily" --sync-drive no --yes
cd ~/orangehouse-demo
```

## Step 1: create a ticket that needs an independent review

```bash
python3 .space/tasks.py new --title "Tidy the old drafts" --mode dispatch --project work
```

```json
{
  "ok": true,
  "created": true,
  "id": "W1214-1",
  "status": "todo",
  "triage": "dispatch",
  "independent_review": true,
  "next": "Dispatch requested: create a ticket, hand it out, independent review before done."
}
```

The ticket gets a short ID (`W1214-1`: project code, month and day, then the number of the day). Replace it with your own ID in the next steps.

## Step 2: the worker takes it, does it and hands it in

```bash
python3 .space/tasks.py claim W1214-1 --who claude
python3 .space/tasks.py start W1214-1 --who claude
python3 .space/tasks.py submit W1214-1 --who claude --evidence "Cleaned the drafts; list shows 2 files left in work/drafts"
```

The last command ends with `"status": "review"`. The ticket now waits for someone else.

## Step 3: the worker tries to close its own ticket

```bash
python3 .space/tasks.py done W1214-1 --who claude --evidence "Checked my own work, all good"
```

```json
{
  "ok": false,
  "error": "independent review required: 'claude' did the work and cannot mark it done; another person or AI must review"
}
```

The command exits with 1. The ticket stays in `review`. We also took a SHA-256 fingerprint of `.space/tasks/tasks.json` before and after this refusal: both start with `694fc3f8`, so the file did not change.

## Step 4: someone else checks and closes it

```bash
python3 .space/tasks.py done W1214-1 --who reviewer-window --evidence "Opened work/drafts in a separate window and counted 2 files"
```

```json
{
  "ok": true,
  "id": "W1214-1",
  "status": "done"
}
```

## What this shows, and what it does not

- **Shown:** the program refuses a `done` from the same name that did the work, on a ticket marked for independent review.
- **Not shown:** the check compares the names given in `--who`. It does not know who is really typing. An AI that put a different name after `--who` would not be stopped by this tool alone. Closing that gap is not covered here and has not been tested.
- **Not shown:** a ticket made with a different mode. Tickets that the triage step keeps in the current session are not marked for independent review, and the rule above applies only to tickets that are.
- **Not tested:** other AI tools, and Windows. This run is on a Mac, from the command line, with no AI in the loop; it shows the rule the AI runs into, not how any particular AI behaves.
- Unit tests for this rule are in `houserules/tests/test_tasks.py`.
