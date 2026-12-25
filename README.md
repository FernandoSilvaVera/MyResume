# Fernando Silva Vera

[Read my CV](CV.md) · [Live site](https://cv.fernandosilvavera.com/) · [Resume engine](https://github.com/FernandoSilvaVera/Resume)

An agent manages this public profile through a single CV.md. Keep private notes and applications elsewhere.

```mermaid
flowchart LR
  A[CV.md] --> C[Resume]
  B[Images] --> C
  C --> D[Website]
  C --> E[PDF downloads]
```

| Path | Purpose |
| --- | --- |
| [CV.md](CV.md) | Profile, experience, projects, sidebar and activity |
| [static](static/) | Public images, icons and existing downloads |
| [versions.html](versions.html) | Links to previously published editions |
| [AGENTS.md](AGENTS.md) | Editing and review instructions |

## Update this CV

Open this profile and Resume in the same agent workspace. Use a prompt like this one.

```text
Read both AGENTS.md files. Use Resume's cv-profile skill to update
only [section] in this CV.md with [confirmed facts]. Preserve the
Spanish text, dates, links and unrelated entries. Validate and show
the local preview and diff. Keep the changes local for review.
```

For feedback only, ask the agent to use [cv-review](https://github.com/FernandoSilvaVera/Resume/blob/master/.agents/skills/cv-review/SKILL.md) and leave the document unchanged.

## Create your own CV

Start with the [Resume prompts](https://github.com/FernandoSilvaVera/Resume#readme) and ask the [creation skill](https://github.com/FernandoSilvaVera/Resume/blob/master/.agents/skills/cv-create/SKILL.md) for a blank profile. This repository illustrates the [format](https://github.com/FernandoSilvaVera/Resume/blob/master/docs/architecture/markdown.md) with a real public CV. Keep your own data in a separate folder.

## Editions

[versions.html](versions.html) owns the Spanish labels. Resume replaces `{{primaryLink}}` with link attributes and versions each local PDF URL. Keep filenames free of cache keys. The primary link opens the CV until all downloads are ready.

## Agent checks

For this public example, the agent verifies the MyResume checkout and its revision. With both repositories side by side, it sets `RESUME_LOCAL_PATH=../MyResume` in Resume's ignored `.env`. It runs `npm run cv:validate` and `npm run build` from Resume with Node 22 and checks identity, section order and links. See [source selection](https://github.com/FernandoSilvaVera/Resume/blob/master/docs/architecture/sources.md) and [release checks](https://github.com/FernandoSilvaVera/Resume/blob/master/docs/deployment/README.md).
