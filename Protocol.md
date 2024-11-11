# Introduction

> ⚠️ This page is a bit outdated (encryption process)

In AziPluginMessaging, the packets are communicated using plugin messages (as the plugin name indicates).

## Definitions

### Player

<table>
    <thead>
        <tr>
            <th>Field Name</th>
            <th>Field Type</th>
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>UUID</td>
            <td>String</td>
            <td></td>
        </tr>
        <tr>
            <td>Has Username?</td>
            <td>Boolean</td>
            <td>If false, the next field is not present.</td>
        </tr>
        <tr>
            <td>Username</td>
            <td>String</td>
            <td></td>
        </tr>
    </tbody>
</table>

## Packets

All packets are sent **encrypted** except for Encryption Request (Proxybound) and Encryption Response (Serverbound).

The encryption process:
1. Player joins the server
2. Server generates a key pair and a challenge token
3. S→P: [Encryption Request](#encryption-request)
4. P→S: Proxy generates a key pair, and sends [Encryption Response](#encryption-response)
5. Server validates the response, and both enable encryption

### Proxybound

#### Encryption Request

<table>
    <thead>
        <tr>
            <th>Packet ID</th>
            <th>Bound To</th>
            <th>Field Name</th>
            <th>Field Type</th>
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=99>0x00</td>
            <td rowspan=99>Proxy</td>
            <td>Challenge Token</td>
            <td>String</td>
            <td>Challenge token to respond back to the server.</td>
        </tr>
        <tr>
            <td>Public Key</td>
            <td>String</td>
            <td>Public key of the server</td>
        </tr>
    </tbody>
</table>

#### Set Rank

Sets the player's current rank on the server. If the player has multiple ranks, all other ranks will be removed.

Any groups that are not in the `rank` track will be denied.

<table>
    <thead>
        <tr>
            <th>Packet ID</th>
            <th>Bound To</th>
            <th>Field Name</th>
            <th>Field Type</th>
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=99>0x02</td>
            <td rowspan=99>Proxy</td>
            <td>Rank</td>
            <td>String</td>
            <td>Rank group name (this must be present in the `rank` track)</td>
        </tr>
        <tr>
            <td>Target</td>
            <td>Player</td>
            <td></td>
        </tr>
    </tbody>
</table>

#### Give Gaming Sara

Grants `gamingsara` rank to the player. This action is irreversible.

<table>
    <thead>
        <tr>
            <th>Packet ID</th>
            <th>Bound To</th>
            <th>Field Name</th>
            <th>Field Type</th>
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=99>0x03</td>
            <td rowspan=99>Proxy</td>
            <td>Target</td>
            <td>Player</td>
            <td></td>
        </tr>
    </tbody>
</table>

#### Give Sara

Grants `(amount)sara` rank to the player. This action is irreversible.

Possible values of `amount` (hardcoded):
- 100
- 500
- 1000
- 2000
- 5000
- 10000

<table>
    <thead>
        <tr>
            <th>Packet ID</th>
            <th>Bound To</th>
            <th>Field Name</th>
            <th>Field Type</th>
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=99>0x04</td>
            <td rowspan=99>Proxy</td>
            <td>Amount</td>
            <td>Int</td>
            <td>See above</td>
        </tr>
        <tr>
            <td>Target</td>
            <td>Player</td>
            <td></td>
        </tr>
    </tbody>
</table>

#### Toggle Gaming Sara

Toggles whether the `gamingsara` should be shown.

<table>
    <thead>
        <tr>
            <th>Packet ID</th>
            <th>Bound To</th>
            <th>Field Name</th>
            <th>Field Type</th>
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=99>0x05</td>
            <td rowspan=99>Proxy</td>
            <td>Target</td>
            <td>Player</td>
            <td></td>
        </tr>
    </tbody>
</table>

#### Toggle Sara (Hide)

Toggles whether the sara rank should be hidden (in global).

<table>
    <thead>
        <tr>
            <th>Packet ID</th>
            <th>Bound To</th>
            <th>Field Name</th>
            <th>Field Type</th>
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=99>0x06</td>
            <td rowspan=99>Proxy</td>
            <td>Target</td>
            <td>Player</td>
            <td></td>
        </tr>
    </tbody>
</table>

#### Toggle Sara (Show)

Toggles whether the sara rank should be shown (in rankable servers).

<table>
    <thead>
        <tr>
            <th>Packet ID</th>
            <th>Bound To</th>
            <th>Field Name</th>
            <th>Field Type</th>
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=99>0x07</td>
            <td rowspan=99>Proxy</td>
            <td>Target</td>
            <td>Player</td>
            <td></td>
        </tr>
    </tbody>
</table>

#### Set Prefix

<table>
    <thead>
        <tr>
            <th>Packet ID</th>
            <th>Bound To</th>
            <th>Field Name</th>
            <th>Field Type</th>
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=99>0x08</td>
            <td rowspan=99>Proxy</td>
            <td>Target</td>
            <td>Player</td>
            <td></td>
        </tr>
        <tr>
            <td>Global</td>
            <td>Boolean</td>
            <td>Set to true for global prefix, false for local prefix</td>
        </tr>
        <tr>
            <td>Prefix</td>
            <td>String</td>
            <td>(New) prefix to set</td>
        </tr>
    </tbody>
</table>

#### Clear Prefix

<table>
    <thead>
        <tr>
            <th>Packet ID</th>
            <th>Bound To</th>
            <th>Field Name</th>
            <th>Field Type</th>
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=99>0x09</td>
            <td rowspan=99>Proxy</td>
            <td>Target</td>
            <td>Player</td>
            <td></td>
        </tr>
        <tr>
            <td>Global</td>
            <td>Boolean</td>
            <td>Set to true for global prefix, false for local prefix</td>
        </tr>
        <tr>
            <td>All</td>
            <td>Boolean</td>
            <td>Whether to remove ALL (including prefixes from global, other servers) prefix. When set to true, this field overrides the Global field.</td>
        </tr>
    </tbody>
</table>

#### Give Nitro Sara

<table>
    <thead>
        <tr>
            <th>Packet ID</th>
            <th>Bound To</th>
            <th>Field Name</th>
            <th>Field Type</th>
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=99>0x0A</td>
            <td rowspan=99>Proxy</td>
            <td>Target</td>
            <td>Player</td>
            <td></td>
        </tr>
        <tr>
            <td>Time</td>
            <td>Integer</td>
            <td></td>
        </tr>
        <tr>
            <td>Unit</td>
            <td>String</td>
            <td>Enum name of `java.util.concurrent.TimeUnit`</td>
        </tr>
    </tbody>
</table>

#### Toggle Nitro Sara

<table>
    <thead>
        <tr>
            <th>Packet ID</th>
            <th>Bound To</th>
            <th>Field Name</th>
            <th>Field Type</th>
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=99>0x0B</td>
            <td rowspan=99>Proxy</td>
            <td>Target</td>
            <td>Player</td>
            <td></td>
        </tr>
    </tbody>
</table>

#### Check Rank Expiration

<table>
    <thead>
        <tr>
            <th>Packet ID</th>
            <th>Bound To</th>
            <th>Field Name</th>
            <th>Field Type</th>
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=99>0x0C</td>
            <td rowspan=99>Proxy</td>
            <td>Target</td>
            <td>Player</td>
            <td></td>
        </tr>
        <tr>
            <td>Rank</td>
            <td>String</td>
            <td>Only `nitro` and `changenitro` is supported at this moment.</td>
        </tr>
    </tbody>
</table>

#### Punish

<table>
    <thead>
        <tr>
            <th>Packet ID</th>
            <th>Bound To</th>
            <th>Field Name</th>
            <th>Field Type</th>
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=99>0x0D</td>
            <td rowspan=99>Proxy</td>
            <td>Target</td>
            <td>Player</td>
            <td></td>
        </tr>
        <tr>
            <td>Sender</td>
            <td>Player</td>
            <td>Set to null UUID (`new UUID(0, 0)`) for console</td>
        </tr>
        <tr>
            <td>Punishment Type</td>
            <td>String</td>
            <td>One of: BAN, TEMP_BAN, IP_BAN, TEMP_IP_BAN, MUTE, TEMP_MUTE, IP_MUTE, TEMP_IP_MUTE, WARNING, CAUTION, KICK, REVERT_PUNISHMENT</td>
        </tr>
        <tr>
            <td>Reason</td>
            <td>String</td>
            <td></td>
        </tr>
        <tr>
            <td>Time</td>
            <td>Integer</td>
            <td></td>
        </tr>
        <tr>
            <td>Temporary</td>
            <td>Boolean</td>
            <td>If false (permanent), the next field is not present.</td>
        </tr>
        <tr>
            <td>Time Unit</td>
            <td>String</td>
            <td>java.util.concurrent.TimeUnit</td>
        </tr>
    </tbody>
</table>

### Serverbound

#### Encryption Response

The proxy sends the response packet after the request packet was received.

<table>
    <thead>
        <tr>
            <th>Packet ID</th>
            <th>Bound To</th>
            <th>Field Name</th>
            <th>Field Type</th>
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=99>0x00</td>
            <td rowspan=99>Server</td>
            <td>Challenge Token</td>
            <td>String</td>
            <td>Challenge token from Encryption Request packet. The encryption response fails if this does not match.</td>
        </tr>
        <tr>
            <td>Public Key</td>
            <td>String</td>
            <td>Public key of the proxy.</td>
        </tr>
    </tbody>
</table>

#### Action Response

Sends a message to the player.

<table>
    <thead>
        <tr>
            <th>Packet ID</th>
            <th>Bound To</th>
            <th>Field Name</th>
            <th>Field Type</th>
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=99>0x02</td>
            <td rowspan=99>Server</td>
            <td>UUID</td>
            <td>String</td>
            <td>UUID of the player to send message to.</td>
        </tr>
        <tr>
            <td>Message</td>
            <td>String</td>
            <td>Legacy formatted message. Can contain section (\u00a7) character.</td>
        </tr>
    </tbody>
</table>

#### Check Rank Expiration

<table>
    <thead>
        <tr>
            <th>Packet ID</th>
            <th>Bound To</th>
            <th>Field Name</th>
            <th>Field Type</th>
            <th>Notes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=99>0x03</td>
            <td rowspan=99>Server</td>
            <td>UUID</td>
            <td>Player</td>
            <td></td>
        </tr>
        <tr>
            <td>Rank</td>
            <td>String</td>
            <td></td>
        </tr>
        <tr>
            <td>Expires At</td>
            <td>Long</td>
            <td></td>
        </tr>
    </tbody>
</table>
