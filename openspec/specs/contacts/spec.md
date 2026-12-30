# contacts Specification

## Purpose
The people someone works with stand in the sidebar under their chats, and a new one comes in by a link.

## Requirements

### Requirement: Contacts in the sidebar
A section "Contacts" SHALL list the reader's contacts under their chats, the one last talked to first. Someone who has no contacts and is not an owner of the Pi SHALL see no section.

#### Scenario: Something new was said
- **WHEN** a contact wrote something the reader has not read
- **THEN** a dot marks that contact's row until the reader has read it

#### Scenario: Not opened yet
- **WHEN** the contact has not opened the invite link yet
- **THEN** the row says "Invited"

### Requirement: Adding a contact
Only an owner of the Pi SHALL add contacts: someone who is on the Pi already, or someone new, by name and a link to send. Adding the first contact SHALL ask nothing else beforehand. Two people SHALL have one conversation, whoever adds the other.

#### Scenario: Someone who is on the Pi
- **WHEN** an owner adds a person of this Pi
- **THEN** the contact is there at once, without a link

#### Scenario: A contact already
- **WHEN** an owner adds someone they have a conversation with
- **THEN** it is refused, and says that this person is a contact already

#### Scenario: Not an owner
- **WHEN** someone who is not an owner asks the server to add a contact
- **THEN** it is refused

### Requirement: The invite link
The link SHALL work once, for seven days, and SHALL open that one conversation and nothing else on the Pi. Whoever opens it first SHALL become the contact, except its maker and anyone who holds Share at Global.

#### Scenario: Opened
- **WHEN** someone opens the link
- **THEN** they are the contact, and the conversation is theirs and the owner's

#### Scenario: Asked for again
- **WHEN** the owner asks for the link of a contact who is still invited
- **THEN** they get the same link, or a new one if it ran out or was used up

#### Scenario: A Pi without an address
- **WHEN** the Pi has no address others can open
- **THEN** the page says that the link works only on this device, and how to give the Pi an address

### Requirement: What a contact sees
A contact SHALL see the owner, their own conversation and the agent chats shared with them. Contacts SHALL NOT see each other in Talk, and another owner of the same Pi SHALL NOT get into a conversation that is not theirs.

#### Scenario: No agent chat shared
- **WHEN** a contact with no agent chat opens the Pi at its start
- **THEN** their conversation opens

### Requirement: Here now
"Here now" SHALL stand beside a contact's name while they have this Pi open on a device of theirs that counts.

#### Scenario: A browser that waits
- **WHEN** only a browser that waits to be allowed is open for that person
- **THEN** they are not shown as here

### Requirement: Removing a contact
Whoever added a contact SHALL be able to remove them. That SHALL delete the conversation for both, after a question. The question SHALL offer, ticked, to take them out of the agent chats shared with them.

#### Scenario: Removed with their chats
- **WHEN** the owner removes a contact and leaves the box ticked
- **THEN** messages, pictures and keys are gone, and the contact is out of the chats named there

#### Scenario: Still invited
- **WHEN** the owner removes a contact who has not opened the link
- **THEN** the link stops working
