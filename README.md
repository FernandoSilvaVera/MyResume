# Fernando Silva Vera

[Read my CV](CV.md) · [Live site](https://cv.fernandosilvavera.com/) · [Resume engine](https://github.com/FernandoSilvaVera/Resume)

This public repository is a working example of a single Markdown profile. Keep private notes and applications elsewhere.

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

## Work locally

Clone Resume and MyResume side by side. Use Node 22. In Resume, run the following commands, one at a time.

```sh
npm run cv:validate -- --profile ../MyResume
npm run editor -- --profile ../MyResume
```

The editor updates the local working copy. Review the diff before pushing. For release builds, set `RESUME_LOCAL_PATH=../MyResume` in the engine's ignored `.env` and follow the [release guide](https://github.com/FernandoSilvaVera/Resume/blob/master/docs/deployment/README.md).

To start your own profile, copy the [fictional example](https://github.com/FernandoSilvaVera/Resume/blob/master/profiles/example/CV.md). Use your own identity, assets and contact details.
