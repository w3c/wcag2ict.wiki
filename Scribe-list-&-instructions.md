## Scribe list
The person at the top of the list will scribe for the next teleconference. If top person is not able to scribe, the second will scribe and name #1 remains at the top for next time. Once you have scribed, move your name to the bottom of the list.

Note: Task Force facilitators and AG WG Chair (liaison) and those who made have requested to not scribe are exempt from scribing.
* Bryan Trogdon
* Anastasia Lanz
* Bruce Bailey
* Devanshu Chandra
* Olivia Hogan-Stark
* Thorsten Katzmann
* Shadi Abou-Zahra
* Chris Loiselle
* Laura Miller
* Loïc Martínez Normand
* Phil Day
* Fernanda Bonnin

## No scribe list
The following are exempt from scribing:

* Chuck Adams
* Cara Henderson
* Mary Jo Mueller
* Mike Pluke
* Gregg Vanderheiden
* Shawn Thompson
* Daniel Montalvo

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
            <td>zakim, take up item 3</td>
            <td>Opens third agenda item.</td>
        </tr>
        <tr>
            <td>zakim, time speakers at 2 minutes <br /> Zakim, stop timing </td>
            <td>Starts a timer warnings for person currently in queue. <br /> Stops the timer warnings. </td>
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

### Ending a meeting
To end the meeting, use the following commands.

1. rrsagent, draft minutes 

    ***Note:*** Be sure this command completes correctly and RRSagent responds with the link to the minutes before dismissing zakim.
1. zakim, bye

<p>Then send the generated link to the minutes to the group public list: <strong>public-wcag2ict-tf@w3.org</strong></p>