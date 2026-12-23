# Lint

These queries need the Dataview community plugin. Without it, agents run the same checks with search. See the lint section in [[Project_Name/AGENTS|AGENTS]].

## Facts without a source

```dataview
LIST
FROM "Project_Name/03-facts"
WHERE !source
```

## Stale verified facts

```dataview
TABLE last_checked
FROM "Project_Name/03-facts"
WHERE status = "verified" AND (!last_checked OR date(today) - last_checked > dur(90 days))
```

## Facts, design or decisions that cite ideas

```dataview
LIST
FROM "Project_Name/03-facts" OR "Project_Name/04-logic"
WHERE any(file.outlinks, (l) => contains(l.path, "05-ideas"))
```

## Superseded or retracted notes outside the archive

```dataview
TABLE status, superseded_by
FROM "Project_Name" AND -"Project_Name/99-archive"
WHERE status = "superseded" OR status = "retracted"
```

## Orphans

```dataview
LIST
FROM "Project_Name" AND -"Project_Name/templates" AND -"Project_Name/99-archive"
WHERE length(file.inlinks) = 0
```

## Inbox older than 14 days

```dataview
TABLE file.ctime AS created
FROM "Project_Name/00-inbox"
WHERE file.ctime < date(today) - dur(14 days)
```

## Notes missing frontmatter type

```dataview
LIST
FROM "Project_Name" AND -"Project_Name/templates"
WHERE !type AND file.folder != "Project_Name"
```
