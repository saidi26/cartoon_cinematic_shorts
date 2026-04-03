# Cartoon Cinematic Shorts

Production system for 60-second YouTube Shorts generated with Kling and/or Veo.

## Project Goal

- Build cartoon-cinematic vertical shorts with strong retention structure:
  - 1-second emotional hook
  - escalating story details
  - clear emotional closure at the end
- Keep one shared character universe across all episodes.
- Keep all new markdown deliverables in this dedicated directory.

## Folder Structure

- `STYLE_BIBLE.md` - global visual rules and continuity
- `CHARACTERS.md` - locked shared core-4 cast
- `prompts/KLING_MASTER.md` - Kling prompt wrappers and setup prompts
- `prompts/VEO_MASTER.md` - Veo prompt wrappers and setup prompts
- `episodes/` - production-ready episode scene prompts

## First 3 Episodes

1. `episodes/episode-01-time-thief.md`
2. `episodes/episode-02-unread-0217.md`
3. `episodes/episode-03-deadline-monster.md`

## Workflow

1. Generate and lock character references using setup prompts.
2. Reuse the same references for every scene.
3. Generate scenes sequentially from scene 01 to final closure.
4. Assemble clip sequence in timeline (about 60 seconds total).
