![I build tools for AI Agents. A brass orrery made with Theo3D.](workshop.jpg)

I built the orrery above with Theo3D. It has **239 parts**. When my agent needs the volume of the Sun, `-m Sun.v` returns a single number. In this model, that works out to **150.15 cm³**.

That’s where I look for ways to save tokens. A short command helps, but so does leaving the other 238 parts out of the reply.

[Theo3D](#project-theo3d) · [four.js](#project-fourjs) · [Anima](#project-anima) · [khazmor.com ↗](https://khazmor.com/)

<a name="project-theo3d"></a>
![01 · Theo3D · 3D modelling. A pair of brass and copper gears on a mounting plate.](theo3d.jpg)

**Theo3D** is a local 3D modelling engine written in Rust. I use it to turn measurements into parts. My agent can check the dimensions of the finished model and adjust it before exporting it as a GLB, OBJ or STL file.

For a wheel, I can type `wheel2 .5 .1` and get a rim, a hub and eight evenly spaced spokes. To try twelve spokes, I just add `12` at the end. Theo3D works out the positions and angles.

<details>
<summary><strong>Compare wheels with 8, 12 and 16 spokes</strong></summary>

![Three brass wheels with 8, 12 and 16 spokes, each labelled with its Theo3D command.](wheels.jpg)

Here’s how I render the eight-spoke version in brass with the Theo3D CLI.

```sh
theo 'wheel2 .5 .1' -v top:beauty:384:8 -p brass -o wheel.png
```

If all I need is the triangle count, I can skip the render. In this example, `theo 'wheel2 .5 .1' -m t` returns `480`.

</details>

[Theo3D on GitHub](https://github.com/Khazm0r/theo3d) · [Gear assembly](https://github.com/Khazm0r/theo3d/blob/main/examples/getriebe.theo) · [A courtyard in seven lines](https://github.com/Khazm0r/theo3d/blob/main/examples/script/court.ths)

<a name="project-fourjs"></a>
![02 · four.js · WebGPU. A glowing blue cube built from smaller cubes.](fourjs.jpg)

**four.js** is a 3D engine for the browser, written in TypeScript. My agent can edit a scene by naming the parts it wants to change. If I move something myself, the agent can use `diff` to catch up without reading the whole scene again.

How much room does a car take up after I raise the roof? In my test, `bounds car` returned the two opposite corners of the car’s bounding box. The command and reply took **27 tokens**. My three.js version took **89**.

<details>
<summary><strong>See how the car changed and why the query saved 62 tokens</strong></summary>

![The test car before and after the four.js edit. The body turns blue, the cabin grows taller and two wheels are removed.](car.png)

With the red car already in the scene, these four lines repaint it, move it, remove two wheels and raise the roof. They form a single edit, so one `undo` reverses all four changes.

```text
=body color=blue
=car pos.x=-3
-w1,w3
=cabin size.y=.6 pos.y=1.05
```

The car went from 1.15 to 1.35 units tall. I counted just the query for the blue car and its reply.

| Text counted | three.js | four.js | Saved |
| --- | ---: | ---: | ---: |
| Command | 58 | 2 | 56 |
| Reply | 31 | 25 | 6 |
| **Total** | **89** | **27** | **62** |

The shorter command accounts for 56 of the 62 tokens saved. In three.js the agent had to find the car, calculate its bounds, round the coordinates and format the reply. I used `o200k_base` to count the text. Both tests started with the scene loaded and excluded setup and documentation.

</details>

[four.js on GitHub](https://github.com/Khazm0r/fourjs) · [Compare the commands](https://github.com/Khazm0r/fourjs/blob/main/bench/tasks.ts) · [All seven benchmarks](https://github.com/Khazm0r/fourjs/blob/main/docs/tokens.md)

<a name="project-anima"></a>
![03 · Anima · Character animation. A small mage waves beneath a pointed hat.](anima.jpg)

**Anima** builds a 3D character, gives it a skeleton and animates it. I can preview a move while my agent adjusts a single joint. The little mage has **86 bones**. Three of them are in the hat.

With `mage;wave`, the mage smiles, waves and winks. To turn the wink into a blink, I add `layer wave blink`. Only four eyelid tracks change. The wave and the sway of the cape stay exactly the same.

<details>
<summary><strong>Watch the wink and the blink side by side</strong></summary>

![Two synchronised animations. The mage on the left winks and the one on the right blinks. Both make the same wave.](mage.gif)

These commands each produce a GLB file with the character, skeleton and a 2.4-second animation.

```sh
node anima.mjs "mage;wave" -o wink.glb
node anima.mjs "mage;wave;layer wave blink" -o blink.glb
```

</details>

*I recorded this demo with my local build of Anima. The source isn’t public yet.*
