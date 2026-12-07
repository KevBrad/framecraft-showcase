# Framecraft

![Framecraft. Your story, reframed. An editorial cover featuring a still from an actual Framecraft render.](assets/hero.png)

**Turn a long recording into short stories you can edit and share.**

Framecraft is a local-first, AI-assisted video editor for podcasters, educators and creators who already have long-form footage. It transcribes a recording, surfaces promising excerpts with editorial reasoning, and gives you a workspace to finish each cut.

[See the editor](#from-recording-to-finished-cut) · [Read the engineering milestones](#engineering-milestones) · [Meet the developer](#about-the-project)

## From recording to finished cut

The example below follows *The Editing Field Notes*, an original narrated demonstration processed in Framecraft. The screens show the actual application and saved project.

### Find the story

Ranking helps you review a recording by starting with plausible, self-contained moments. Check each excerpt’s explanation, time range and source context before making the cut.

![Framecraft discovery workspace with ranked excerpts from The Editing Field Notes and an expanded editorial breakdown.](assets/discover.png)

### Make the cut your own

Adjust the opening and ending, correct caption wording and timing, and choose a layout for the intended screen. Animated styles and keyword emphasis are available in the caption editor. Saved edits reopen with the project.

![Framecraft clip editor with the actual video preview, trim timeline and editable captions.](assets/editor.png)

![Framing controls and a finished cut. A feature composition using details from the real Framecraft interface and output.](assets/feature.png)

[Open the full export screen](assets/export.png) · [Watch the muted rendered cut](assets/finished-cut.mp4)

### One workflow from source to export

![Workflow illustration. Add a source, find moments, edit the cut and export an MP4.](assets/workflow.png)

Start with a local upload, an authorized direct media link, or a supported YouTube link you have permission to use. Framecraft can create H.264/AAC MP4s in portrait, square and landscape formats. Download a single cut or collect finished clips in a ZIP.

## Engineering milestones

| Milestone | What the verification covered |
| --- | --- |
| **441 automated tests passed, plus four subtests** | A fresh full regression run and a successful production frontend build. The suite includes 32 tests for the acquisition timing correction. |
| **One 81-minute source completed** | A browser-submitted source finished transcription, clip selection, editing and export in a local acceptance run. |
| **Watch, share and Shorts URLs tested** | Selected links completed the workflow. One previously failing import completed after a media-delivery timing correction. |
| **Interrupted imports and exact-source restoration tested** | A paused acquisition resumed after a restart. In a separate test, a temporary original expired at three hours, then its exact bytes were restored without repeating analysis. Saved edits and the finished cut survived. |
| **Exports checked independently** | The acceptance MP4s were inspected and both streams were decoded. The square cut from the showcase demo was also downloaded and checked. |

The product grew from a local transcription-and-clipping prototype into an editable workspace. Testing uploads and URL imports under real conditions exposed a gap between recognizing a source and successfully importing it. That led to work on acquisition recovery, source integrity, and independent checks of finished video.

## About the project

Framecraft is an actively developed proprietary application. Local transcription and rendering are established workflows. Genre-aware discovery is experimental, and Google Drive support requires a configured OAuth client and account authorization. Link availability and use permissions vary by source.

The high-level stack is React and TypeScript for the editor, Python for the local service, Whisper for speech recognition, SQLite for saved projects, and FFmpeg for media.

The next areas of exploration are stronger discovery for footage with little dialogue, clearer source feedback, and more ways to tune captions and framing.

**Keevan Raj** leads product direction, design, research and validation, with AI assistance in implementation and debugging. [View the GitHub profile](https://github.com/KevBrad).

The workflow artwork is illustrative. The feature graphic combines details from the actual UI and render. The demonstration uses original slides and a synthetic reading of an original script. Its portfolio video is muted.

[Proprietary software and showcase notice](NOTICE.md)
