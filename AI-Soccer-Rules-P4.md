[Previous Page - Section 2 - Rules (3/9)](AI-Soccer-Rules-P3)
***

## Section 2 - RULES
### 5) Fouls

AI Soccer defines three types of fouls. 

These rules are to prevent the defending team from totally blocking the goal or the attacking team from pushing the ball to the goal by multiple robots.

**5-1. [Penalty Area](AI-Soccer-Rules-P1) Foul by Defense**

**The team defending the goal near the penalty area (i.e. team on left in left penalty area) can only have three robots inside that penalty area at the same time when the ball is located inside that penalty area.** If four or more robots are in that penalty area, the game will proceed to [a penalty kick](AI-Soccer-Rules-P7#9-penalty-kick). The offense team will get the ball ownership. This rule is to prevent the defending team from totally blocking the goal.

**5-2. [Penalty Area](AI-Soccer-Rules-P1) Foul by Offense**

**The team attacking the goal near the penalty area (i.e. team on right in left penalty area) can only have two robots inside that penalty area at the same time when the ball is located inside that penalty area.** If three or more robots are in that penalty area, the game will proceed to [a goal kick](AI-Soccer-Rules-P8#10-goal-kick). The defense team will get the ball ownership. This rule is to prevent the attacking team from pushing the ball to the goal by multiple robots.

**5-3. [Goal Area](AI-Soccer-Rules-P1) Foul by Offense**

**If a robot stays inside the opponent's goal area for more than 1 second, the robot will be relocated to a designated position listed in table below. Also, the offense team's goalkeeper will be [sent out](AI-Soccer-Rules-P9#12-robot-send-out) from the field for 5 seconds as a penalty.** This rule is to prevent the attacking team from nullifying the opponent goalkeeper by pushing the goalkeeper consistently.

<!-- 
<p align="center"><img src="https://github.com/aisoccer/aisoccer_manual/blob/master/images/default.png" width="800"></img><br><b>Robot Relocation Positions and Orientations</b></p> -->

<table>
  <tr>
    <td align="center" colspan="5"><b>Robot Relocation Coordinates</b></td>
  </tr>
  <tr>
    <td></td>
    <td align="center" colspan="2"><b>Team A</b></td>
    <td align="center" colspan="2"><b>Team B</b></td>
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
    <td align="center">(-2.145, 0.247)</td>
    <td align="center">0</td>
    <td align="center">(2.145, -0.247)</td>
    <td align="center">π</td>
  </tr>
  <tr>
    <td align="center"><b>F2</b></td>
    <td align="center">(-2.145, -0.247)</td>
    <td align="center">0</td>
    <td align="center">(2.145, 0.247)</td>
    <td align="center">π</td>
  </tr>
</table>

### 6) Ball Out

Sometimes, the soccer ball can leave the soccer field through [sides of the goals](AI-Soccer-Rules-P1). When the ball leaves the soccer field, the game will proceed to either [a goal kick](AI-Soccer-Rules-P8#10-goal-kick) or [a corner kick](AI-Soccer-Rules-P6#8-corner-kick). The ball ownership in the corner kick or the goal kick is determined as follows:

① The robots that touched the ball last before the ball out are counted (sometimes two or more robots touching the ball last can happen) and **the team with less number of robots counted will get the ball ownership**.

② If the number of robots is the same, **the team with their goal located on the direction where the ball has left the field will get the ball ownership**.

If the ball owner is the team with their goal located on the direction where the ball has left the field, the game will proceed to [a goal kick](AI-Soccer-Rules-P8#10-goal-kick). Otherwise, the game will proceed to [a corner kick](AI-Soccer-Rules-P6#8-corner-kick).

***
[Next Page - Section 2 - Rules (5/9)](AI-Soccer-Rules-P5)