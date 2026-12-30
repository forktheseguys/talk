# chat-sharing Specification

## Purpose
Bringing a contact into an agent chat is a drag and one press, and nothing is shared by accident.

## Requirements

### Requirement: Drag a contact onto a chat
A contact dragged from the sidebar onto an agent chat there SHALL open a popup with the contact filled in. A frame SHALL mark the chat it would go to. Only chats the person may share SHALL take the drop.

#### Scenario: Let go on a chat
- **WHEN** the owner lets a contact go on a chat they may share
- **THEN** the popup names the chat and the contact, and nothing is shared yet

#### Scenario: A chat they may not share
- **WHEN** the contact is dragged over such a chat, or a project
- **THEN** no frame shows, and a drop does nothing

### Requirement: Choose what they may do
The popup SHALL offer three roles: Watch, Take part and Work on it, which are Pi's Viewer, Participant and Editor. Each SHALL say what it lets them do, and on which machine. Take part SHALL be chosen at first. Nothing SHALL be shared before Share is pressed.

#### Scenario: Shared
- **WHEN** the owner presses Share
- **THEN** the contact has that role in that chat

#### Scenario: In the chat already
- **WHEN** the contact has a role in the chat
- **THEN** that role is chosen, and the button says Save

#### Scenario: An Admin of the chat
- **WHEN** the contact is an Admin of the chat
- **THEN** the popup says so and offers no role

### Requirement: Without a mouse
Share a chat… in a contact's menu SHALL list the chats the person may share, and SHALL open the same popup.

#### Scenario: On a phone
- **WHEN** the owner picks a chat from the list
- **THEN** the same popup opens for that chat
