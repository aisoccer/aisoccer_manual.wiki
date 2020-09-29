[Previous Page - Section 3 - Development Guide (Python) (2/3)](AI-Soccer-Development-Guide-Python-P2)
***

## Section 3 - Player Program Development Guide (Python)

> **In AI World Cup, the data provided by the simulation program are pre-modified in a way that you do not need to consider whether you are Team A or Team B. All coordinates and images are rotated by π and the robot marker colors are swapped to make your team Red and located on the left side of the field. You can always assume that your team is Red and located on the left side whether you are Team A or Team B, or whether it is first half or second half. In case of AI Commentator and AI Reporter, the data sent are identical to the data sent to Team A.**

### 4) Robot Control Signal

In AI World Cup, the robots are controlled by 6 variables. The robots can move by using 2 variables that control two wheels attached on their sides ([2-2 Soccer Robot Dimensions](AI-Soccer-Specifications-P2#2-soccer-robot)). Two variables are used to control the speed and angle of the robot kick. One variable is used for jumping (GK can move sideways to perform saves, the other robots can only jump in the vertical direction). The last control variable is used to control 'dribbling' (retain the ball possession if close to the ball). 

The ‘set_speeds()’ method can be called by the player program to request the simulation program to set the control variables to desired values. As the input to the method, **a list of 30 float values should be provided**. **Each value corresponds to a control variable as follows.**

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
    <td>Ball-kicking speed of GK</td>
  </tr>
  <tr>
    <td align="center"><b>[3]</b></td>
    <td>float</td>
    <td>Ball-kicking angle of GK</td>
  </tr>
  <tr>
    <td align="center"><b>[4]</b></td>
    <td>float</td>
    <td>Jump speed of GK</td>
  </tr>
  <tr>
    <td align="center"><b>[5]</b></td>
    <td>float</td>
    <td>Dribble mode status of GK</td>
  </tr>
  <tr>
    <td align="center"><b>[6]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of D1's left wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[7]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of D1's right wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[8]</b></td>
    <td>float</td>
    <td>Ball-kicking speed of D1</td>
  </tr>
  <tr>
    <td align="center"><b>[9]</b></td>
    <td>float</td>
    <td>Ball-kicking angle of D1</td>
  </tr>
  <tr>
    <td align="center"><b>[10]</b></td>
    <td>float</td>
    <td>Jump speed of D1</td>
  </tr>
  <tr>
    <td align="center"><b>[11]</b></td>
    <td>float</td>
    <td>Dribble mode status of D1</td>
  </tr>
  <tr>
    <td align="center"><b>[12]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of D2's left wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[13]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of D2's right wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[14]</b></td>
    <td>float</td>
    <td>Ball-kicking speed of D2</td>
  </tr>
  <tr>
    <td align="center"><b>[15]</b></td>
    <td>float</td>
    <td>Ball-kicking angle of D2</td>
  </tr>
  <tr>
    <td align="center"><b>[16]</b></td>
    <td>float</td>
    <td>Jump speed of D2</td>
  </tr>
  <tr>
    <td align="center"><b>[17]</b></td>
    <td>float</td>
    <td>Dribble mode status of D2</td>
  </tr>
  <tr>
    <td align="center"><b>[18]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of F1's left wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[19]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of F1's right wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[20]</b></td>
    <td>float</td>
    <td>Ball-kicking speed of F1</td>
  </tr>
  <tr>
    <td align="center"><b>[21]</b></td>
    <td>float</td>
    <td>Ball-kicking angle of F1</td>
  </tr>
  <tr>
    <td align="center"><b>[22]</b></td>
    <td>float</td>
    <td>Jump speed of F1</td>
  </tr>
  <tr>
    <td align="center"><b>[23]</b></td>
    <td>float</td>
    <td>Dribble mode status of F1</td>
  </tr>
  <tr>
    <td align="center"><b>[24]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of F2's left wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[25]</b></td>
    <td>float</td>
    <td>Linear wheel velocity of F2's right wheel</td>
  </tr>
  <tr>
    <td align="center"><b>[26]</b></td>
    <td>float</td>
    <td>Ball-kicking speed of F2</td>
  </tr>
  <tr>
    <td align="center"><b>[27]</b></td>
    <td>float</td>
    <td>Ball-kicking angle of F2</td>
  </tr>
  <tr>
    <td align="center"><b>[28]</b></td>
    <td>float</td>
    <td>Jump speed of F2</td>
  </tr>
  <tr>
    <td align="center"><b>[29]</b></td>
    <td>float</td>
    <td>Dribble mode status of F2</td>
  </tr>
</table>

For example, by changing the values [24] and [25] in the list, you can make the robot F2 move. The values [24] and [25] will change the values of the left and right wheel, respectively. If both values are positive and with same magnitude the robot will move forward with constant linear velocity. If both values are negative and with same magnitude the robot will move backward with constant linear velocity. If you use a negative value for one side and a positive value for the other side with same magnitude, the robot will rotate with constant angular velocity.

By changing the values of [26] and [27], you can adjust the ball-kicking speed and angle respectively. In the third figure of Fig. 36, a kick example is shown. The ball-kicking speed can be given a value in the range of 0 to 10. The value 0 means a kick with speed 0 m/s while the value 10 means a kick with maximum speed 7.5 m/s. The ball-kicking speed can be given a value in the range of 0 to 10. The value 0 means a kick with angle 0 degrees while the value 10 means a kick with maximum angle 50 degrees.

The gamer should note, for effectively designing kicks, that in our AI Soccer Stadium there is the presence of gravity and damping. The gravity works similarly to the earth gravity with an acceleration value of 9.81 m/s2. The damping coefficient works like detailed in the Webots documentation (https://cyberbotics.com/doc/reference/damping). A linear and angular damping equal to 0.2 are set. A damping value of 0.2 means that the speed of an object in the AI Soccer Stadium, e.g. the ball velocity, decreases by 20 percent every second.

<p align="center"><img src="https://github.com/aisoccer/aisoccer_manual/blob/master/images/run_jump_kick.png" width="400"></img><br><b>Robot Soccer behaviors: run, jump, and kick</b></p>

If you change the value of [28], robot F2 executes a jump movement as depicted in the second figure of Fig. 36. The jump speed can be given a value in the range from 0 to 10. The jump speed is evaluated differently from the AI Soccer Simulator if given to the GK or to the other robots (D1/D2/F1/F2). For D1/D2/F1/F2 a value of 0 means jumping with 0 m/s while a value of 10 means jumping with the maximum speed 1.5 m/s. To the GK, an integer value to choose the desired save movement should be chosen. The possible save movements are described in Figs. 37 and 38. Figure 37 shows the GK save movements without jumping. For example, if a value equal to 1 is sent to the AI Soccer Simulator, the GK will attempt a low save to the right part in respect to its current position. Figure 38 shows the GK save movements with jumping. The GK movement takes approximately 5 timesteps (250ms). You can use this function for your prediction.

<p align="center"><img src="https://github.com/aisoccer/aisoccer_manual/blob/master/images/GK_jump_combined.png" width="400"></img><br><b>GK save movement behaviors</b></p>

Once the control variables are requested, the simulator program keeps the same control variables until one of followings happens:

① The player program sends a new set of control variables. In this case, the control variables are updated accordingly.

② The game enters in special states such as [kick-off](AI-Soccer-Rules-P5#7-kick-off), [corner kick](AI-Soccer-Rules-P6#8-corner-kick), [penalty kick](AI-Soccer-Rules-P7#9-penalty-kick) and [goal kick](AI-Soccer-Rules-P8#10-goal-kick). In this case, the control variables of all robots are set to zero. Then, the control variables of the robot that is allowed to move in the state can be updated again when the special state begins. The control variables of remaining robots can be updated again when the special state ends.

③ The robot is [sent out](AI-Soccer-Rules-P9#12-robot-send-out) from the field. In this case, that robot’s control variables are set to zero. The control variables can be updated again when the robot returns to the field.

To increase the control ability of the robots, a dribble mode is also defined. The dribble mode can be activated for one robot when he has the ball possession. When dribble mode is active and the robot has the ball possession, the ball moves with the robot in front of the robot. The dribble mode being active does not stop the opponent team from recovering the ball possession. The rules of the dribble mode are explained next.

<p align="center"><img src="https://github.com/aisoccer/aisoccer_manual/blob/master/images/dribble-region.png" width="400"></img><br><b>GK save movement behaviors</b></p>

①	Dribble mode can be activated when the ball is present in the dribble area in front of the robot. The dribble area is defined as a sector with central angle 90 degrees radius 20cm. The dribble area is illustrated in the next figure.
②	If the ball overlaps the dribbling area of another robot, the dribble mode is deactivated and both robots fight for the ball possession.
③	If you kick or jump during dribbling, dribble mode is deactivated.
④	If the robot falls down, dribble mode is deactivated.
⑤	Dribble mode is disabled in the goal area for all robots, including the goalkeeper. Dribble mode is disabled in the penalty area for all robots, excluding the goalkeeper.
⑥	**When dribbling, maximum speed of the wheels(or robot) is limited to 80% of max_linear_velocity shown in Table 1 in p54.**

**OBS: Please note that you should infer if you are having a successful dribbling based on the BALL_POSSESSION flag and the current game state. The 'dribbling' flag is not sent directly to you in the frame dictionary.**

### 5) Commentate

An AI Commentator program can send a comment using method 'send_comment()'. The supervisor program will speak (previously the comment was displayed on the screen) recent 3 comments received from the AI Commentator program with timestamps attached. As the input, **the method takes a string.** For actual usage, please refer to commentator_skeleton.py sample code.

### 6) Report

An AI Reporter program can submit a report using method 'send_report()'. At the end of the game, when the 'finish()' method is called, the supervisor will save the most recent report received from the AI Reporter in a text file. As the input, **the method takes an array of strings.** For actual usage, please refer to the reporter_skeleton.py sample code. Since only the most recent report is taken into account, the AI Reporter only needs to submit a report once when the game is finished even though you may submit as many as reports by using 'send_report()' method multiple times.

***
**END OF DOCUMENT**

[Return to AI World Cup Wiki Main Page](https://github.com/aisoccer/aisoccer-3d/wiki)