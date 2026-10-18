# Import SoulMap AI into Claude.ai

## 1. Download the Latest Release

Open the official [SoulMap AI Releases](https://github.com/tuanductran/soulmap-ai/releases) page and download the prebuilt artifact from the latest release.

Choose the file based on your intended use:

- **`soulmap-ai.skill`**: for Claude.ai Custom Skills.
- **`soulmap-ai.zip`**: for extracting SoulMap AI knowledge files or importing them into Claude Projects.

Do not download the source code archive unless you intend to work with the repository.

## 2. Upload to Claude.ai

### Custom Skills

1. Open Claude.ai.
2. Go to **Customize → Skills**.
3. Select **Upload a skill**.
4. Upload `soulmap-ai.skill` from the release you downloaded.
5. Enable the Skill after uploading.

If the upload dialog requires a `.zip` extension, follow the instructions in the upload interface.

### Claude Projects

1. Download `soulmap-ai.zip`.
2. Extract the archive.
3. Upload `SKILL.md`, `SOULMAP.md`, and the relevant Markdown files under `skills/` to your Project knowledge.

## 3. Verify the Import

Start a conversation and test SoulMap AI with a reflective question. Check that it follows its intended approach and safety boundaries.

A successful upload confirms that the package was accepted; it does not guarantee that every supporting knowledge file will be applied in every response.

## For Developers

End users should download the prebuilt artifacts from [GitHub Releases](https://github.com/tuanductran/soulmap-ai/releases). They do not need to clone the repository or run build commands.

Developers who need to build the artifacts from source can follow [`docs/operations/UPLOAD.md`](https://github.com/tuanductran/soulmap-ai/blob/main/docs/operations/UPLOAD.md).

## Official Documentation

- [Use Skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)
- [How to Create Custom Skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills)