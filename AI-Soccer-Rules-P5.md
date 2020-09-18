[Previous Page - Section 2 - Rules (4/9)](AI-Soccer-Rules-P4)
***

## Section 2 - RULES
### 7) Kick-off

A kick-off happens **at the beginning of each half** and **after a team made a goal**. In the kickoff, one team gets the ball ownership and initiates the game by the owner team’s F2 robot kicking the ball. Within a kick-off, **no robots except the ball owner team’s F2 robot can move** (F2 is allowed to move but not allowed to dribble) until one of following happens:

① The ball leaves the center circle.

① F2 robot touched the ball.

② 3 seconds have been passed without the ball leaving [the center circle](AI-Soccer-Rules-P1).

If the ball is passed to F2’s opponent team field, the game is restarted in a defensive cornerkick to the opponent team.

<p align="center"><img src="https://github.com/aisoccer/aisoccer_manual/blob/master/images/kickoff.png" width="800"></img><br><b>Kick-off Formation (Ball Owner: Team A)</b></p>

<table>
  <tr>
    <td align="center" colspan="5"><b>Kick-off Formation Positions and Orientations</b></td>
  </tr>
  <tr>
    <td></td>
    <td align="center" colspan="2"><b>Team A<br>Ball Owner</b></td>
    <td align="center" colspan="2"><b>Team B<br>Not Ball Owner</b></td>
  </tr>
  <tr>
    <td align="center"><b>GK</b></td>
    <td align="center">(-4.94, 0.0)</td>
    <td align="center">0</td>
    <td align="center">(4.94, 0.0)</td>
    <td align="center">π</td>
  </tr>
  <tr>
    <td align="center"><b>D1</b></td>
    <td align="center">(-2.925, 1.3)</td>
    <td align="center">0</td>
    <td align="center">(2.925, -1.3)</td>
    <td align="center">π</td>
  </tr>
  <tr>
    <td align="center"><b>D2</b></td>
    <td align="center">(-2.925, -1.3)</td>
    <td align="center">0</td>
    <td align="center">(2.925, 1.3)</td>
    <td align="center">π</td>
  </tr>
  <tr>
    <td align="center"><b>F1</b></td>
    <td align="center">(-2.145, 0)</td>
    <td align="center">0</td>
    <td align="center">(2.145, -0.247)</td>
    <td align="center">π</td>
  </tr>
  <tr>
    <td align="center"><b>F2</b></td>
    <td align="center">(0.52, 0)</td>
    <td align="center">π</td>
    <td align="center">(2.145, 0.247)</td>
    <td align="center">π</td>
  </tr>
  <tr>
    <td align="center"><b>Soccer Ball</b></td>
    <td align="center" colspan="4">(0, 0)</td>
  <tr>
</table>

**In case when Team B is the ball owner, the positions and orientations will be rotated by π with two team’s roles swapped.**

***
[Next Page - Section 2 - Rules (6/9)](AI-Soccer-Rules-P6)