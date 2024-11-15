- [Reality bubble](#reality-bubble)
- [Encumbrance and character modifiers](#encumbrance-and-character-modifiers)
  - [Limb scores](#limb-scores)
    - [By limb score](#by-limb-score)
    - [By body part score](#by-body-part-score)
  - [Character modifiers](#character-modifiers)
- [Damage and DPS](#damage-and-dps)
  - [Attack speed](#attack-speed)
    - [Weapon move cost](#weapon-move-cost)
    - [Base move cost](#base-move-cost)
  - [Total movecost](#total-movecost)
- [Dogdge and hit chance](#dogdge-and-hit-chance)
  - [Dodge chance table](#dodge-chance-table)
  - [Modifiers](#modifiers)
    - [Some positive dodge modifiers:](#some-positive-dodge-modifiers)
    - [Some negative dodge modifiers:](#some-negative-dodge-modifiers)
- [Bionic installation chance](#bionic-installation-chance)
  - [Example](#example)
  - [External](#external)

# Reality bubble

Most things happening on map only occurs within that's often kalled the *reality bubble*. It's 132x132 squares centered around the player, or 2.75 overmap squares in either direction.

This includes:

* Monster movement and actions, such as fungaloids.
* Fire and environmental effects

Some things that do update outside the reality bubble:

* Food spoilage
* Battery chargers

# Encumbrance and character modifiers

Encumbrance affects almost every aspect of the game. Each encumbrace on a body part reduces its body part score by 2.5, rounded down, and each body part score reduces one or more limb scores. 

Some limb scores have direct impact on the game, such as move speed and night vision, and some are used to calculate charater modifiers, such as dodge or dispersion.

Keeping encumbrace on a body part below 5 usually doesn't reduce its limb score.

## Limb scores

### By limb score

$$
\begin{aligned}

 \text{balance} &= 0.7 \times \text{torso} + 0.15 \times \text{left arm} + 0.15 \times \text{right arm} \\
\text{reaction} &= 0.3 \times \text{head} + 0.7 \times \text{eyes} \\
\text{vision} &= \text{eyes} \\
\text{night vis} &= \text{eyes} \\
\text{breathing} &= \text{mouth} \\
\text{manip} &= 0.05 \times \text{mouth} + 0.1 \times \text{left arm} + 0.1 \times \text{right arm} + 0.5 \times \text{left hand} + 0.5 \times \text{right hand} + 0.1 \times \text{left leg} + 0.1 \times \text{right leg} + 0.1 \times \text{left foot} + 0.1 \times \text{right foot} \\
\text{consume liquid} &= \text{mouth} \\
\text{consume solid} &= \text{mouth} \\
\text{lift} &= 0.5 \times \text{left arm} + 0.5 \times \text{right arm} \\
\text{block} &= \text{left arm} + \text{right arm} + \text{left leg} + \text{right leg} \\
\text{swim} &= 0.1 \times \text{left arm} + 0.1 \times \text{right arm} + 0.15 \times \text{left hand} + 0.15 \times \text{right hand} + 0.15 \times \text{left leg} + 0.15 \times \text{right leg} + 0.1 \times \text{left foot} + 0.1 \times \text{right foot} \\
\text{crawl} &= 0.3 \times \text{left arm} + 0.3 \times \text{right arm} + 0.2 \times \text{left leg} + 0.2 \times \text{right leg} \\
\text{grip} &= 0.5 \times \text{left hand} + 0.5 \times \text{right hand} \\
\text{move speed} &= 0.5 \times \text{left leg} + 0.5 \times \text{right leg} \\
\text{footing} &= 0.5 \times \text{left foot} + 0.5 \times \text{right foot} \\

\end{aligned}
$$

### By body part score

$$

\begin{aligned}

 \text{torso limb scores } &0.7 \times \text{balance} \\
\text{big head limb scores } &0.3 \times \text{reaction} \\
\text{head limb scores } &0.3 \times \text{reaction} \\
\text{eyes limb scores } &\text{vision} \\
 &\text{night vis} \\
 &0.7 \times \text{reaction} \\
\text{mouth limb scores } &\text{breathing} \\
 &0.05 \times \text{manip} \\
 &\text{consume liquid} \\
 &\text{consume solid} \\
\text{left arm limb scores } &0.1 \times \text{manip} \\
 &0.5 \times \text{lift} \\
 &0.15 \times \text{balance} \\
 &\text{block} \\
 &0.1 \times \text{swim} \\
 &0.3 \times \text{crawl} \\
\text{right arm limb scores } &0.1 \times \text{manip} \\
 &0.5 \times \text{lift} \\
 &0.15 \times \text{balance} \\
 &\text{block} \\
 &0.1 \times \text{swim} \\
 &0.3 \times \text{crawl} \\
\text{left hand limb scores } &0.5 \times \text{grip} \\
 &0.5 \times \text{manip} \\
 &0.15 \times \text{swim} \\
\text{right hand limb scores } &0.5 \times \text{grip} \\
 &0.5 \times \text{manip} \\
 &0.15 \times \text{swim} \\
\text{left leg limb scores } &0.1 \times \text{manip} \\
 &0.5 \times \text{move speed} \\
 &0.15 \times \text{swim} \\
 &\text{block} \\
 &0.2 \times \text{crawl} \\
\text{right leg limb scores } &0.1 \times \text{manip} \\
 &0.5 \times \text{move speed} \\
 &0.15 \times \text{swim} \\
 &\text{block} \\
 &0.2 \times \text{crawl} \\
\text{left foot limb scores } &0.1 \times \text{manip} \\
 &0.5 \times \text{footing} \\
 &0.1 \times \text{swim} \\
\text{right foot limb scores } &0.1 \times \text{manip} \\
 &0.5 \times \text{footing} \\
 &0.1 \times \text{swim} \\
\text{debug tail limb scores } &0.5 \times \text{manip} \\
 &\text{balance} \\
 &0.15 \times \text{swim} \\
 &2 \times \text{lift} \\
 &5 \times \text{block} \\
 &10 \times \text{consume solid} \\


\end{aligned}
$$

## Character modifiers

$$
\begin{aligned}

\text{Aim speed skill modifier} &= (built in) \\
\text{Aim speed dexterity modifier} &= (built in) \\
\text{Gun aim speed modifier} &=0.2 \times \text{grip}  +  0.2 \times \text{manip}  +  0.6 \times \text{lift} \\
\text{Consume time multiplier for solid foods} &={ 1 \over \text{consume solid} } \\
\text{Consume time multiplier for drinks} &={ 1 \over \text{consume liquid} } \\
\text{Melee and thrown attack movement point modifier} &={ 1 \over \text{lift} } \\
\text{Melee and thrown attack movement point modifier} &={ 1 \over \text{balance} } \\
\text{Melee stamina cost} &={ 1 \over \text{lift} } \\
\text{Reloading movement point cost} &={ 1 \over \text{manip} } \\
\text{Dexterity when throwing items} &=\text{manip} \\
\text{Hand dispersion when using ranged attacks} &={ 22.8 \over \text{manip} } \\
\text{Sight dispersion when using ranged attacks} &={ 30 \over \text{vision} } \\
\text{Move mode move cost modifier} &= (built in) \\
\text{Grab break success modifier} &=\text{balance}  \times  2 \times \text{lift}  \times  \text{move speed}  \times  \text{grip} \\
\text{Stamina move cost modifier} &= (built in) \\
\text{Stamina Regeneration} &=\text{breathing} \\
\text{Crawl speed move cost modifier} &={ 1.2 \over \text{crawl} } \\
\text{Limb speed move cost modifier} &={ 1 \over \text{move speed} } \\
\text{Footing move cost modifier} &={ 1 \over \text{footing} } \\
\text{Fall damage modifier} &=\text{move speed}  \times  \text{footing}  \times  \text{reaction} \\
\text{Slip prevention modifier} &={ 3 \times \text{grip}  +  2 \times \text{lift}  +  \text{footing} \over 6 } \\
\text{Obstacle climb modifier} &={ 3 \times \text{crawl}  +  2 \times \text{grip}  +  \text{lift} \over 6 } \\
\text{Maximum bleed intensity staunchable by hand} &=\text{grip}  \times  \text{manip} \\
\text{Strength modifier} &=\text{lift} \\
\text{Limb run cost modifier} &= (built in) \\
\text{Swimming movement point cost} &={ 1 \over \text{swim} } \\
\text{Melee attack rolls} &=\text{balance} \\
\text{Dodge chance modifier} &=1.5 \times \text{balance}  \times  \text{move speed}  \times  \text{footing} \\

\end{aligned}
$$


# Damage and DPS

## Attack speed

### Weapon move cost

$$65 + {\text{volume} \over 62.5} + {\text{weight} \over 60}$$

With volume in mililiters and weight in gram.

### Base move cost

$$\text{base move cost}={\text{weapon movecost} \over 2}$$

## Total movecost

$$
\begin{aligned}
\text{total movecost} = &\\ 
\text{base move cost} & \times \text{ }(1 + ({1 \over 4} - \text{stamina ratio} \times 4)) \\
&+ \text{ base move cost} \times {(15 - \text{melee skill}) \over 15} \\
&-{\text{dexterity} \over 2} 
\end{aligned}
$$

(more to be updated)

# Dogdge and hit chance

Dodge is the absolut best defensive stat for melee combat. It's almost never worth it to get above 5-10 encumbrance in the start of the game, the extra dodge is better than most armors. 

The dodge chance follows a cumulative normal distribution with the mean being $\text{dodge}-\text{attack}$ and the standard deviation being $2.5$. So if a regular zombie with 4 attack attacks you and you have 6 dodge skill you have a 78.81% chance to dodge the attack, barring any other modifiers.

## Dodge chance table

| <sub>Dodge \ Attack</sub> |       <sub>0</sub> |       <sub>1</sub> |       <sub>2</sub> |       <sub>3</sub> |       <sub>4</sub> |       <sub>5</sub> |       <sub>6</sub> |      <sub>7</sub> |      <sub>8</sub> |            <sub>9 | <sub>10</sub> |
| ------------------------: | -----------------: | -----------------: | -----------------: | -----------------: | -----------------: | -----------------: | -----------------: | ----------------: | ----------------: | ----------------: | ------------: |
|              <sup>0</sup> |  <sup>50.00%</sup> |  <sup>34.46%</sup> |  <sup>21.19%</sup> |  <sup>11.51%</sup> |   <sup>5.48%</sup> |   <sup>2.28%</sup> |   <sup>0.82%</sup> |  <sup>0.26%</sup> |        <sup>0.07% |        <sup>0.02% |    <sup>0.00% |
|            <sup>0.5</sup> |  <sup>57.93%</sup> |  <sup>42.07%</sup> |  <sup>27.43%</sup> |  <sup>15.87%</sup> |   <sup>8.08%</sup> |   <sup>3.59%</sup> |   <sup>1.39%</sup> |  <sup>0.47%</sup> |  <sup>0.13%</sup> |  <sup>0.03%</sup> |    <sup>0.01% |
|              <sup>1</sup> |  <sup>65.54%</sup> |  <sup>50.00%</sup> |  <sup>34.46%</sup> |  <sup>21.19%</sup> |  <sup>11.51%</sup> |   <sup>5.48%</sup> |   <sup>2.28%</sup> |  <sup>0.82%</sup> |  <sup>0.26%</sup> |  <sup>0.07%</sup> |    <sup>0.02% |
|            <sup>1.5</sup> |  <sup>72.57%</sup> |  <sup>57.93%</sup> |  <sup>42.07%</sup> |  <sup>27.43%</sup> |  <sup>15.87%</sup> |   <sup>8.08%</sup> |   <sup>3.59%</sup> |  <sup>1.39%</sup> |  <sup>0.47%</sup> |  <sup>0.13%</sup> |    <sup>0.03% |
|              <sup>2</sup> |  <sup>78.81%</sup> |  <sup>65.54%</sup> |  <sup>50.00%</sup> |  <sup>34.46%</sup> |  <sup>21.19%</sup> |  <sup>11.51%</sup> |   <sup>5.48%</sup> |  <sup>2.28%</sup> |  <sup>0.82%</sup> |  <sup>0.26%</sup> |    <sup>0.07% |
|            <sup>2.5</sup> |  <sup>84.13%</sup> |  <sup>72.57%</sup> |  <sup>57.93%</sup> |  <sup>42.07%</sup> |  <sup>27.43%</sup> |  <sup>15.87%</sup> |   <sup>8.08%</sup> |  <sup>3.59%</sup> |  <sup>1.39%</sup> |  <sup>0.47%</sup> |    <sup>0.13% |
|              <sup>3</sup> |  <sup>88.49%</sup> |  <sup>78.81%</sup> |  <sup>65.54%</sup> |  <sup>50.00%</sup> |  <sup>34.46%</sup> |  <sup>21.19%</sup> |  <sup>11.51%</sup> |  <sup>5.48%</sup> |  <sup>2.28%</sup> |  <sup>0.82%</sup> |    <sup>0.26% |
|            <sup>3.5</sup> |  <sup>91.92%</sup> |  <sup>84.13%</sup> |  <sup>72.57%</sup> |  <sup>57.93%</sup> |  <sup>42.07%</sup> |  <sup>27.43%</sup> |  <sup>15.87%</sup> |  <sup>8.08%</sup> |  <sup>3.59%</sup> |  <sup>1.39%</sup> |    <sup>0.47% |
|              <sup>4</sup> |  <sup>94.52%</sup> |  <sup>88.49%</sup> |  <sup>78.81%</sup> |  <sup>65.54%</sup> |  <sup>50.00%</sup> |  <sup>34.46%</sup> |  <sup>21.19%</sup> | <sup>11.51%</sup> |  <sup>5.48%</sup> |  <sup>2.28%</sup> |    <sup>0.82% |
|            <sup>4.5</sup> |  <sup>96.41%</sup> |  <sup>91.92%</sup> |  <sup>84.13%</sup> |  <sup>72.57%</sup> |  <sup>57.93%</sup> |  <sup>42.07%</sup> |  <sup>27.43%</sup> | <sup>15.87%</sup> |  <sup>8.08%</sup> |  <sup>3.59%</sup> |    <sup>1.39% |
|              <sup>5</sup> |  <sup>97.72%</sup> |  <sup>94.52%</sup> |  <sup>88.49%</sup> |  <sup>78.81%</sup> |  <sup>65.54%</sup> |  <sup>50.00%</sup> |  <sup>34.46%</sup> | <sup>21.19%</sup> | <sup>11.51%</sup> |  <sup>5.48%</sup> |    <sup>2.28% |
|            <sup>5.5</sup> |  <sup>98.61%</sup> |  <sup>96.41%</sup> |  <sup>91.92%</sup> |  <sup>84.13%</sup> |  <sup>72.57%</sup> |  <sup>57.93%</sup> |  <sup>42.07%</sup> | <sup>27.43%</sup> | <sup>15.87%</sup> |  <sup>8.08%</sup> |    <sup>3.59% |
|              <sup>6</sup> |  <sup>99.18%</sup> |  <sup>97.72%</sup> |  <sup>94.52%</sup> |  <sup>88.49%</sup> |  <sup>78.81%</sup> |  <sup>65.54%</sup> |  <sup>50.00%</sup> | <sup>34.46%</sup> | <sup>21.19%</sup> | <sup>11.51%</sup> |    <sup>5.48% |
|            <sup>6.5</sup> |  <sup>99.53%</sup> |  <sup>98.61%</sup> |  <sup>96.41%</sup> |  <sup>91.92%</sup> |  <sup>84.13%</sup> |  <sup>72.57%</sup> |  <sup>57.93%</sup> | <sup>42.07%</sup> | <sup>27.43%</sup> | <sup>15.87%</sup> |    <sup>8.08% |
|              <sup>7</sup> |  <sup>99.74%</sup> |  <sup>99.18%</sup> |  <sup>97.72%</sup> |  <sup>94.52%</sup> |  <sup>88.49%</sup> |  <sup>78.81%</sup> |  <sup>65.54%</sup> | <sup>50.00%</sup> | <sup>34.46%</sup> | <sup>21.19%</sup> |   <sup>11.51% |
|            <sup>7.5</sup> |  <sup>99.87%</sup> |  <sup>99.53%</sup> |  <sup>98.61%</sup> |  <sup>96.41%</sup> |  <sup>91.92%</sup> |  <sup>84.13%</sup> |  <sup>72.57%</sup> | <sup>57.93%</sup> | <sup>42.07%</sup> | <sup>27.43%</sup> |   <sup>15.87% |
|              <sup>8</sup> |  <sup>99.93%</sup> |  <sup>99.74%</sup> |  <sup>99.18%</sup> |  <sup>97.72%</sup> |  <sup>94.52%</sup> |  <sup>88.49%</sup> |  <sup>78.81%</sup> | <sup>65.54%</sup> | <sup>50.00%</sup> | <sup>34.46%</sup> |   <sup>21.19% |
|            <sup>8.5</sup> |  <sup>99.97%</sup> |  <sup>99.87%</sup> |  <sup>99.53%</sup> |  <sup>98.61%</sup> |  <sup>96.41%</sup> |  <sup>91.92%</sup> |  <sup>84.13%</sup> | <sup>72.57%</sup> | <sup>57.93%</sup> | <sup>42.07%</sup> |   <sup>27.43% |
|              <sup>9</sup> |  <sup>99.98%</sup> |  <sup>99.93%</sup> |  <sup>99.74%</sup> |  <sup>99.18%</sup> |  <sup>97.72%</sup> |  <sup>94.52%</sup> |  <sup>88.49%</sup> | <sup>78.81%</sup> | <sup>65.54%</sup> | <sup>50.00%</sup> |   <sup>34.46% |
|            <sup>9.5</sup> |  <sup>99.99%</sup> |  <sup>99.97%</sup> |  <sup>99.87%</sup> |  <sup>99.53%</sup> |  <sup>98.61%</sup> |  <sup>96.41%</sup> |  <sup>91.92%</sup> | <sup>84.13%</sup> | <sup>72.57%</sup> | <sup>57.93%</sup> |   <sup>42.07% |
|             <sup>10</sup> | <sup>100.00%</sup> |  <sup>99.98%</sup> |  <sup>99.93%</sup> |  <sup>99.74%</sup> |  <sup>99.18%</sup> |  <sup>97.72%</sup> |  <sup>94.52%</sup> | <sup>88.49%</sup> | <sup>78.81%</sup> | <sup>65.54%</sup> |   <sup>50.00% |
|           <sup>10.5</sup> | <sup>100.00%</sup> |  <sup>99.99%</sup> |  <sup>99.97%</sup> |  <sup>99.87%</sup> |  <sup>99.53%</sup> |  <sup>98.61%</sup> |  <sup>96.41%</sup> | <sup>91.92%</sup> | <sup>84.13%</sup> | <sup>72.57%</sup> |   <sup>57.93% |
|             <sup>11</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> |  <sup>99.98%</sup> |  <sup>99.93%</sup> |  <sup>99.74%</sup> |  <sup>99.18%</sup> |  <sup>97.72%</sup> | <sup>94.52%</sup> | <sup>88.49%</sup> | <sup>78.81%</sup> |   <sup>65.54% |
|           <sup>11.5</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> |  <sup>99.99%</sup> |  <sup>99.97%</sup> |  <sup>99.87%</sup> |  <sup>99.53%</sup> |  <sup>98.61%</sup> | <sup>96.41%</sup> | <sup>91.92%</sup> | <sup>84.13%</sup> |   <sup>72.57% |
|             <sup>12</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> |  <sup>99.98%</sup> |  <sup>99.93%</sup> |  <sup>99.74%</sup> |  <sup>99.18%</sup> | <sup>97.72%</sup> | <sup>94.52%</sup> | <sup>88.49%</sup> |   <sup>78.81% |
|           <sup>12.5</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> |  <sup>99.99%</sup> |  <sup>99.97%</sup> |  <sup>99.87%</sup> |  <sup>99.53%</sup> | <sup>98.61%</sup> | <sup>96.41%</sup> | <sup>91.92%</sup> |   <sup>84.13% |
|             <sup>13</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> |  <sup>99.98%</sup> |  <sup>99.93%</sup> |  <sup>99.74%</sup> | <sup>99.18%</sup> | <sup>97.72%</sup> | <sup>94.52%</sup> |   <sup>88.49% |
|           <sup>13.5</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> |  <sup>99.99%</sup> |  <sup>99.97%</sup> |  <sup>99.87%</sup> | <sup>99.53%</sup> | <sup>98.61%</sup> | <sup>96.41%</sup> |   <sup>91.92% |
|             <sup>14</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> |  <sup>99.98%</sup> |  <sup>99.93%</sup> | <sup>99.74%</sup> | <sup>99.18%</sup> | <sup>97.72%</sup> |   <sup>94.52% |
|           <sup>14.5</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> |  <sup>99.99%</sup> |  <sup>99.97%</sup> | <sup>99.87%</sup> | <sup>99.53%</sup> | <sup>98.61%</sup> |   <sup>96.41% |
|             <sup>15</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> |  <sup>99.98%</sup> | <sup>99.93%</sup> | <sup>99.74%</sup> | <sup>99.18%</sup> |   <sup>97.72% |
|           <sup>15.5</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> |  <sup>99.99%</sup> | <sup>99.97%</sup> | <sup>99.87%</sup> | <sup>99.53%</sup> |   <sup>98.61% |
|             <sup>16</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> | <sup>100.00%</sup> | <sup>99.98%</sup> | <sup>99.93%</sup> | <sup>99.74%</sup> |   <sup>99.18% |

## Modifiers

### Some positive dodge modifiers:

* Dexterity / 2
* Fast reflexes (+3)
* Mutations that make you smaller
* Positive status effects, for example:
   * Happy
   * Stimulants

### Some negative dodge modifiers:

* Not having 100% stamina
* Being trapped
* Being on roller skates
* Mutations that make you larger
* Negative status effects, for example:
  * Grabbed (-10)
  * Pain
  * Tired
  * Hungry
  * Sad
  * Depressants
* Encumbrance:
  * Arm (minimal impact)
  * Head (small impact)
  * Torso encumbrance (medium impact)
  * Leg encumbrance (medium impact)
  * Foot encumbrance (high impact)
  * Eye encumbrance (highest impact)
  * Also see Dodge chance modifier undner [Character modifiers](#character-modifiers)

# Bionic installation chance

Your `adjusted_skill` (bionic install skill) is calculated as:

With autodoc: 

$$4 \times \text{intelligence} + 4 \times \text{healthcare} + 3 \times \text{computer} + \text{electronics}$$

Without autodoc

$$4 \times \text{Intelligence} + 4 \times \text{electronics} + 3 \times \text{healthcare} + \text{mechanics}$$

Your `adjusted_skill` is:

$$\begin{aligned} 
& +3 \text{ if you have medical professional background} \\
& +7 \text{ if you have autodoc background} \\
& +30 \text{ if you have a nurse bot} \\ 
& -40 \\% \text{ if you are using a salvaged autodoc} \\
\end{aligned}
$$

The `skill_difficulty_parameter` (operation difficulty) is:

$$\text{Adjusted skill} \over 4 \times \text{CBM difficulty}$$

Your `chance_of_success` of operation is:

$$\text{Skill difficulty parameter} \over \text{Skill difficulty parameter} + \sqrt{1 \over \text{skill difficulty parameter}}$$

## Example

Lets say you have 8 intelligence, 3 healthcare, 3 computer, 4 electronics and want to install a finger lighter at an autodoc with a nursebot:

 Your `adjusted_skill` is:

 $$4 \times 8 + 4 \times 3 + 3 \times 3 + 4 + 30 = 87$$

The `skill_difficulty_parameter` is:

$${87 \over 4 \times 4} = 5.4375$$

The [finger lighter CBM](https://cdda-guide.nornagon.net/item/bio_lighter) has 4 difficulty.

Your total `chance_of_success` is:

$$100 \times {5.4375 \over 5.4375+ 1 \div \sqrt{5.4375}} = 92.89 \\%$$

Which is the same as

$$1 - 92.89 \\% = 7.31 \\% \text{ risk of failiure}$$

## External

* [Cardio Fitness Guide](https://www.reddit.com/r/cataclysmdda/comments/1d2nq1x/cardio_fitness_guide/) by Worm Girl ([reddit](https://www.reddit.com/user/WormyWormGirl/), [youtube](https://www.youtube.com/@mutantwormgirl))