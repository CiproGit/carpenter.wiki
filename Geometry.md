## Table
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

## Chair
The position of the backrest of the chair depends on its orientation:<br>
![image_4](https://github.com/CiproGit/carpenter/assets/76820530/49db27ad-ef60-44cf-bd74-a2e38aecc927)

Let's find the coordinates of the backrest. We consider the case of upward orientation, the other cases are analogous.<br>
![image_5](https://github.com/CiproGit/carpenter/assets/76820530/1b3e4f80-38d8-4db1-852f-0a3b3bf8d20f)

$O$ is the origin of axis, $B$ and $b$ are the position and width of the backrest respectively; $C$ the center of the chair, $w$ and $l$ are the width and length of the chair respectively.

$$B.x = O.x$$

$$B.y = O.y + w - b$$

Knowing that $O.x = C.x - \frac{l}{2}$ and $O.y = C.y - \frac{w}{2}$,

$$B.x = C.x - \frac{l}{2}$$

$$B.y = C.y - \frac{w}{2} + w - b$$

and we get the formula used in the program

$$B.x = C.x - \frac{l}{2}$$

$$B.y = C.y + \frac{w}{2} - b$$