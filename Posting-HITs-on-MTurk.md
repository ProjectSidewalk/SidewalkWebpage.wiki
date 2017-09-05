What to do before posting HITs:
- Make sure no one is working on ground truth (GT) when you redeploy
  - Check to see if anyone is currently working by looking at most recent amt_asmt entries
  - Send an email to Steven and me (Mikey) saying that you want to redeploy, so we should wait until
    further notice from you to audit again
  - If someone WAS working on GT, wait for them to respond to the email, or check back
    occasionally to make sure that they have stopped
- Pull any updates from remote: git pull
- Update HIT reward; line 85, hit_creation.py
  - If you are putting out anon user HITs, change the `amount` variable to 2.00
  - If you are putting out registered user HITs, change the `amount` variable to 3.58
- Update `number_of_assignments` variable; line 128, hit_creation.py
  - Set to 5 * \<number of conditions being assigned\>
- Update `title` variable; line 75, hit_creation.py
  - Once we move to the 2nd set of conditions and onward, we should change the title to let
    turkers know that they can't do this HIT if they have already done one from us.
- Make sure that the `host` variable is set correctly; lines 19-20, connect.py
- Set the `LifeTimeInSeconds` and `AssignmentDurationInSeconds` variables to an appropriate
  amount. This lifetime should probably be at least 2 days just in case. I don't see any
  negatives to making the `LifeTimeInSeconds` up to like a week, there are only problems if
  we make this variable to small. Lines 107-108, hit_creation.py
- Update which conditions are available
  - Pick which conditions we are assigning
    - Update the `condition_assignment_to_turkers.csv` file in Dropbox, marking any GT routes
      that have now been completed in that file by querying the database on the mturk server.
      - Run the following query:
        ```
        SELECT condition_id, COUNT(amt_assignment_id)
        FROM amt_assignment
        WHERE completed = TRUE
          AND turker_id IN ('APQS1PRMDXAFH','A1SZNIADA6B4OF','A2G18P2LDT3ZUE')
        GROUP BY condition_id
        ORDER BY condition_id;
        ```
      - Look in the output for any anonymous user sets (conditions 122-140) that have a
        count of 2, and any registered user sets (conditions 72-121) that have a count of 3.
        Note that some will have values of 6 or 9, which would be from the routes that all 3
        of the GT labelers audited. Also note that anon sets with only 0-1 or registerd sets
        with counts of only 0-2 means that GT has not been finished on them. This is either
        because we could not complete them (like in the example of the volunteer manually
        jumping), or because we just had to close the browser or something before we
        completed the entire set. We will need to use the auditCondition endpoint direclty
        to finish these off later this week.
      - In the CSV, mark the `GT Completed` column to `YES` for those you see in the query.
    - Decide whether to assign registered user routes or anon user routes, and how many to
      assign. For this, we want to alternate between the two types so that they are
      interleaved. As for the number of routes to assign... There are ~2.5 times as many
      registered user routes as anonymous user routes, so here is my proposed interleaving:
      4 reg, 2 anon, 6 reg, 2 anon, 4 reg, 2 anon, ...
      So it is either 2 or 3 times as many registered conditions being assinged each iter.
    - In the CSV, out of the set of volunteer sets that has `GT Completed` = `YES`, and has
      `Assigned to turkers` NOT set to `YES`, use some random number generator to randomly
      choose however many conditions you are assigning in this iteration.
  - Update which conditions are assigned in the query you wrote;
    line 57, app/models/amt/AMTConditionTable.scala
- Redeploy by running `python deploy.py`. This needs to be done since the query has been
  modified in the code.
- Now just run `python hit_creation.py` and you should be good.

Things to make sure you have a process for:
- Approving HITs and recording results; has the process we used last semester been tested?