# Agent instructions

## Prompt archive

After each turn, append a summary of the conversation to a file under `doc/prompt/`.

Each entry contains:

- the user's prompt
- the assistant's final response
- a brief list of files edited or commands run

File rules:

- Use a separate archive file for each new conversation. Later turns of the same conversation append to that conversation's file.
- Prefix the file name with a numeric sequence, followed by a short topic: `01-<topic>.md`, `02-<topic>.md`, and so on. A new conversation takes the highest existing number plus one.
