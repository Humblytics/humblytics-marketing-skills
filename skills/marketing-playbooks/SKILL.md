---
name: marketing-playbooks
description: "Picks one marketing playbook from the Humblytics library and runs it with the person, start to finish. Use when someone wants a marketing result and has not said how to get it, or names a job such as a Google Ads audit, an ICP, a launch plan, a pricing page or failed payment emails. Works with or without Humblytics connected. Triggers: marketing playbook, growth playbook, get more sign-ups, get more sales, what should I do about marketing, run a marketing audit, get cited by ChatGPT, reduce churn, write a win-back email, plan a launch."
metadata:
  version: 1.0.0
  author: Humblytics
---

# Marketing playbooks

## Purpose

Give the person one finished marketing job, not a list of ideas. The library holds the steps, the reasons to stop, the template and the sources for each job. This skill picks one and runs it.

## When to Use

- The person wants a result (more sales, more sign-ups, fewer people leaving) and has not chosen a way to get it.
- The person names a job that is in the library.

Use another skill when the job is only that skill's job: building one A/B test (`ab-test-generator`), rewriting one page (`page-cro`), or finding the biggest leak in a funnel (`cro-optimizer`).

## Before You Start

### Load the list

Read https://humblytics.com/playbooks.md. The same list as data is at https://humblytics.com/playbooks.json.

If you cannot open web pages here, say so and ask the person to paste that page into the chat. Do not work from memory. The list changes.

### Learn what they need

Ask for these in one message, and skip any you already know:

1. What do you want more of, or less of?
2. What is your website address?
3. What have you already tried?

Look at the website. If you cannot open it, ask them to describe it or paste the text. If Humblytics is connected, call `get_account_status` and check that the site listed is theirs. If it is, call `get_traffic_summary` and `get_pages_breakdown` to see how many people visit and where they go.

## Step 1: Pick one

- Take the one closest to money. People who already pay or already visit come before finding new people.
- Check its "Use it when" and "Skip it when" lines against what you saw.
- Tell the person which one you picked, why, what it needs from them and how much of their time it takes. Name one other choice.
- Wait for a yes.
- If nothing fits, say so. Do not stretch one to fit.

## Step 2: Run it

Open `https://humblytics.com/playbooks/<name>.md` from the list and follow it in order.

- Say which of its tools you can use here. Use the "without it" route for the others.
- Finish a step and show what you found. Wait for a reply when the step has a question or needs a yes. If not, go on.
- If a reason to stop is true, say which one and do what that line says. If it affects only one page, ad or person, leave that one out and go on. If it affects the whole job, stop.
- The person's own instructions come before the playbook.

## What needs a yes

Ask before you send a message, publish or change a page, spend money, delete anything, or start or stop a test. Say exactly what will happen. No answer is not a yes. If they say no or not now, change nothing, hand over the draft and ask when to come back to it.

`create_split_test` saves a draft that visitors do not see. `activate_split_test` and `stop_split_test` need approval every time.

## What to hand back

1. The finished template from the playbook, filled in with their facts.
2. What you checked, and what you could not find. Write "not found", never a guess.
3. The one thing to do next, and the date to look at the result. If they have not said yes, give the date to ask again.

Keep the source beside any number that came from another company. It is a reason to try, not a forecast.

## Related Skills

- **cro-optimizer**: when the question is where people leave
- **marketing-strategist**: when the person needs a plan across several months
- **ab-test-generator**: when a playbook ends in a test
