[Previous Page - Section 3 - Development Guide (Python) (2/3)](AI-Soccer-Development-Guide-Python-P2)
***

## Section 3 - Player Program Development Guide (Python)

> **In AI World Cup, the data provided by the simulation program are pre-modified in a way that you do not need to consider whether you are Team A or Team B. All coordinates and images are rotated by π and the robot marker colors are swapped to make your team Red and located on the left side of the field. You can always assume that your team is Red and located on the left side whether you are Team A or Team B, or whether it is first half or second half. In case of AI Commentator and AI Reporter, the data sent are identical to the data sent to Team A.**

### 4) Robot Control Signal

In AI World Cup, the robots are controlled by 6 variables. The robots can move by using 2 variables that control two wheels attached on their sides ([2-2 Soccer Robot Dimensions](AI-Soccer-Specifications-P2#2-soccer-robot)). Two variables are used to control the velocity and angle of the robot kick. One variable is used for jumping (GK can move sideways to perform saves, the other robots can only jump in the vertical direction). The last control variable is used to control 'dribbling' (retain the ball possession if close to the ball). 

The wheel control method ‘set_speeds()’ method can be called by the player program to request the simulation program to set the control variables to desired values. As the input to the method, **a list of 30 float values should be provided**. **Each value corresponds to a control variable as follows.**

<table>
  <tr>
    <td align="center" colspan="3"><b>Robot Control Signal List</b></td>
  </tr>
  <tr>
    <td align="center"><b>Index</b></td>
    <td align="center"><b>Data Type</b></td>
    <td align="center"><b>Description</b></td>
  </tr>
  <tr>
    <td align="center"><b>[0]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of GK's left wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[1]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of GK's right wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[2]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of D1's left wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[3]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of D1's right wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[4]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of D2's left wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[5]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of D2's right wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[6]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of F1's left wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[7]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of F1's right wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[8]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of F2's left wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[9]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of F2's right wheel</td>
  </tr>
</table>

Once the control variables are requested, the simulator program keeps the same control variables until one of followings happens:

① The player program sends a new set of control variables. In this case, the control variables are updated accordingly.

② The game enters in special states such as [kick-off](AI-Soccer-Rules-P5#7-kick-off), [corner kick](AI-Soccer-Rules-P6#8-corner-kick), [penalty kick](AI-Soccer-Rules-P7#9-penalty-kick) and [goal kick](AI-Soccer-Rules-P8#10-goal-kick). In this case, the control variables of all robots are set to zero. Then, the control variables of the robot that is allowed to move in the state can be updated again when the special state begins. The control variables of remaining robots can be updated again when the special state ends.

③ The robot is [sent out](AI-Soccer-Rules-P9#12-robot-send-out) from the field. In this case, that robot’s control variables are set to zero. The control variables can be updated again when the robot returns to the field.

### 5) Commentate

An AI Commentator program can send a comment using method 'send_comment()'. The supervisor program will speak (previously the comment was displayed on the screen) recent 3 comments received from the AI Commentator program with timestamps attached. As the input, **the method takes a string.** For actual usage, please refer to commentator_skeleton.py sample code.

### 6) Report

An AI Reporter program can submit a report using method 'send_report()'. At the end of the game, when the 'finish()' method is called, the supervisor will save the most recent report received from the AI Reporter in a text file. As the input, **the method takes an array of strings.** For actual usage, please refer to the reporter_skeleton.py sample code. Since only the most recent report is taken into account, the AI Reporter only needs to submit a report once when the game is finished even though you may submit as many as reports by using 'send_report()' method multiple times.

***
**END OF DOCUMENT**

[Return to AI World Cup Wiki Main Page](https://github.com/aisoccer/aisoccer-3d/wiki)