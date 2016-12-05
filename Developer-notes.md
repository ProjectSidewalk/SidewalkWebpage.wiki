## Welcome to the Developer Notes!

### v1 and v2 releases
There are some things to note when analyzing the data stored in the database from v1 and v2 releases. They are listed as follows:

* `task_start` column in the `audit_task` table actually stores the session start date i.e. the time when /audit page was loaded by the user. So all the tasks done during this one load has the same `task_start` date. The actual taskStart date can be found in the `audit_task_interaction` table by looking at the timestamp associated with `TaskStart` event. The `task_end` date is accurate in the `audit_task` table.

    **Future TODO**: The taskStart logic should be incorporated whenever the refactoring of the codebase will be done.
This issue has been discussed in [#463](https://github.com/ProjectSidewalk/SidewalkWebpage/issues/463).