# Import SoulMap AI into ChatGPT

## 1. Download SoulMap AI

Open the official [SoulMap AI Releases](https://github.com/tuanductran/soulmap-ai/releases) page and download `soulmap-ai.zip` from the latest release.

The release artifact is prebuilt. You do not need to clone the repository or run build commands.

This guide covers uploading files to an individual conversation. That does not create a Custom GPT or configure its knowledge. For Custom GPT setup, follow the canonical [ChatGPT integration instructions](https://github.com/tuanductran/soulmap-ai/blob/main/docs/integrations/README.md#chatgpt-custom-gpt).

## 2. Upload the ZIP to ChatGPT

1. Open [ChatGPT](https://chatgpt.com/).
2. Start a new conversation.
3. Attach `soulmap-ai.zip` using the attachment menu.
4. Ask ChatGPT to inspect the archive, explore its structure, read the relevant files, and answer questions based on their contents.

You can try uploading the ZIP directly. ChatGPT may be able to inspect and read files inside the archive, depending on the available tools and execution environment.

### Recommended First Prompt

After uploading the ZIP, use this prompt:

> Inspect the uploaded `soulmap-ai.zip` archive. Explore its actual contents and identify the files you can access and read. Summarize the directory structure, explain SoulMap AI's core principles, and identify the main knowledge files. Do not claim to have read files you could not access. Distinguish information verified from the archive from information inferred or obtained from external sources.

## 3. Ask Questions About SoulMap AI

Once ChatGPT has inspected the files, ask questions such as:

- What are SoulMap AI's core principles?
- How does SoulMap AI distinguish psychological knowledge from spiritual traditions?
- Which Markdown files define its behavior and safety boundaries?
- Answer my question using the uploaded SoulMap AI knowledge files.
- Identify which statements are directly supported by the files and which require external verification.

For repository-specific questions, ask ChatGPT to cite the relevant file paths and quote or summarize the supporting passages.

## 4. Verify That the Files Were Read

Uploading an archive does not automatically prove that ChatGPT has inspected every file inside it.

To verify the import:

1. Ask ChatGPT to list the files it actually accessed.
2. Select a specific Markdown file and ask for a summary of its contents.
3. Ask a question whose answer depends on that file.
4. Check whether the answer is consistent with the source.

If ChatGPT cannot open or inspect the ZIP, extract it on your computer and upload the relevant Markdown files individually. For large archives, work with manageable groups of files.

## 5. Frequently Asked Questions (FAQ)

### Can I upload a ZIP directly to ChatGPT?

You can try attaching the ZIP directly. Some ChatGPT workflows can inspect archives, but ZIP is not explicitly listed among the supported file formats in OpenAI's standard file-upload documentation. Results may vary.

### Why can ChatGPT read my ZIP even though ZIP is not listed as a supported format?

An available processing tool or execution environment may be able to inspect and extract the archive. This does not mean ZIP is a universally supported upload format or that every ChatGPT conversation has the same capabilities.

### Does uploading the ZIP mean ChatGPT has read every file?

No. ChatGPT may inspect only part of the archive, encounter inaccessible files, or rely on a limited selection of content. Ask it to identify the files it actually accessed and verify important answers against the source.

### What should I do if ChatGPT cannot read the ZIP?

Extract the archive and upload the relevant `.md` files individually. You can also divide a large knowledge collection into smaller groups.

### Can I ask questions about specific Markdown files?

Yes, if ChatGPT can access the relevant file. Include its relative path in your question and ask for evidence from the file rather than an unsupported general answer.

### Does this turn SoulMap AI into a permanent ChatGPT Custom GPT?

No. Uploading files to a conversation provides context for that conversation; it does not, by itself, create a Custom GPT or guarantee that the knowledge will remain available in future conversations.

### Can ChatGPT verify information outside the archive?

ChatGPT can use web search when that capability is available and enabled. Ask it to distinguish the archive's contents from external information and provide sources for claims verified online.

## 6. Official References

- [ChatGPT](https://chatgpt.com/)
- [OpenAI: File Uploads FAQ](https://help.openai.com/en/articles/8555545-file-uploads-faq)
- [OpenAI: Uploading files and audio to ChatGPT](https://help.openai.com/en/articles/8555545-uploading-files-and-audio-to-chatgpt)
- [SoulMap AI Releases](https://github.com/tuanductran/soulmap-ai/releases)
