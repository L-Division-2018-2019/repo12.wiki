# Weights assigned to prioritized objectives:-

<table>
<tr><td>Sl.no</td><td>Objectives</td><td>Weightage</td></tr>
<tr><td>1</td><td>Ease of use</td><td>10</td></tr>
<tr><td>2</td><td>Stability</td><td>8</td></tr>
<tr><td>3</td><td>Cost</td><td>7</td></tr>
<tr><td>4</td><td>Portability</td><td>5</td></tr>
<tr><td>5</td><td>Energy Comsumption</td><td>3</td></tr>
</table>

# Pugh chart:-
<table>
<tr><td>Objectives</td><td>Weightage</td><td>Design Idea 1</td><td>Design Idea 2</td><td>Design Idea 3</td><td>Design Idea 4</td></tr>
<tr><td>Ease of use</td><td>10</td><td> + </td><td> ++ </td><td>Datum</td><td> - </td></tr>
<tr><td>Stability</td><td>8</td><td> ++ </td><td> ++ </td><td>Datum</td><td> 0 </td></tr>
<tr><td>Cost</td><td>7</td><td> + </td><td> + </td><td>Datum</td><td> ++ </td></tr>
<tr><td>Portability</td><td>5</td><td> + </td><td> + </td><td>Datum</td><td> 0 </td></tr>
<tr><td>Energy Consumption</td><td>3</td><td> 0 </td><td> 0 </td><td>Datum</td><td> - </td></tr>
<tr><td> +Score</td><td></td><td>38</td><td>48</td><td>0</td><td>14</td></tr>
<tr><td> -Score</td><td></td><td>0</td><td>0</td><td>0</td><td>13</td></tr>
<tr><td>Total</td><td></td><td>38</td><td>48</td><td>0</td><td>1</td></tr>
</table>

# Justification of Pugh chart:-

## Design Idea 1:

<table>
<tr><td>Objectives</td><td>Score given</td><td>Justification</td></tr>
<tr><td>Ease of use</td><td>10</td><td>It is controlled by in-built wifi and uses chain-pulley system</td></tr>
<tr><td>Stability</td><td>16</td><td>The base height is very less,hence the center of gravity shifts towards the bottom</td></tr>
<tr><td>Cost</td><td>7</td><td>Uses chain-pulley and agitating mesh system</td></tr>
<tr><td>Portability</td><td>5</td><td>Because it is wireless</td></tr>
<tr><td>Energy consumption</td><td>0</td><td>Consumes same energy as datum</td></tr>
</table>

## Design Idea 2:

<table>
<tr><td>Objectives</td><td>Score given</td><td>Justification</td></tr>
<tr><td>Ease of use</td><td>20</td><td>Wireless connection and triangular wheels with movable chain system</td></tr>
<tr><td>Stability</td><td>16</td><td>Point of contact with triangular wheels is more when compared to wheels of datum</td></tr>
<tr><td>Cost</td><td>7</td><td>Uses movable chain system on wheels and uses sound sensors which is costlier than datum</td></tr>
<tr><td>Portability</td><td>5</td><td>Wireless connectivity </td></tr>
<tr><td>Energy consumption</td><td>0</td><td>Consumes same energy as datum</td></tr>
</table>

## Design Idea 3:

<table>
<tr><td>Objectives</td><td>Score given</td><td>Justification</td></tr>
<tr><td>Ease of use</td><td>Datum</td><td>It is controlled with bluetooth and joystick which is ideal</td></tr>
<tr><td>Stability</td><td>Datum</td><td>It uses wheels with teeth which is a standard design</td></tr>
<tr><td>Cost</td><td>Datum</td><td>It uses hooks connected to a conveyor belt </td></tr>
<tr><td>Portability</td><td>Datum</td><td>Because it is wireless but also uses a joystick</td></tr>
<tr><td>Energy consumption</td><td>Datum</td><td>Uses less number of motors</td></tr>
</table>

