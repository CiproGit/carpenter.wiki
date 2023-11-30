Let's consider one side of the table and along that side we must arrange the chairs.<br>
Let's call $t$ the length of the table, $c$ the length of the chair and $d$ the distance between the chairs.<br>
![image_1](https://github.com/CiproGit/carpenter/assets/76820530/239211f2-2efa-448b-bb00-939596b8e51b)

Let's call $n$ the number of chairs to arrange.<br>
![image_2](https://github.com/CiproGit/carpenter/assets/76820530/0cbb0be6-effe-4f5d-81c6-9d56a5a7f17d)

$$n \cdot c + (n -1)d = t$$

$$nc + nd - d = t$$

$$n(c + d) = t + d$$

$$n = \frac{t + d}{c + d}$$

We consider $n$ as the integer division and let's call $r$ the reminder of $\frac{t + d}{c + d}$.

Now let's find the coordinates, considering only the abscissas.<br>
![image_3](https://github.com/CiproGit/carpenter/assets/76820530/1dcc35b8-486b-4bb8-94fc-47e6b983013b)

$O$ is the origin of axis, $T$ the center of the table, $A$ the center of the first chair and $B$ the center of the second chair.

$$A.x = O.x + \frac{r}{2} + \frac{c}{2}$$

$$B.x = A.x + c + d$$

If $O.x = T.x - \frac{t}{2}$, then

$$A.x = T.x - \frac{t}{2} + \frac{r}{2} + \frac{c}{2}$$

that is the formula used in the program.