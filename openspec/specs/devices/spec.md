# devices Specification

## Purpose
Pi's sign-in says whose browser it is. Someone who signs in with their account just goes on, and a browser that anyone on the Pi's machine could have opened does not get the messages by itself.

## Requirements

### Requirement: Pi's sign-in says whose device it is
A browser SHALL be a device of the person it is signed in to Pi as. The server SHALL take the person, the sign-in and its kind from Pi, never from what a call says. A browser SHALL come in only with a key it has.

#### Scenario: Another one's name in a call
- **WHEN** a call names another person, device or sign-in than the caller's
- **THEN** the server goes by the caller's own

#### Scenario: Signed in anew
- **WHEN** the same browser signs in to Pi again
- **THEN** it is the same device as before

### Requirement: Signed in with an account
A browser signed in with an account, such as Radius, SHALL count at once, with nothing to press. So SHALL a contact's browser by an invite or a link of their own.

#### Scenario: A second device
- **WHEN** someone signs in with their account on a second device
- **THEN** it writes and reads what is new at once
- **AND** the old messages come as soon as a device of either person that has the key has this Pi open

### Requirement: Opened with a link
Any program on the Pi's machine can make a sign-in link of the owner's, so an owner's browser opened with a link SHALL wait: it shows no messages, says why, and offers to ask the owner's other devices. A device that counts SHALL show the question with Allow and Not me.

#### Scenario: Allowed
- **WHEN** the owner presses Allow on a device that counts
- **THEN** the waiting browser counts from then on and gets the messages

#### Scenario: Refused
- **WHEN** the owner presses Not me
- **THEN** the browser gets nothing, and may ask again

#### Scenario: It tries to let itself in
- **WHEN** a waiting browser allows itself while another device of the owner's counts
- **THEN** the server refuses it

### Requirement: The very first browser
A person's very first browser SHALL count, however it was opened, where they add a contact on it. Merely opening the Pi SHALL let no browser in that was opened with a link.

#### Scenario: Only a look
- **WHEN** a browser opened with a link opens the Pi or a conversation, and its person never had a device
- **THEN** it waits

### Requirement: No other device left
While none of the owner's devices counts, a waiting browser SHALL offer "Use this browser", and SHALL count once that is pressed. It SHALL NOT come in without the press.

#### Scenario: All other sign-ins ended
- **WHEN** the owner ended the sign-ins of all their other devices, and reloads the waiting browser
- **THEN** it still waits, and offers the button

### Requirement: Ending a sign-in ends the device
A device SHALL count only while its sign-in is there. Talk SHALL have no list of devices of its own: Pi's Sign-ins is the one place to end one.

#### Scenario: A lost laptop
- **WHEN** its sign-in is ended under Your settings, Sign-ins and security
- **THEN** nothing written afterwards opens on it
- **AND** what it had read before stays on it

### Requirement: A new device is said
Both people SHALL see a line in the conversation when one of them comes in on a new device, with the device's name, at the time it first counted. The line SHALL stay after that device's sign-in ended. A person's first device, and one from before the conversation, SHALL NOT be announced.

#### Scenario: One that waited
- **WHEN** a browser waited for a day and is allowed then
- **THEN** the line stands at the time it was allowed

### Requirement: A browser that keeps nothing
A browser that can't keep keys, such as a private window, SHALL say so instead of showing an empty page.

#### Scenario: Storage gives nothing back
- **WHEN** the browser stores a key and gives nothing back for it
- **THEN** Talk says that this browser can't keep the keys it needs

### Requirement: At most 50 devices
A person SHALL have at most 50 devices that count. One more SHALL be refused, with words that say what to do.

#### Scenario: The 51st
- **WHEN** a 51st browser signs in with the account
- **THEN** its page says to end a sign-in that is no longer needed
