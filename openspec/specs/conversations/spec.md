# conversations Specification

## Purpose
Two people write to each other beside their work, with code, links and pictures, and nothing they wrote gets lost without a word.

## Requirements

### Requirement: What a message holds
A message SHALL hold up to 20,000 characters of text and up to 10 pictures. Inline code and fenced code SHALL be drawn as code, and web addresses as links. Everything else SHALL be shown as it was typed.

#### Scenario: Too long
- **WHEN** someone sends a longer text
- **THEN** it is not sent, stays in the field, and the page says how long it is and how long it may be

### Requirement: Pictures
A picture SHALL be pasted, dropped or picked with +. PNG, JPEG, GIF and WebP up to 10 MB each SHALL be accepted. Pressed, a picture SHALL show whole.

#### Scenario: Too large, or another file
- **WHEN** someone adds a larger picture, or a file that is no such picture
- **THEN** it is not added, and the page says why

#### Scenario: One that didn't come
- **WHEN** a picture can't be fetched or opened
- **THEN** its place says so and offers to try again

### Requirement: Links to agent chats
An address of this Pi that names an agent chat SHALL show the chat's name to a reader who may open it, and "A chat not shared with you" to one who may not. A reader who may share the chat SHALL be offered to share it with the other person, while that one can't open it.

#### Scenario: Another site
- **WHEN** an address looks like one of this Pi's but belongs to another site
- **THEN** it stays a plain link

### Requirement: Sending
Messages SHALL arrive in the order they were written, each one once. One on its way SHALL say so. One that could not be sent SHALL stay in place as "Not sent", with Try again and Delete.

#### Scenario: Left while a picture goes up
- **WHEN** the writer opens another page of the Pi while a picture is on its way, and comes back
- **THEN** the message is still shown as on its way, and ends as sent or not sent, once

#### Scenario: Deleted
- **WHEN** the writer deletes a message that was not sent
- **THEN** it is never sent, also if an earlier try was still under way

#### Scenario: Both write at once
- **WHEN** both people, or two devices of one, send at the same moment
- **THEN** every message arrives once, in the same order for everyone

### Requirement: Reading back
The newest 50 messages SHALL load first, and older ones as the reader scrolls up. Days SHALL be divided.

#### Scenario: A long conversation
- **WHEN** the reader scrolls to the top
- **THEN** the messages before are added in their order

### Requirement: Unread
What was said SHALL count as read once a reader had it on a page they look at. A message their device can't open yet SHALL NOT count as read.

#### Scenario: Can't be read here yet
- **WHEN** a new device shows a message it has no key for
- **THEN** that message stays unread, on all of the reader's devices

### Requirement: What can't be shown is said
A message that can't be shown SHALL keep its place and say why. It SHALL NOT be left out.

#### Scenario: No key yet
- **WHEN** this device has no key for a message yet
- **THEN** its place says that it can't be read here yet, and what will bring it
- **AND** the message shows by itself once the key is there

#### Scenario: Changed
- **WHEN** a message doesn't open with its key
- **THEN** its place says so

### Requirement: What was being written stays
What someone typed SHALL still be in the field when they come back to the conversation on the same page.

#### Scenario: A look elsewhere
- **WHEN** someone types half a message, opens an agent chat and comes back
- **THEN** the half message is there
