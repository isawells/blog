---
title: "Mitigating Vulnerabilities Across an Enterprise"
date: 2026-12-04
category: tech
tags: [devsecops, security, ci-cd, gitlab, compliance]
description: "Why vulnerability alerts belong in the merge request, not an inbox, and how to enforce compliance scanning across every pipeline in an enterprise."
cover: ./cover.png
coverAlt: "Illustration of a feature branch passing SAST and SCA scans, with a DAST warning, through a shield-shaped merge request gate into main"
---

With agent usage on the rise and autonomous engineering just around the corner, vulnerability detection across the whole enterprise is becoming increasingly important (if it isn't already). The easy answer is to scan everything, all the time, and make sure vulnerabilities get resolved ASAP. That's easy to say and easy to agree with, but much harder to do in practice. The real question is: how?

## Alerts belong where engineers work

Management loves dashboards and emails, and I applaud their vigilance when it comes to rallying the troops around a vulnerability flagged in an email. But email sits outside the place where engineers actually do the work. By the time a scan report lands in an inbox, the code has often already merged, the engineer has moved on to something else, and the alert is competing with everything else that arrived that day.

So when vulnerability alerts arrive mainly by email, from a cron job that scans repositories, they tend to go up a level to a manager. The manager then has to notify their engineers, who then have to switch context, find the code again, and remediate the vulnerability. That's one step too many, and good DevSecOps and SDLC integration can remove it. It also doesn't work for an agent opening merge requests on your behalf, because an agent won't read email at all.

An engineer who is actively developing should be notified during development, so they can remediate vulnerabilities **prior to merge**. Vulnerabilities introduced on a branch get caught on that branch, and the engineer doesn't have to open a new branch and a new MR just to fix them later. The best time to remediate a vulnerability is while you're still developing.

## The requirements

CI/CD (Continuous Integration and Continuous Delivery) is the best way to accomplish this, together with a few controls built into your source code management tool. In my experience, these are the requirements for healthy vulnerability management through DevOps:

- Pipelines must succeed before merge.
- Every merge request requires at least one approval.
- Vulnerability detection jobs are required in the feature branch pipeline.
- If a vulnerability is detected, the merge request is blocked until it gets additional approval.

All of these must be enforced globally. Don't leave it up to individual teams to enforce them.

## What this looks like in practice

So what does this look like in practice? Here's one example:

<figure>

![Feature branch and default branch pipelines: secret push protection, scanners on every commit, a merge request approval gate, and a test evidence job after merge](./pipeline-diagram.png)

<figcaption>Feature branch and default branch pipelines</figcaption>
</figure>

Secret push protection sits in front of everything and rejects any push that contains a new secret before it reaches the pipeline. On every commit to a feature branch, the scanners run: container scanning, secret detection, dependency scanning (SCA), and SAST. DAST runs once the branch is deployed to dev. Each scan saves its report as a job artifact. After the merge, a test evidence job collects those reports and publishes them as the compliance record for that change.

Enterprises can also use merge request pipelines and run the test evidence job when the merge request is created. If you opt out of merge request pipelines, publish the evidence from the default branch pipeline after the merge instead. Either way, don't publish evidence on every commit during development, because it wastes runner resources.

## Compliance jobs should pass when they find vulnerabilities

If a compliance job finds vulnerabilities, the scanner did its job, so the job should pass. The findings are results, not failures, and they go into the evidence.

A compliance job should fail only when it doesn't run as expected, such as a scanner error, a timeout, or missing configuration. Even then it should soft fail: set the jobs to `allow_failure: true` so the rest of the pipeline keeps going. Each soft failure should emit a metric tagged with the owning team, preferably feeding SLO monitoring and alerting. That way, engineers can close the gaps when the compliance SLO starts to burn, before the SLA is breached, and the enterprise stays within its compliance goals.

<figure>

![When a compliance job ends, it either passes with its findings recorded as evidence, or soft fails and emits a metric that feeds SLO monitoring and alerts the owning team](./compliance-job-diagram.png)

<figcaption>When a compliance job ends</figcaption>
</figure>

## So how does the engineer find out?

You're probably wondering how an engineer gets notified of a vulnerability if their compliance jobs are showing green. The reports generated by the compliance jobs are attached to the MR. Based on the findings, your enterprise can block the MR and require additional approvals or remediation before the change moves beyond the development environment. The gate lives on the merge request, not in a failed job. That's how the pipeline can succeed while the merge stays blocked.

Be deliberate about what blocks a merge. Gate on critical and high severity findings, and let the rest show up on the MR as information. If every low-severity finding requires an extra approval, approvers will start rubber-stamping, and the gate stops meaning anything.

You also need a path for false positives. Engineers should be able to dismiss a finding, but only with a written justification that's recorded alongside the evidence. That keeps the gate from becoming a constant annoyance without letting findings quietly disappear.

## Keep compliance jobs independent

Compliance jobs should be treated as their own pipeline, separate from everything else, and should be able to run in isolation from the user's pipeline. Because they're a hard stop before a change can move to the next environment, they shouldn't depend on any other job succeeding.

The one exception is DAST. It scans a running application, so it has to wait for a deployment. Keep that dependency as narrow as possible: DAST should depend only on the deploy job and nothing else in the user's pipeline.

Depending on artifacts from another job also opens gaps in your compliance coverage. Engineers can doctor artifacts to contain anything, and if an engineer or an agent is trying to get a feature across the finish line, those gaps will be exploited. That's also why it's fine for the test evidence job to consume artifacts: the reports it reads come from the enforced compliance jobs themselves, not from jobs the user controls.

## Enforce it so no one can opt out

Lastly, you need to enforce the compliance jobs in a way that users can't override. How you do this depends largely on your source code management tool. Enforce the compliance pipeline globally, then use rules to control which jobs run when. Enforcing jobs by language is fairly straightforward: each language has its own telltale files (`package.json`, `go.mod`, `pom.xml`), and you can write job rules that trigger on those files.

In GitLab, for example, pipeline execution policies inject the compliance jobs into every project's pipeline. Merge request approval policies require additional approvals when a scan finds vulnerabilities above your severity threshold. Both should be managed centrally at the administrative level of the platform, so individual users or projects can't turn them off. Whatever platform you use, the control should live at the highest level.

## What's next

A healthy vulnerability remediation process is one that's baked into an engineer's development workflow by default. The gate for remediation or approval belongs on the MR, where reviews and approvals already happen.

One question I've left open is how we remediate vulnerabilities in stale projects. Do we spend the resources to scan everything all the time? And if so, how do we automate remediation for projects no one is actively developing? These are the next questions we need to answer as a community, and I'll be exploring solutions as I work toward my master's in AI at UT Austin.
