#!/usr/bin/env python3
"""🤖 GEO/AEO funnel: the status of Kinza's tracker tasks, stage by stage (Kinza, Dec 8).

Counts only (no patient or doctor data). Tasks are the tracker rows whose lead is Kinza
(tracker/rows.tsv, and tracker/archive.tsv for finished ones), or whose assignee was set to
Kinza on the tracker (state "a"). The status and verification live in the portal, so read them
first with the same export the other check scripts use:

usage: python3 tools/geo_funnel.py <export_dir>
  <export_dir>/elements/e164.json = the tracker's state (tools/portal_state.py export)
  -> prints the funnel and writes growth/ai/GEO_FUNNEL.md

Stages, in order (a task sits in one stage at a time):
  To do  →  In progress  →  Done, waiting for check  →  Verified (Ehsan's Claude has set "v")
Blocked and Notes added are shown beside the funnel, not inside it.
"""
import json, os, sys

OWNER = "Kinza"
ROWS = "tracker/rows.tsv"
ARCHIVE = "tracker/archive.tsv"
OUT = "growth/ai/GEO_FUNNEL.md"

STAGES = [("todo", "To do"), ("doing", "In progress"), ("done", "Done, waiting for check"), ("verified", "Verified")]
SIDE = [("blocked", "Blocked"), ("notes", "Notes added")]


def load_state(export):
    f = os.path.join(export, "elements", "e164.json")
    if not os.path.exists(f):
        sys.exit("missing %s: export the portal first (tools/portal_state.py export)" % f)
    s = json.load(open(f, encoding="utf-8")).get("state") or {}
    return json.loads(s) if isinstance(s, str) else s


def owned_tasks(state):
    """Tracker tasks led by OWNER: id -> task text. Rows in rows.tsv win over the archive."""
    tasks = {}
    for path in (ROWS, ARCHIVE):
        if not os.path.exists(path):
            continue
        for line in open(path, encoding="utf-8"):
            if not line.strip() or line.startswith("#"):
                continue
            c = line.rstrip("\n").split("\t")
            if path == ROWS and len(c) == 7:
                rid, lead, task = c[2], c[3], c[5]
            elif path == ARCHIVE and len(c) >= 6:
                rid, lead, task = c[2], c[3], c[5]
            else:
                continue
            if lead == OWNER:
                tasks.setdefault(rid, task)
    for rid, who in (state.get("a") or {}).items():  # reassigned to Kinza on the tracker
        if who == OWNER:
            tasks.setdefault(rid, rid)
    return tasks


def stage_of(state, rid):
    s = (state.get("s") or {}).get(rid, "todo")
    if s == "blocked":
        return "blocked"
    if s == "notes":
        return "notes"
    if s == "done":
        return "verified" if (state.get("v") or {}).get(rid) else "done"
    if s == "doing":
        return "doing"
    return "todo"


def count(tasks, state):
    tally = {k: [] for k, _ in STAGES + SIDE}
    for rid in tasks:
        tally[stage_of(state, rid)].append(rid)
    return tally


def render(tasks, tally):
    total = len(tasks)
    lines = ["# 🤖 GEO/AEO funnel: Kinza's tracker tasks", "",
             "Counts of tracker tasks led by Kinza, by stage. Read from the tracker's saved state (portal export); rebuilt by `python3 tools/geo_funnel.py <export_dir>`.", "",
             "| Stage | Tasks | Share |", "|---|---:|---:|"]
    for key, label in STAGES:
        n = len(tally[key])
        share = "%d%%" % round(100 * n / total) if total else "–"
        lines.append("| %s | %d | %s |" % (label, n, share))
    lines += ["", "Beside the funnel: " + " · ".join("%s %d" % (label, len(tally[key])) for key, label in SIDE), "",
              "Tasks in total: %d" % total, ""]
    lines += ["## Tasks", "", "| Stage | Task id | Task |", "|---|---|---|"]
    for key, label in STAGES + SIDE:
        for rid in tally[key]:
            lines.append("| %s | %s | %s |" % (label, rid, tasks[rid].replace("|", "/")))
    return "\n".join(lines) + "\n"


def main(export):
    state = load_state(export)
    tasks = owned_tasks(state)
    tally = count(tasks, state)
    text = render(tasks, tally)
    os.makedirs(os.path.dirname(OUT), exist_ok=True)
    open(OUT, "w", encoding="utf-8").write(text)
    print(text)
    print("wrote " + OUT)


if __name__ == "__main__":
    if len(sys.argv) != 2:
        sys.exit(__doc__)
    main(sys.argv[1])
