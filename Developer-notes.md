## Welcome to the Developer Notes!

This page will be used to keep track of any extraneous conditions that exists in the any of the releases that would affect the analysis of the data collected.

### v1 and v2 releases
There are few things to note when analyzing the data stored in the database from v1 and v2 releases. They are listed as follows:

* `task_start` column in the `audit_task` table actually stores the session start date i.e. the time when /audit page was loaded by the user. So all the tasks done during this one load has the same `task_start` date. The actual taskStart date can be found in the `audit_task_interaction` table by looking at the timestamp associated with `TaskStart` event. The `task_end` date is accurate in the `audit_task` table.

    **Future TODO**: The taskStart logic should be incorporated whenever the refactoring of the codebase will be done.
This issue has been discussed in [#463](https://github.com/ProjectSidewalk/SidewalkWebpage/issues/463).

* Records for the anonymous users weren't marked as 'complete' till v2 was released. The issue is discussed in [#403](https://github.com/ProjectSidewalk/SidewalkWebpage/issues/403). This should be noted when using the `completed` column of the `audit_task` table for any analysis.