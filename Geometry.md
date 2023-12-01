## Table
Let's consider one side of the table and along that side we must arrange the chairs.<br>
Let's call $t$ the length of the table, $c$ the length of the chair and $d$ the distance between the chairs.<br>
![carpenter_1](https://github.com/CiproGit/carpenter/assets/76820530/357b1215-2fda-46bf-b881-9bc795ec8e9b)

Let's call $n$ the number of chairs to arrange.<br>
![carpenter_2](https://github.com/CiproGit/carpenter/assets/76820530/78c7f563-1383-4fec-8f01-914a8a577c5d)

$$n \cdot c + (n -1)d = t$$

$$nc + nd - d = t$$

$$n(c + d) = t + d$$

$$n = \frac{t + d}{c + d}$$

We consider $n$ as the integer division and let's call $r$ the reminder of $\frac{t + d}{c + d}$.

Now let's find the coordinates, considering only the abscissas.<br>
![carpenter_3](https://github.com/CiproGit/carpenter/assets/76820530/bc99262f-ecf2-4092-a121-34f989b52a8e)

$O$ is the origin of axis, $T$ the center of the table, $A$ the center of the first chair and $B$ the center of the second chair.

$$A.x = O.x + \frac{r}{2} + \frac{c}{2}$$

$$B.x = A.x + c + d$$

If $O.x = T.x - \frac{t}{2}$, then

$$A.x = T.x - \frac{t}{2} + \frac{r}{2} + \frac{c}{2}$$

that is the formula used in the program.

## Chair
The position of the backrest of the chair depends on its orientation:<br>
![carpenter_4](https://github.com/CiproGit/carpenter/assets/76820530/d74a2af5-eaac-472f-9bbd-2e88804cba36)

Let's find the coordinates of the backrest. We consider the case of upward orientation, the other cases are analogous.<br>
![carpenter_5](https://github.com/CiproGit/carpenter/assets/76820530/ad2d6316-6986-405e-9f05-e77b9277c777)

$O$ is the origin of axis, $B$ and $b$ are the position and width of the backrest respectively; $C$ the center of the chair, $w$ and $l$ are the width and length of the chair respectively.

$$B.x = O.x$$

$$B.y = O.y + w - b$$

Knowing that $O.x = C.x - \frac{l}{2}$ and $O.y = C.y - \frac{w}{2}$,

$$B.x = C.x - \frac{l}{2}$$

$$B.y = C.y - \frac{w}{2} + w - b$$

and we get the formula used in the program

$$B.x = C.x - \frac{l}{2}$$

$$B.y = C.y + \frac{w}{2} - b$$