## Scribe list
The person at the top of the list will scribe for the next teleconference. If top person is not able to scribe, the second will scribe and name #1 remains at the top for next time. Once you have scribed, move your name to the bottom of the list.

Note: Chairs and AG WG Chair (liaison) are exempt from scribing.
* Shadi Abou-Zahra
* Bruce Bailey
* Gregg Vanderheiden
* Shawn Thompson
* Fernanda Bonnin
* Bryan Trogdon
* Devanshu Chandra
* Chris Loiselle
* Olivia Hogan-Stark
* Thorsten Katzmann
* Anastasia Lanz
* Laura Miller

## Instructions
### Tips for Scribing
When it's your turn to scribe at a meeting:
* Scribe the gist of what is being said, not word-for-word. 
* Take down who is speaking by including their IRC nickname. Example: <strong>suzieq: Scribing is easy.</strong>
* Write down if there's general agreement within the group. Example: <strong>General agreement that scribing is easy.</strong>

### IRC Commands for Scribing
Here's some common scribe commands for you to use.
<table>
    <thead>
        <tr>
            <th>Command</th>
            <th>Usage</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>scribe+ <strong>your-irc-nickname</strong></td>
            <td>Add yourself as a meeting scribe.</td>
        </tr>
        <tr>
            <td>zakim, next item</td>
            <td>Opens the next agenda item.</td>
        </tr>
        <tr>
            <td>TOPIC: <strong>Some new topic</strong></td>
            <td>Creates a new linkable topic in the minutes. Used for topics introduced outside of the agenda items.</td>
        </tr>
        <tr>
            <td>s/X/Y</td>
            <td>Substitutes text X with text Y. Used to make corrections. Example: s/teh/the replaces the most recent occurrence of teh with the.</td>
        </tr>
        <tr>
            <td>ACTION: <strong>irc-nickname</strong> to <strong>Task to do</strong> - [due <strong>date</strong>]</td>
            <td>Creates an action item and assigns an action number for the tracker.</td>
        </tr>
        <tr>
            <td>close action-<strong>number</strong></td>
            <td>Closes the action with that number. Example: <strong>close action-2</strong></td>
        </tr>
        <tr>
            <td>RESOLUTION: <strong>Group consensus to be noted in the minutes.</strong></td>
            <td>Creates a linkable decision to add to our Decisions page.</td>
        </tr>
    </tbody>
</table>

### Queue management
<table>
    <thead>
        <tr>
            <th>Command</th>
            <th>Usage</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>q+</td>
            <td>Add yourself to the queue</td>
        </tr>
        <tr>
            <td>q+ to <strong>Text reminder of your choice</strong></td>
            <td>Add yourself to the queue and displays the text reminder when you're acknowledged. Example: q+ to bring up this important thought I have</td>
        </tr>
        <tr>
            <td>q-</td>
            <td>Remove yourself from the queue</td>
        </tr>
        <tr>
            <td>q?</td>
            <td>List who is in the queue</td>
        </tr>
        <tr>
            <td>ack <strong>irc-nickname</strong></td>
            <td>Acknowledges the person using the nickname and removes them from the queue.  SHORTCUT: You can type the first few letters of the irc nickname but be sure that they are a unique sequence for the list of people attending.</td>
        </tr>
    </tbody>
</table>

### Other useful commands
<table>
    <thead>
        <tr>
            <th>Command</th>
            <th>Usage</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>present+</td>
            <td>Meeting minutes will list you as present.</td>
        </tr>
        <tr>
            <td>/me <strong>Text you want to show up in IRC</strong></td>
            <td>This text shows in IRC chat, but does not get added to the meeting minutes.</td>
        </tr>
    </tbody>
</table>

### Ending a meeting
To end the meeting, use the following commands.

1. zakim, bye
1. rrsagent, make minutes

<p>Then send the generated link to the minutes to the group public list: <strong>public-wcag2ict-tf@w3.org</strong></p>