# Branch Naming Convention
For any branches ready to be staged must follow the following convention.

`ROLE-Task#_TaskHeader`


***


## Breakdown
* `ROLE`: Represents what task group this branch is apart of.
* `Task#`: Three digit indicator in relation to an assigned task.
* `TaskHeader`: Brief task header for what the task represents.

### Example
`Interface-001_RemoveAllProvisions`

Take note of how the `Task#` is followed by leading zeros if the number is not large enough.
Also notice how the `TaskHeader` is in **PascalCase**.


***


## Handling Special Cases
If there are any special cases where we need a special branch we will use a special format as follows.

`SPECIAL:BriefTaskHeader`

Having `SPECIAL` in front of the task header will help denote it's special case indicator.