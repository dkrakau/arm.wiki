Time spent on this project will be tracked using github action and issues. Each day a daily report issue will be created and lists all the tasks with thier specific categorie and hours spent for the day. Optionally a note can be append.

When the issue is closed a github action is running to update the overall time tracking issue. To do that, the total time and categories where work was spent on are gathered.

Each sunday at 9pm (8pm winter time) an action will be run to create a weekly report issue with weekly time spent and all daily reports listed.

## Daily task categories

| Category     | Description  |
| :---         | :---         |
| organisation | Used to track time for everything that has to do with organisation tasks. Like setting up github repository, workflows, timetracking, editing wiki entries, installing and configurating software, ... |
| meeting      | Used to track time spent on meetings. |
| development  | Used to track time of tasks that has to do with producing code or files. |
| research     | Marks time spent on research tasks. Mostly reading articles, but also thinking processes like creating concepts. |
| writing      | Marks time spent on writing. |

