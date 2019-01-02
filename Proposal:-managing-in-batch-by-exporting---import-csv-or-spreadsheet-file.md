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

The above command is not that bad, but still error prone. And it is not very clear what `30` and `4` means. 

## Create new schedule

When creating a new schedule, the following info need to be created:

```
{
    "language" : "bm",
    "task" : {
        "name" : "mwoffliner",
        "queue" : "offliner_small"
    },
    "offliner" : {
        "name" : "mwoffliner",
        "tag": "latest",
        "config" : {
            "mwUrl" : "https://bm.wikipedia.org/",
            "adminEmail" : "admin@kiwix.org"
        }
    },
    "category" : "wikipedia",
    "beat" : {
        "type" : "crontab",
        "config" : {
            "minute" : "0",
            "hour" : "1",
            "day_of_week" : "*",
            "day_of_month" : "1",
            "month_of_year" : "*"
        }
    },
    "name" : "wikipedia_bm",
    "enabled" : true
}
```

The command to create such schedule would be:
```
zimfarm schedule create name="wikipedia_bm" language="bm" enabled="true" category="wikipedia" offliner.name="mwoffliner" offliner.tag ="latest" offliner.config.mwUrl="https://bm.wikipedia.org/" offliner.config.adminEmail="admin@kiwix.org" task.name="mwoffliner" task.queue ="offliner_small" beat.type="crontab" beat.config="30 10 4 * *"
```

It is very very long. Imagine how it would become when user adds more configuration to the `offline.config` section.

# How could we do better?

I propose we batch create / update schedules by export / import csv or spreadsheet files. An example of such spreadsheet is [here](https://docs.google.com/spreadsheets/d/1WIMcWe8xmyDARI4_exRM2tfCldEnYApmBO_BtU7u8Xo/edit?usp=sharing). We could adopt an open source spreadsheet software, like libreOffice.

The workflow of creating / deleting schedules will be:
1. Login to `farm.openzim.org` website.
2. Export current schedule as a spreadsheet
3. Open the spreadsheet on user's computer
  - create: add new rows to the end of the spreadsheet
  - delete: delete rows 
  - update: update fields
4. Import the new spreadsheet to `farm.openzim.org`

There will be a web API accepting a spreadsheet file, parse it and update the system. Users do not have to write any commands or make any http requests themselves. 