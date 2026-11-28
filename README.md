# Best-in-Class iOS Skill

A Codex skill for designing, implementing, and reviewing native iOS and iPadOS apps in SwiftUI and UIKit. Give it a screen, a user task, or a symptom. It traces the interaction through your project and identifies how to verify the result on a simulator or device.

This independent skill was inspired by Jordan Morgan’s *A Best-in-Class iOS App*. Jordan makes the full book series and companion Xcode project available for free. [Download the book and samples from the author](https://www.bestinclassiosapp.com/#downloads)

## Installation

Clone this repository on your Mac. While it is private, sign in with a GitHub account that has access.

```sh
git clone https://github.com/sahilsatralkar/best-in-class-ios-skill.git
cd best-in-class-ios-skill
```

Choose one location for the skill. Both options below run from the cloned repository.

### For all your projects

```sh
mkdir -p "$HOME/.agents/skills"
cp -R skills/best-in-class-ios-skill "$HOME/.agents/skills/"
```

### For one project or team

Set `app_repo` to the root of your iOS project. Commit the copied skill directory there to share it with teammates.

```sh
app_repo="/absolute/path/to/your/ios-project"
mkdir -p "$app_repo/.agents/skills"
cp -R skills/best-in-class-ios-skill "$app_repo/.agents/skills/"
```

Open a new Codex chat in the iOS project. Type `$best-in-class-ios-skill` and select **Best-in-Class iOS Skill**. To update an unmodified installation, run `git pull --ff-only` in this clone and repeat the same copy command. [Codex skill discovery](https://developers.openai.com/codex/skills)

## Usage examples

| Task | Prompt to try |
| --- | --- |
| Review accessibility | `Use $best-in-class-ios-skill to review the checkout form with VoiceOver. After an invalid save, can someone find and correct the first error? Give me findings and reproduction steps. Keep this read-only.` |
| Implement a fix | `Use $best-in-class-ios-skill to fix search in the places list. Keep cached results visible during refresh and make sure a slow response cannot replace a newer query. Run the relevant tests.` |
| Make a design decision | `Use $best-in-class-ios-skill to design an iPad collection editor. A curator needs to compare two records and keep an unfinished edit when the window narrows. Recommend a navigation structure and explain how to test it.` |
| Diagnose a system integration | `Use $best-in-class-ios-skill to find out why our second widget previews in Xcode but never appears in the gallery. Trace the widget from its source file to the installed containing app.` |

## What the skill covers

The entry point routes each task to the relevant guide. You can also read the guides directly. [Open the skill](skills/best-in-class-ios-skill/SKILL.md)

- [Design](skills/best-in-class-ios-skill/references/design.md) covers scope, navigation, feedback, and adaptive layouts.
- [Accessibility](skills/best-in-class-ios-skill/references/accessibility.md) covers VoiceOver focus, alternative inputs, text sizing, and custom controls.
- [Interaction](skills/best-in-class-ios-skill/references/interaction.md) covers search, undo, keyboard commands, purchases, and continuity.
- [Responsiveness](skills/best-in-class-ios-skill/references/responsiveness.md) covers launch time, scrolling, loading states, and optional downloads.
- [System integrations](skills/best-in-class-ios-skill/references/integrations.md) covers links, widgets, App Clips, notifications, sharing, and extensions.
- [Data and device capabilities](skills/best-in-class-ios-skill/references/data-and-device.md) covers CloudKit, protected data, capture, maps, and device conditions.
- [Xcode verification](skills/best-in-class-ios-skill/references/verification.md) covers target membership, built settings, simulator scenarios, and memory measurement.

## Source and credit

Jordan Morgan wrote *A Best-in-Class iOS App* and its companion samples. The skill and guides are independently written. The chapter audit maps the 58th edition (v1.2.0) to those guides, with examples of how techniques from the five sample targets apply to other apps. [Chapter audit](CHAPTER-AUDIT.md) · [Jordan Morgan’s free downloads](https://www.bestinclassiosapp.com/#downloads)

## License

The original skill and documentation are available under the MIT License. You may use, modify, and redistribute them, including commercially, with the copyright and permission notice included in copies or substantial portions. The book and companion project are distributed separately by Jordan Morgan. [MIT License](LICENSE)
