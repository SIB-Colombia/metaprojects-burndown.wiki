# Github workflow:

1. To add a new story, simply create a new issue and add a backlog label (e.g. `ready-to-discuss` or `gathering-requirements`). The initial spec can be simple (e.g. just a screenshot, conversation log, etc). Just add details via comments as the story progresses. Once enough details are added, they’ll become `ready-to-discuss`.
![Example of conversation related to an issue](/images/conversation_example.png)

2. Always assign someone when creating a card. The assignee could be a project owner or whoever has reported the bug.

3. During a sprint planning meeting, we go through the issues labeled as `ready-to-discuss`. As a group, estimate the time it’d take to complete this issue, and add comments to the story as needed. We then change the label to `sprint-candidates` or `icebox`. We also add estimation points.

4. If you change the label to `icebox`, close the issue to de-clutter the list.

5. Also during a sprint planning meeting, we choose a subset of the issues labeled as `sprint-candidates` to be part of the sprint. We also change the assignees on this step. Be careful because GitHub only lets you assign one person per issue.

6. To make an issue part of the sprint, (1) remove sprint-candidates label, (2) add the corresponding milestone, and (3) set the pipeline to Ready for Development. We use milestones to indicate the status of “in current sprint.” If we used labels instead, (1) they’d clutter the ZenHub board, and (2) the labels (e.g. `current-sprint`) would need to be removed when we finish the sprint, which adds an extra step.
![Sprint workflow](/images/workflow.png)

7. When you’re ready to work on a issue in `Ready for Development`, create a branch on GitHub and move the issue to `In Progress` using ZenHub.

8. The branch name should include the issue number.

9. When the issue can be reviewed for acceptance/a code review, open a pull request on GitHub and move the issue to either `Ready for Acceptance` or `Ready for Code Review`. We can also open a pull request even when it’s not ready for acceptance or code review. In that case, add WIP: ... or Not ready: ... to the title of a pull request.

10. On the description of the pull request, make sure to include the following:
```
   closes: #<issue number>
   needs acceptance from: @<name>
   needs code review from: @<name>
```
The first line links the specified issue to the pull request, and also lets you close the issue automatically when the pull request gets merged. @-mentions notify the reviewer about the changes.

11. When both acceptance and code review are complete, merge the branch to master and deploy.

12. Issues will be closed automatically when the pull request gets merged. No need to add or remove labels—milestones keep track of which sprint the issue was in.