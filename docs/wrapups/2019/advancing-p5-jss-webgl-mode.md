# Advancing p5.js’s WebGL mode

**Author:** Sanket Singh

*Originally published on [Medium](https://medium.com/processing-foundation/advancing-p5-jss-webgl-mode-8b987ddfd4bf). Archived from the [Wayback Machine snapshot](https://web.archive.org/web/20210717164651/https://medium.com/processing-foundation/advancing-p5-jss-webgl-mode-8b987ddfd4bf).*

---

*This summer was the Processing Foundation’s eighth year participating in Google Summer of Code, where we work with students on open-source projects that range from software development to community outreach. Over the next few weeks, we’ll be posting articles written by some of the GSoC students, explaining their projects in detail. The series will conclude with a wrap-up post of all the work done by this year’s cohort.*

I spent this summer working with my mentor, Adam Ferriss, on improving features related to lighting, materials, and cameras for p5.js’s WebGL mode. I was able to implement six new functions for p5.js, which I hope will help people to learn and feel more comfortable using p5.js WebGL and computer graphics.

**lightFalloff()**

When a light source illuminates an object, that object is hit with multiple rays of light. The light that falls on the closest side to the light source will be brighter than the light hitting the furthest side. In physics, this is calculated using the [inverse square law of light](https://en.wikipedia.org/wiki/Inverse-square_law). Using a slightly modified version more suitable for us, we use the following formula to calculate the falloff:

> falloff = 1 / (CONSTANT + d * LINEAR + ( d * d ) * QUADRATIC)
>
> Where d = distance from light position to vertex position

- Syntax — lightFalloff(constant, linear, quadratic)
- Arguments:

1. Constant
2. Linear (Optional)
3. Quadratic (Optional)

- Default — lightFalloff(1,0,0)
- Example:

![Two spheres with a red light in front of a black background. The left sphere is brighter than the right sphere.](../images/2019/sanket-singh-1.png)

*The left sphere has a falloff value of (0.5,0,0) while the right sphere has default falloff value.*

Code for the above example:

```
function draw() {
background(0);
ambientLight(25);
pointLight(250, 0, 0, mouseX — width / 2, mouseY — height / 2, 100);
translate(-200, 0, 0);
push();
    lightFalloff(0.5, 0, 0);
    ambientMaterial(250);  
    sphere(50, 64);
pop();
translate(400, 0, 0);
push();
    lightFalloff(1, 0, 0);
    ambientMaterial(250);
    sphere(50, 64);
pop();
}
```

**emissiveMaterial()**

Emissive materials are common in real life; anything that glows can be said to have an emissive property. This type of material won’t react to other p5.js lights because it glows from within. This function makes an emissive material, however, using this function won’t make the geometry emit light on nearby geometry. Rather, it will only demonstrate glowing behavior.

- Syntax — emissiveMaterial(color, alpha)
- Arguments:

1. Color — Color of the material. It can be provided as a p5.Color object, grey value, string, or RGB value.
2. Alpha (Optional) -Opacity of the material.

- Example:

![Two toruses in front of a black background.](../images/2019/sanket-singh-2.png)

*The scene is the same for both toruses. The right torus is emissive, while the left one is ambient. See how point light doesn’t affect the emissive torus. [Image Description not included in alt text: Two toruses in front of a black background. The left torus is dark gray lit up by a green light coming from its right. The right torus is bright red with no effect of the green light.]*

Code for the above example:

```
function draw() {
background(0);
ambientLight(100);
pointLight(250, 0, 0, mouseX — width / 2, mouseY — height / 2, 100);
translate(-200,0.0);
push();
    ambientMaterial(250);
    torus(80,20,64,64);
pop();
translate(400,0,0);
push();
    emissiveMaterial(200,0,0);
    torus(80,20,64,64);
pop();
}
```

**specularColor()**

In WebGL mode, some materials have different kinds of colors. Many objects have a base color, and when a light containing some amount of that color shines on it, the overlapping color components are reflected. This component of color is known as diffuse color.

Some materials produce a shine that can be different from the color of the object. This component of color is known as specular color or specular highlight.

In earlier versions of p5.js, the specular highlights were always white, irrespective of the color of the material, or the color and strength of light. This function enables us to change the color of the reflected specular highlights. The specular color can be set using this function, and all the subsequent lighting methods will be affected by it.

The default specular color is still white and is used whenever specular color is not explicitly set using specularColor(), so that this new feature doesn’t break sketches with old functionality.

- Syntax — specularColor(color)
- Arguments:

1. Color — Color of the material. It can be provided as a p5.Color object, grey value, string, or RGB value.

- Default — Default specular color will be white, that is (255, 255, 255)
- Example:

![Two black spheres in front of a black background.](../images/2019/sanket-singh-3.png)

*Here, the left sphere is showing what the old behavior was, while the right sphere shows what can be achieved now, as its highlight color is different. [Image Description not included in alt text: Two black spheres in front of a black background. The scene contains a red light. The left sphere is shining with white light, whereas the right sphere is shining with a red light.]*

Code for the above example:

```
function draw() {
background(0);
shininess(10);
specularColor(250,0,0);
pointLight(255,255,255,0,-100,-100);
specularMaterial(255,0,0);
sphere(80);
}
```

**spotLight()**

A spotlight is a new kind of light that has not been present in p5.js before, although in the implementation spotlight is not very different from pointlight. You can imagine a point light as a 3D point with the light going in all directions from that location. Spotlight, instead of emitting light in all directions, emits only a cone of light. The narrow end of the cone is located at the position of the light. The cone points in some direction called the spot direction. The size of the cone is specified by a cutoff angle, which limits the spread of light. Furthermore, the intensity of light rays can decrease inside the cone of light due to the inverse square law. The rate at which the intensity decreases can be determined by a non-negative number here called the concentration. A higher concentration value means the light will be concentrated more towards the center of the spotlight.

We set the defaults for the angle and concentration to be π/3 and 100, respectively. But if you want to change the concentration to your preferred value, you will also have to explicitly set the angle.

- Syntax — spotLight(Color, Position, Direction, Angle, Concentration)
- Arguments:

1. Color — Color of the material. It can be provided as a p5.Color object, grey value, string, or RGB value.
2. Position — Position of the light source. It can be provided as a p5.Vector object or XYZ coordinates.
3. Direction — Direction of the spotlight. It can be provided as a p5.Vector object or XYZ coordinates.
4. Angle (Optional) — Cutoff angle, or angle of the cone of light.
5. Concentration(Optional) — Focuses the light towards the center.

- Default:

1. Angle defaults to π/3
2. Concentration defaults to 100

- Example:

![Five dark gray spheres arranged linearly in front of a black background.](../images/2019/sanket-singh-4.gif)

*A rotating spotlight at the top of the scene, illuminating the spheres below. The angle of spotlight is small, so we can see a hard edge. [Image Description not included in alt text: Five dark gray spheres arranged linearly in front of a black background. There is a rotating spotlight of green color illuminating the spheres one by one.]*

Code for the above example:

```
function draw() {
background(0);
ambientLight(50);
spotLight(0, 255, 0, 0, -360, 360, cos(frameCount * 0.03), 1, -1, Math.PI / 32, 100);
translate(-480, 0, 0);
for (let i = 0; i < 5; i++) {
    let x = 160;
translate(x, 0, 0);
    ambientMaterial(250);
    sphere(40);
   }
}
```

**noLights()**

This function will reset the lighting for the subsequent geometries. It affects ambientLight(), specularColor(), directionalLight(), pointLight(), spotLight(), lightFalloff(), and shininess(). Calling any lighting method will re-enable the lighting, but won’t affect the previous lighting methods. This function is identical to its namesake in Processing.

- Syntax — noLights()
- Example:

![Two spheres in front of the black background.](../images/2019/sanket-singh-5.gif)

*Here, for 2 seconds, noLights() is applied to sketch, which removes the previously called red ambientLight() for the subsequently called sphere. [Image Description not included in alt text: Two spheres in front of the black background. The left sphere is red, while the right sphere oscillates between yellow and green color.]*

Code for the above example:

```
function draw() {
background(0);
ambientLight(150, 0, 0);
translate(-200, 0, 0);
ambientMaterial(250);
sphere(50, 64);
if (Math.floor(millis() / 1000) % 2 === 0) {
    noLights();
}
ambientLight(0, 150, 0);
translate(400, 0, 0);
ambientMaterial(250);
sphere(50, 64);
}
```

**frustum()**

This function helps to set the camera’s perspective. A frustum is a geometric shape, which can be formed by cutting the top of a square pyramid. The viewer’s eye is at the top of the pyramid, and the six planes of frustum act as clipping planes when rendering a 3D view. Thus, any form inside the clipping planes is rendered and visible; anything outside those planes is not visible.

This function is very close to p5.js’s perspective(), the main difference being that frustum() can set the camera’s viewing polygon to be asymmetric, based on the arguments provided. The default arguments will still render a viewing polygon, which will be symmetrical.

- Syntax — frustum(left, right, bottom, top, near, far)
- Arguments — The arguments define the dimension of the frustum.

1. Left — Camera frustum’s left plane
2. Right — Camera frustum’s right plane
3. Bottom — Camera frustum’s bottom plane
4. Top — Camera frustum’s top plane
5. Near — Camera frustum’s near plane
6. Far — Camera frustum’s far plane

- Default:

1. Left — Half of the canvas’ width
2. Right — Half of the canvas’ Width
3. Bottom — Half of the canvas’ height
4. Top — Half of the canvas’ height
5. Near — 0
6. Far — Maximum of canvas’ width and height

- Example:

![A transparent cuboid with blue borders, in front of a dark grey background.](../images/2019/sanket-singh-6.png)

*Here, as we can see via the code, this is a cube. Due to the frustum’s height being larger than its width, however, the cube appears to have larger height and thus appears as a cuboid.*

Code for the above example:

```
function setup() {
createCanvas(windowWidth, windowHeight, WEBGL);
setAttributes(‘antialias’, true);
frustum(-1.5, 1.5, -0.3, 0.3, 0.5, 1000);
}
function draw() {
background(200);
rotateX(map(mouseY, 0, height, 0, TWO_PI));
rotateY(map(mouseX, 0, width, 0, TWO_PI));
noFill();
strokeWeight(10);
stroke(0, 0, 255);
box(500);
}
```

**For the Future**

One thought we had in mind was to support multiple types of materials for WebGL geometry, that is, a single sphere can be both ambient and specular. It would need a lot of codebase to be redone, and so is a big change. It is currently discussed [here](https://github.com/processing/p5.js/issues/3806).

**Acknowledgments**

Working with Adam and other p5.js contributors has been an incredible experience. I have learned a lot not just from this project, but from other contributors too. I hope I have kept the user experience of p5.js fairly simple and understandable to all. I would like to thank Stalgia Grigg, Lauren McCarthy, Evelyn Masso, and all the other wonderful people who maintain p5.js and keep the project friendly for new contributors. I hope to continue to contribute to p5.js and make our lives a little bit easier. At last, I would like to thank Adam and Stalgia for all the help they provided me with.
