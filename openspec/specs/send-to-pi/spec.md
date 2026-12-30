# send-to-pi Specification

## Purpose
A message of a conversation can be passed on to an agent, only on purpose, and only the words the sender chose.

## Requirements

### Requirement: Pass a message on
Send to Pi… beside a message SHALL let the reader pick an agent chat they may write in, change the text, and send it there as their own message. The text SHALL start with who wrote it, quoted. Only that text SHALL go. A reader with no chat to write in SHALL NOT be offered it.

#### Scenario: Sent
- **WHEN** the reader changes the text and presses Send
- **THEN** the agent chat gets the changed text as the reader's message, once
- **AND** nothing else of the conversation goes with it

#### Scenario: No right to write there
- **WHEN** the reader may no longer write in the chosen chat
- **THEN** the server refuses it, and the page says so

### Requirement: Say who can read it
The sheet SHALL say that the agent, its model and everyone in that chat can read what is sent.

#### Scenario: Before sending
- **WHEN** the sheet is open
- **THEN** those words stand above the Send button
