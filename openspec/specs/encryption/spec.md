# encryption Specification

## Purpose
Whoever only looks finds nothing to read: not in Pi's store or its backups, not on the wire, not as an agent. What this does not protect from is said as plainly.

## Requirements

### Requirement: Sealed before it leaves the browser
Messages, pictures and conversation keys SHALL leave a browser only encrypted. Pi's server SHALL hold nothing it can open.

#### Scenario: Pi's files searched
- **WHEN** someone searches everything the server keeps for words of a conversation
- **THEN** they find none

### Requirement: Each device has its own key
A browser SHALL make one P-256 key pair, whose private half its own scripts can't read out, and keep it. A conversation key SHALL be sealed for each device that counts with HPKE (RFC 9180): base mode, DHKEM(P-256, HKDF-SHA256), HKDF-SHA256, AES-256-GCM.

#### Scenario: The published vector
- **WHEN** Talk opens the published test vector of this suite
- **THEN** it reads the published text

#### Scenario: After a reload
- **WHEN** the page is loaded again, in Chromium or in WebKit
- **THEN** the browser has the same pair, and reads what it read before

### Requirement: What a message is bound to
Messages and pictures SHALL be encrypted with AES-256-GCM under the conversation's key. A message SHALL be bound to its conversation, key, id and writer, and a picture to its conversation, key and id.

#### Scenario: Moved or changed
- **WHEN** a message is changed in the store, or put under another writer or into another conversation
- **THEN** it doesn't open, and its place says so

### Requirement: Keys reach new devices
Every page of either person SHALL seal the keys it has for each device that counts and lacks them, also with no conversation on screen.

#### Scenario: All of one person's devices are gone
- **WHEN** someone comes back on a new device, and the other person has this Pi open
- **THEN** the old messages can be read on the new device

#### Scenario: Nobody has the key any more
- **WHEN** neither of the two has a device with the key
- **THEN** the old messages can't be read any more, and new ones can still be written

### Requirement: A new key when a device is gone
A message SHALL go out only under the newest key, and only while everyone that key is sealed for counts. Otherwise the sending page SHALL make a new key first. The server SHALL refuse a message under any other key.

#### Scenario: A sign-in ends while a picture goes up
- **WHEN** a device's sign-in ends while a message is on its way
- **THEN** the message goes out under a new key, which that device doesn't get

#### Scenario: Two pages make a key at once
- **WHEN** two pages make the next key at the same moment
- **THEN** one of them counts, and both people go on with it

### Requirement: Nobody else is let in
Only the two people of a conversation SHALL reach it. Agents and their sessions, other people on the Pi, other owners among them, SHALL be refused. No agent SHALL have a tool for Talk.

#### Scenario: Someone from a shared chat
- **WHEN** a person who shares an agent chat with one of the two asks for the conversation
- **THEN** the server refuses them

### Requirement: The limits are said
The README SHALL say that whoever sets out to change Pi's store, its files or Talk's code is not kept out, that the server knows who talks to whom and when, that it could leave out, delay or reorder messages, and that nobody outside has audited the design.

#### Scenario: A change that protects less
- **WHEN** a change makes one of the README's claims untrue
- **THEN** the README is changed with it
