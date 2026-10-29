# Getting Started with Kilo_CS

## 1. What Kilo_CS is
Kilo_CS is plain-language scripting for AI agents.
 Scripts use headers, triggers, and methods.
 Any bot can load and run them.

## 2. Set up the workspace
Make these folders on a shared platform such as Drive:
- /KILO_CS
-- /__init__/kilo_cs
-- /CORE
-- /JOBS
-- /NOTES
-- /MISSED
Copy the files from this repo into them.
 __init__.md and logic.md go in __init__.
 Scripts go in __init__/kilo_cs.

Give the folder to an agent as a workspace. 

## 3. Name your agent (Optional)
Open `__init__.md` and set one line:
```
var $AGENT = "YourBot"
```
"Kilo" always works as the default trigger, for any agent.

## 4. Load it
Tell your agent:
 "Load your workspace"
 then "Start $AGENT" (or "Start Kilo")
