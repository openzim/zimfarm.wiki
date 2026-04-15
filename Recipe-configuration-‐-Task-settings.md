**NOTE**: Read the [Editors' guide](https://github.com/openzim/zimfarm/blob/main/EDITORS_GUIDE.md) to gain a high-level overview of recipes and tasks.

When configuring a recipe, there are some settings to configure regarding the task which will be executed:

<img width="1519" height="639" alt="Screenshot_20260415_162133" src="https://github.com/user-attachments/assets/a65842ae-e93b-484f-a496-db612d36ab2b" />

- **Offliner**: An offliner is the scraper tool that converts online content to ZIM format. Check out [OpenZIM's repositories](https://github.com/openzim) to see a full list of the scrapers. Changing the option will cause the corresponding flags of the recipe to be dynamically reloaded as different offliners have different settings.
- **Platform**: The platform targeted by the offliner. This is used in conjunction with worker platform settings to determine if a worker can be able to run a task created from this recipe.
- **Offliner Definition**: The specific version of the offliner to run. As offliner code changes, it's flags might change thus, this flag points to the specific version of an offliner along with it's flags for that version.
- **Image Name**: This refers to the Docker image of the offliner. It should always be of the form `ghcr.io/openzim/<offliner>` where `<offliner>` matches the selected offliner. Tasks are typically executed with Docker and this image will be pulled for each task.
- **Image Tag**: The version of the Docker image to use. Typically, this should point to the same version as the `Offliner Definition` selected above.
- **Monitoring**: Whether to collect metrics of several containers during execution of the task created from this recipe. These metrics are collected with Netdata and streamed to a Netdata parent where these results are aggregated for monitoring and analysis.
- **CPU**: Amount of CPU cores a worker machine must have to execute a task created from this recipe.
- **Memory**: Amount of memory a worker machine must have to execute a task created from this recipe.
- **Disk**: Amount of hard disk space that must be free on worker machine in order to execute a task created from this recipe.
- **RAM fs**: Amount of RAM to mount as `/dev/shm` in the Docker image while executing task created from this recipe.
- **Artifacts**: Glob expressions of files generated during scraping to archive during the execution of a task created from this recipe. Each glob expression must be on a new line. For example, to store `.zip` files generated during scraping, `**/*.zip`. 
