# Chapter workflows

Use the scene and beat diagnostics in [Story project](../SKILL.md). For new beat files, follow the manuscript project's layout and format. The default path is `story/beats/<chapter-filename>.md`, using the [chapter template](../assets/story/beats/chapter-template.md). Match the manuscript filename stem when one exists.

## Create scenes and beats for a new chapter

1. Read the project guidance, the available story bibles, the relevant preceding chapters, and any later material needed to preserve continuity.
2. Set the chapter's entry and intended exit states, POV, dramatic purpose, and required developments. Build from the characters' goals and relationships under the world's established constraints. Record new possibilities as proposals.
3. Lay out the scenes that move the chapter between those states. For each scene, identify the POV character's objective, the opposition, the stakes, the turning point, and the intended change in value. Break the action into beats that show what the character does, how the opposition responds, and why the character acts differently next.
4. Write the chapter's beat file. Check that the turns produce the intended exit state and that complications build through the consequences of earlier choices. Apply the reconstruction test below to each scene.

When a commit is requested, commit the completed beat file with the title `Create scenes and beats for <chaptername>`.

## Condense an existing chapter

1. Read the project guidance, the available story bibles, and the full chapter. Read adjacent chapters as needed to establish entry and exit conditions, callbacks, and setups.
2. Establish the source's actual scene boundaries before summarizing its beats. Within each scene, capture every causally or emotionally necessary action and reaction, including changes in tactic or subtext that affect the outcome. A scene can have one dramatic purpose and still need several beats.
3. Write the beat file in fresh language, leaving prose-level execution to the drafter. Preserve the source's order, POV, actions, revelations, decisions, relationship movement, erotic escalation where present, and continuity. Carry forward ambiguity in motives or causes. Record the placement and function of any illustrations and captions that must survive reconstruction under **Continuity**.
4. Apply the reconstruction test to every scene and complete the file. When commits are requested, commit it with the title `Condense <chaptername> into scenes and beats`.

For multiple chapters, finish one chapter's reading, deconstruction, and complete beat file before beginning deconstruction of the next. Read adjacent material only as needed for context. If commits are requested, commit each finished beat file before proceeding to the next chapter.

### Reconstruction test

For every scene, check whether a drafter could reconstruct its entry state, major interactions, causal links, emotional and relationship movement, turning point, and exit state from the beat file. Expand or split beats wherever the drafter would have to invent connective logic or a major interaction. When condensing, check the result against the manuscript.

## Draft a chapter from scenes and beats

Draft one complete scene at a time. In a Git project, commit each completed scene by default. An explicit request for uncommitted work takes precedence.

1. Read the project guidance, the available story bibles, the full beat file, and enough preceding prose to enter the scene smoothly. Before each scene, read all its beats and the entire next planned scene if one exists. Confirm the applicable voice, tense, POV, style, content, and continuity requirements.
2. Expand the current scene's beats in order into continuous prose. Follow the manuscript's conventions for section breaks. Preserve the entry state, causal turns, trajectory, and exit state. Keep established illustrations and captions unless the user asks to change them. End at the scene boundary, including a short transition when it belongs to the completed scene.
3. Reread the draft against every beat and check how the ending leads into the next planned scene. Commit the verified scene with the title `Draft chapter <title>, scene <number>: <scene title>` when the commit rule applies. Continue through the requested scope scene by scene unless the user stops the workflow.

Use a complete scene as the commit unit. If an exceptionally long scene must be split, label each commit with its scene part and place the break where the manuscript still reads coherently.

## Revise existing prose from scenes and beats

1. Work within the existing scene boundaries. Compare each scene with its beats and intended trajectory. Check the POV character's objective, opposition, and stakes, then identify the turn and compare the opening and closing values. Preserve intentional quietness by keeping the small but consequential shift that gives the scene its movement.
2. Revise one complete scene at a time. Preserve established continuity and intentional prose outside the requested scope. Reread the revision against the beats and check the transitions into and out of the scene.
3. When commits are requested, commit each completed scene with the title `Revise chapter <title>, scene <number>: <scene title>`.

When drafting or revising, carry exposition through action, conflict, choice, consequence, and concrete detail when they can do the work. Let the reader infer information from its effects when the story can make it clear through later action.

## Commit scope

Planning, condensation, and revision require a user request to commit. Use one commit per completed beat file or scene as specified above. Follow the available `git-commit` skill for message bodies and repository conventions.

Run `git status --short` before staging and verify the exact changes the commit will contain. For planning or condensation, include only the generated beat file. For drafting or revision, include only the current scene's changes in the chapter file and any related edits the user explicitly requested. Use hunk-level staging for a chapter file with mixed changes. Preserve unrelated work, including anything already staged. If the changes for the current beat file or scene cannot be isolated safely, leave them uncommitted and report the blocker.
