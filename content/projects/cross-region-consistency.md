---
title: "When two copies of a record disagree"
date: 2026-11-29
description: "How I built a checker at TikTok to distinguish delayed updates from persistent mismatches in Redis and MySQL."
tags: ["Redis", "MySQL"]
featured: false
---

Imagine that an update has reached one region and a read in another region still returns the old value. Both systems might be working as expected. An engineer investigating the mismatch needs to know whether the second copy is catching up or whether the two copies will stay different.

I built a consistency checker at TikTok to answer that question for Redis and MySQL. It samples recent changes and also scans historical records, so it can find discrepancies in records that rarely change. When two values disagree, the checker takes the age of the update into account and checks again before reporting a persistent mismatch.

Where the comparison ran mattered, too. Some records have to stay in the region where they’re stored. For those records, I built a verification path that runs the checks locally and keeps the restricted data in its region.
