# Finance Dashboard Build Diary

> It only keeps the books. It doesn't judge. The numbers are yours — and so is the judgment.
> Facts current as of 2026-11-27.

## What this space is for

The one place bills get imported. Alipay / WeChat bill CSVs are parsed locally on the machine, deduplicated by transaction number, and written into the ledger. The ledger holds around 3,000 rows (sample data).

That's all it does — but behind that "simple" are two very hard lines.

## Two hard lines

### 1. Parsed locally, never uploaded

Bill files are parsed on the local machine and never pass through any third party. Once parsed, they're written into the ledger; the original files stay untouched.

### 2. A privacy red line: some things are never written into any file

The ID number and account handle on a bill's front page are **never written into any file**. This isn't a "be careful" — it's a hard rule: when the parser meets those fields, it skips them.

## How it's used

- **Savings reconciliation:** once a month, on the 1st, reconcile against the monthly target and see how much was saved. The measure is "cumulative amount that should have been saved"; each month's target is different, and there's one total line at year-end.
- **Checking the books:** to check a payment, look at the ledger first, then the original export. The ledger is the index; the original file is the evidence.
- **Big-drop alerts:** after all funds were sold, the big-drop alert stayed — not because there's still a position, but because the drawdown is still worth watching. The alert tiers are public: when one triggers, it reports; when none triggers, it doesn't bother you.

## Design principles

1. **The ledger is the index; the original file is the evidence.** The ledger can be rebuilt any time; the original export can't be lost.
2. **Deduplicate by transaction number, not by amount.** One transaction number is recorded once; the same amount with a different transaction number is two separate payments.
3. **Keep the books; don't judge.** The space never tells you "you spent too much" or "too little" — it just keeps the books crystal clear. The judgment is yours.
4. **Amounts aren't public.** This repo publishes no bill amounts. If you reproduce it, use your own bills and your own measures.
