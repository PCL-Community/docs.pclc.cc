# Replacement Tags

> Original author: 龙腾猫跃

Use tags in braces to include the instance name, player details, or current time in a game window title, custom homepage, or help page. Tags are case-sensitive.

## Game window title

Set the game window title to the following text to show the instance name, player name, and time.

```text
{name} · {user} · {time}
```

For example, when Alex launches an instance named Survival, the title might read `Survival · Alex · 19:30:00`. The launcher periodically updates `{date}` and `{time}` in the title while the game is running. The launcher's regional settings determine the date and time formats.

## Custom homepages and help pages

In XAML, put tags in a text attribute.

```xml
<TextBlock Text="Selected instance · {name}" />
```

The launcher replaces tags when it loads the page. A `{time}` tag shows the time at which the content was loaded and stays unchanged until the content is reloaded.

## Common tags

| Tag             | Value                                                                |
|-----------------|----------------------------------------------------------------------|
| `{name}`        | Instance name                                                        |
| `{version}`     | Vanilla Minecraft version, falling back to the instance name         |
| `{user}`        | Player name                                                          |
| `{login}`       | Login method                                                         |
| `{uuid}`        | Player UUID                                                          |
| `{date}`        | Current date                                                         |
| `{time}`        | Current time                                                         |
| `{pcl_version}` | Launcher version                                                     |
| `{minecraft}`   | Selected Minecraft directory                                         |
| `{verpath}`     | Instance directory                                                   |
| `{verindie}`    | Game directory used by the instance, depending on isolation settings |

On homepages and help pages, instance tags expand to empty strings when no instance is selected. Until login completes, `{user}`, `{login}`, and `{uuid}` also expand to empty strings.
