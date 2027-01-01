# Home Project Manager: changes from the original version

This custom version is based on [Home Project Manager 0.1.2](https://github.com/TheronWang/home-project-manager). It makes the interface more compact, gives each color a single meaning, and separates projects from sub-projects more clearly. In the plugin itself, only `main.js`, `styles.css` and the version number differ. The note format and the settings are unchanged; only the template for new projects changes.

## Home page

| Element | Original | Custom version | Why |
| --- | --- | --- | --- |
| Card height | About 250 pixels | About 175 pixels | The cards were too tall |
| Latest update on the card | Shown | Removed | Not very useful there, and it took up space |
| Bottom-right shortcut | Present | Removed | Clicking the card already opens the project |
| Card title | Words sometimes split in two | Whole words, slightly smaller font | Read the name at a glance |
| Drag handle | Next to the title | Top center | Leave more room for the title |
| "Set next action" box | Larger font | Font about 10% smaller | Lighten the card |
| "Active projects" tile | Not clickable | Shows all projects again | There was no way back from the "Blocked" view by clicking this tile |
| "Activity this week" tile | Outlined as if selected | No outline | It isn't clickable |
| Tile showing zero | Colored | Gray | "0 Blocked" looked like an alert |
| Sub-projects | Shown with the other projects | Hidden, except with a filter such as "Blocked" | Keep only the main projects |

## Activity feeds

| Element | Original | Custom version | Why |
| --- | --- | --- | --- |
| Order on the home page | Who, project, type | Project, who | See first which project it is about |
| Order inside a project | Who, type (and project if it has sub-projects) | Who, after the sub-project's name when the entry comes from one | The project name is redundant once you are in it |
| Entry type (decision, note...) | Written out | Icon on the left only | Lighten each entry |
| Grouping on the home page | By day | By day, then by project | Follow one project without mixing; each sub-project has its own group |
| Choosing an area (Work, Personal...) | Filters the cards only | Filters the cards and the feed, sub-projects included | Follow only the activity of the chosen area |
| Sub-project activity, in their project | Missing, except for programs | Added to the feed with a "Sub-projects" checkbox, off at first; each project remembers its choice | Stay focused on one project, or follow all the progress from the main one |
| Finished tasks | A bubble saying "Checked off N tasks", with the names run together | One light line per task with a green check, no bubble and no author | See at once which task was finished, without filling the feed |
| Clicking a finished task | Opens the first task's note, at the top | Unfolds the full text in place; the note's name below opens it right at the task | Don't get lost in a long note |
| Place inside a project | A tab | A column on the right | Keep the feed always visible |

Project feeds stay in chronological order.

## Project page

| Element | Original | Custom version | Why |
| --- | --- | --- | --- |
| Sub-projects | Cards always shown | One line of buttons; the cards open on demand | One-click access without cluttering the page |
| Sub-project state | Visible on the cards | Red or yellow dot before the name | Spot a problem without opening the cards |
| Finished sub-projects | Mixed with the others | Grouped under "+1 done" | Keep the line short |
| Notes tab | List of notes sorted by modification date, 20 at a time | File explorer for all file types, folders first and notes below | Find files by location |
| Tab contents | Included files from sub-projects | Only the project's own files | Don't mix projects and sub-projects |
| Tiles | Updates, Last activity, Meetings, Open tasks, Notes, Contributors | Late tasks, Due within 14 days, Tasks done, Decisions, Last activity | Three tiles repeated the tabs just below |
| Clicking a tile | Opens the matching tab | Filters the tasks or the feed; a second click clears the filter | Go straight to late tasks, deadlines or decisions |
| "Updates" and "Last activity" tiles | Two tiles | One, with the date and the number of updates | They overlapped |
| "Contributors" tile | Present | Removed | The names are already above the feed |
| Task date marked as close | 3 days or less | Follows the "Due soon" setting (14 days by default) | Same period for projects, tasks and tiles |
| Sections of a new project note | Outcome (in a callout), Notes, Decisions | Outcome and Key info, as simple lists | Decisions go through "Log", and "Notes" was easy to confuse with the tab |
| Project title | In the note, above the panel | In the panel, in place of the project type | Save space; the icon already shows the type |

## Colors and cues

| Element | Original | Custom version | Why |
| --- | --- | --- | --- |
| Backgrounds | Gradients | Solid | The gradients made areas hard to tell apart |
| Left bar on cards | Area color | Red, yellow or nothing, depending on urgency | See right away what needs action |
| Meaning of colors | Pink was used for both the "Personal" area and due dates | One color, one meaning | No doubt about what a color means |
| Status text in the light theme | Contrast of 1.5 for "At risk" | Contrast of 8.7 | Stay readable; the recommended minimum is 4.5 |
| Labels that open a menu | No sign that they can be clicked | Small arrow | Show where to click |
| Keyboard | Cards, tiles and labels were mouse only | Tab to move, Enter to open | Use the plugin without a mouse |

The color code is inspired by other project management software:

| Color | Meaning | Examples |
| --- | --- | --- |
| Blue | Act, in progress | "Log", "Active", selected item |
| Yellow | Watch | "At risk", "Due soon", "Quiet" |
| Red | Deal with it | "Blocked", "Overdue" |
| Green | Healthy or finished | "On track", "Done", milestones |
| Violet | To review, decision | "Needs review", decisions |
| Gray | Nothing to do | Everything else |

## Good to know

- **Task dates:** the "Late tasks" and "Due within 14 days" tiles only count tasks with a date, for example `📅 2026-12-25`.
- **License:** MIT, like the original. The original `LICENSE` file is included.
- **Updates:** this version has the same plugin ID as the original. Installing or updating the original from Obsidian replaces this version; put `main.js`, `manifest.json` and `styles.css` from this repository back afterwards.
