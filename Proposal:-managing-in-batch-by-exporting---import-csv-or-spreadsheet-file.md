# Background

Admins of Zimfarm needs to manage large amount of schedules. Challenges among two aspects arises during this process. One is to update several schedules in batch at the same time. The other is create a new schedule, whose configurable fields can be quite large and extensive.

# Existing solutions or proposals

- Interact with the web API directly
- Create zimfarm client, a command line tool, and use it to interact with the web API

In my opinion, both of these solutions are not prefect. The zimfarm client approach certainly sounds much better, since user does not have to manage their own auth tokens. But it also flattens the json request body to a single line, which could be very long and not user friendly. Let's see two examples.

## Update beat with zimfarm client

As a reminder, `beat` is the task execution plan. Suppose user want to update the schedule `wikipedia_en` to run every 4th day of the month, on 10:30am UTC. The command to execute would be:
```
zimfarm schedules beat wikipedia_en type=crontab config="30 10 4 * *"
```


For example, if user need to update the task execution plan