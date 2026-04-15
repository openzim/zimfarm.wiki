When configuring a recipe, there are some general settings to configure regarding details about the content to create:

<img width="1388" height="414" alt="Screenshot_20260415_161013" src="https://github.com/user-attachments/assets/467d1f88-6aa6-412c-8ce9-7323f479be0a" />

- **Recipe Name**: The name of the recipe.
- **Language**: The language that the content will be created in.
- **Tags**: Tags that the recipe will be associated with at the API level. This is not the same as the tags as the ZIM metadata level.
- **Category**: Category of the recipe.
- **Status**: Whether the recipe is enabled or not. Disabled recipes cannot be requested via the API or scheduled by the periodic scheduler.
- **Periodicity**: How often the periodic scheduler will request tasks to be created from the recipe.
- **Context**: Optional tag that a worker must have in order to be able to be eligible to work on tasks from the recipe. For example, a recipe with `vikidia` context will have it's tasks only executed by machines with the same `vikidia` context.


**NOTE**: For more details and information, read the [Editor's guide](https://github.com/openzim/zimfarm/blob/main/EDITORS_GUIDE.md)