## Design Idea 4:

<table>
<tr><td>Objectives</td><td>Score given</td><td>Justification</td></tr>
<tr><td>Ease of use</td><td>-10</td><td>It uses bluetooth which ranges only to some extent </td></tr>
<tr><td>Stability</td><td>0</td><td>It is as stable as datum s</td></tr>
<tr><td>Cost</td><td>14</td><td>Usage of Robotic arms parts is expensive</td></tr>
<tr><td>Portability</td><td>0</td><td>Because it is same as Datum</td></tr>
<tr><td>Energy consumption</td><td>-3</td><td>It consumes more energy than datum</td></tr>
</table>

# Selected Design:-

### The Design selected is Design Idea 2. 


# Clustering of sub_function and functions in to sub system in glass box/functional tree:-

![clustering](https://user-images.githubusercontent.com/46962383/52911137-c82f4d00-32c5-11e9-9d0f-9249b916255a.JPG)

# Identified list of sub-systems:-

<table>
<tr><td>Sl No</td><td>Sub-system name</td></tr>
<tr><td>1.</td><td>Controlling of the bot.</td></tr>
<tr><td>2.</td><td>Movement of the bot.</td></tr>
<tr><td>3.</td><td>Collection of waste.</td></tr>
<tr><td>4.</td><td>Alerting the user</td></tr>
</table>

# System Interaction Details Table:
## Sub-system 1:-

<table>
<tr><td></td><td>Sub-system 2</td><td>Sub-system 3</td><td>Sub-system 4</td></tr>
<tr><td>Energy interaction</td><td>No</td><td>No</td><td>No</td></tr>
<tr><td>Data interaction</td><td>Yes</td><td>Yes</td><td>Yes</td></tr>
<tr><td>Material interaction</td><td>No</td><td>No</td><td>No</td></tr>
<tr><td>Spatial interaction</td><td>No</td><td>No</td><td>No</td></tr>
</table>
Explanation:-
The data interaction between sub system 1 and all other sub systems is required to complete the task.

## Sub-system 2:-

<table>
<tr><td></td><td>Sub-system 1</td><td>Sub-system 3</td><td>Sub-system 4</td></tr>
<tr><td>Energy interaction</td><td>No</td><td>No</td><td>No</td></tr>
<tr><td>Data interaction</td><td>No</td><td>No</td><td>No</td></tr>
<tr><td>Material interaction</td><td>No</td><td>No</td><td>No</td></tr>
<tr><td>Spatial interaction</td><td>No</td><td>Yes</td><td>No</td></tr>
</table>
Explanation:-
There will be spatial interaction between sub system 2 and 3 where the collection bin is connected to the wheels.

## Sub-system 3:-

<table>
<tr><td></td><td>Sub-system 1</td><td>Sub-system 2</td><td>Sub-system 4</td></tr>
<tr><td>Energy interaction</td><td>No</td><td>No</td><td>No</td></tr>
<tr><td>Data interaction</td><td>No</td><td>No</td><td>No</td></tr>
<tr><td>Material interaction</td><td>No</td><td>No</td><td>No</td></tr>
<tr><td>Spatial interaction</td><td>No</td><td>No</td><td>No</td></tr>
</table>

## Sub-system 4:-

<table>
<tr><td></td><td>Sub-system 1</td><td>Sub-system 2</td><td>Sub-system 3</td></tr>
<tr><td>Energy interaction</td><td>No</td><td>No</td><td>No</td></tr>
<tr><td>Data interaction</td><td>Yes</td><td>No</td><td>No</td></tr>
<tr><td>Material interaction</td><td>No</td><td>No</td><td>No</td></tr>
<tr><td>Spatial interaction</td><td>No</td><td>No</td><td>No</td></tr>
</table>
Explanation:-
There is data interaction between sub system 4 and 1 where the message is sent to the controlling unit to dump the waste. 


