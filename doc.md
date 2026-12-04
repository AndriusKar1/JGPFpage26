# Element 5 Documentation

To start in element 5 you are able to switch between scene 1 and 2 via a button

Along the lines of this code extract
```ts
 let button = GUI.Button.CreateSimpleButton(name, note);
  button.left = x;
  button.top = y;
  button.width = "80px";
  button.height = "30px";
  button.color = "white";
  button.cornerRadius = 20;
  button.background = "purple";
```
## Let us go through the scenes together. Let us start with scene 1 and what is in it?

In scene 1 you can see simple movement of a square and bobbing of a sphere. You are also able to see the shadows in the scene with the complimentary hemispheric light above and bunch other lights coupled with it

Here is a code extract for the lights.

```ts
function createHemisphericLight(scene: Scene) {
  const light: HemisphericLight = new HemisphericLight(
    "light",
    new Vector3(0, 1, 0),
    scene,
  );
  light.intensity = 0.3;
  light.diffuse = new Color3(1, 0, 0);
  light.specular = new Color3(0, 1, 0);
  light.groundColor = new Color3(0, 1, 0);
  return light;
}

function createDirectionalLight(scene: Scene) {
  const light = new DirectionalLight("light", new Vector3(0.5, -0.5, 0.2), scene);
  light.position = new Vector3(20, 40, 10);
  light.intensity = 0.7;
  light.diffuse = new Color3(0.6, 0, 0);
  light.specular = new Color3(0, 0.7, 0.3);
  return light;
}

function createPointLight(scene: Scene ){
    const light = new PointLight("light", new Vector3(-2.5, 0.2, 0.5),scene);
    light.intensity = 0.5;
    light.diffuse = new Color3(0.5, 1, 1);
    light.specular = new Color3(0.8, 1, 1);
    return light;
}

function createSpotLight(scene: Scene ){
    const light = new SpotLight("light", new Vector3(2, 1, -3), 
        new Vector3(0, -2, 3), Math.PI / 3, 20, scene);
    light.intensity = 1.0;
    light.diffuse = new Color3(1, 0, 0);
    light.specular = new Color3(0, 1, 0);
    return light;
}
```

All these functions place the light objects in the scene with specific parameters like how bright the light and where its positioned

This code extract is what makes the shadows work with the lights

```ts
function createShadows(light: DirectionalLight, sphere: Mesh ,box: Mesh){
    const shadower = new ShadowGenerator(1024, light);
    const sm : any = shadower.getShadowMap();
    sm.renderList.push(sphere, box);

    shadower.setDarkness(0.2);
    shadower.useBlurExponentialShadowMap = true;
    shadower.blurScale = 4;
    shadower.blurBoxOffset = 1;
    shadower.useKernelBlur = true;
    shadower.blurKernel = 64;
    shadower.bias = 0;
    return shadower;
}
```

## Let us continue with scene 1 and let us talk more about the process of how the movement works
The movement as it is now is pretty simple the functions consistently change the position of the shapes in a loop of sorts
```ts
export  function createRunScene(runScene: SceneData) {
  runScene.scene.onAfterRenderObservable.add(() => {
    // rotate box
    const axis: Vector3 = new Vector3(0, 0, 1).normalize();
    const quat: Quaternion = Quaternion.RotationAxis(
      axis,
      boxAngle * 2 * Math.PI
    );
    runScene.box!.rotationQuaternion = quat;
    boxAngle += boxSpeed;
    boxAngle %= 1;

            // vertical oscilation of meshes
    runScene.box!.position.y =
      boxPositionY + verticalRangeY * Math.sin(verticalAngle * 2 * Math.PI);
    runScene.sphere!.position.y =
      spherePositionY - verticalRangeY * Math.sin(verticalAngle * 2 * Math.PI);
    verticalAngle += verticalSpeed;
    verticalAngle %= 1;
  });
}
```
It uses PI and sin as a multiplicative for a nice smooth motion

## Now let us move on to the next scene which would be scene 2
You may have seen this scene already as it does strike a resemblance to the player05 aka element 4 scene, and you would be right it is the same scene.
it is showing how the GUI works in BabylonJS and how physics and collisions work as well with the character movement.

let us start with the character movement here is a small excerpt of code
```ts
// Keyboard input handler
  scene.onKeyboardObservable.add((kbInfo) => {
    const key = kbInfo.event.key;
    
    switch (kbInfo.type) {
      case KeyboardEventTypes.KEYDOWN:
        if (key === "w" || key === "ArrowUp") {
          keyInput.z = 1;
        } else if (key === "s" || key === "ArrowDown") {
          keyInput.z = -1;
        } else if (key === "a" || key === "ArrowLeft") {
          keyInput.x = -1;
        } else if (key === "d" || key === "ArrowRight") {
          keyInput.x = 1;
        } else if (key === " ") {
          wantJump = true;
        }
        break;

      case KeyboardEventTypes.KEYUP:
        if (key === "w" || key === "s" || key === "ArrowUp" || key === "ArrowDown") {
          keyInput.z = 0;
        }
        if (key === "a" || key === "d" || key === "ArrowLeft" || key === "ArrowRight") {
          keyInput.x = 0;
        }
        if (key === " ") {
          wantJump = false;
        }
        break;
    }
  });
```

it allows for the player to click the keyboard keybinds to be able to move the character.

## Collisions and how do they work?
Let us move onto the collisions with the character controller it has built in collisions so you are able to bump and jump into the boxes, you are able to also bump into the trees as they have set up collisions too.

Here is a code extract that shows that off in action
```ts
import type { SceneData } from "./interfaces";
import { setText } from "./gui";

// Collision callback function
const collideCB = (collision: {
  collider: { transformNode: { name: any } };
  collidedAgainst: { transformNode: { name: any } };
  point: any;
  distance: any;
  impulse: any;
  normal: any;
}): void => {
  console.log(
    "collideCB",
    collision.collider.transformNode.name,
    collision.collidedAgainst.transformNode.name,
  );
};

const collideCB1 = (collision: {
  collider: { transformNode: { name: any } };
  collidedAgainst: { transformNode: { name: any } };
  point: any;
  distance: any;
  impulse: any;
  normal: any;
}): void => {
  console.log(
    "collideCB1",
    collision.collider.transformNode.name,
    collision.collidedAgainst.transformNode.name,
  );
  setText(collision.collider.transformNode.name, 1);
  setText(collision.collidedAgainst.transformNode.name, 2);
  setText(collision.point.x.toFixed(2), 3);
  setText(collision.point.z.toFixed(2), 4);
};

export function setupCollisions(sceneData: SceneData): void {
  // Collision filter groups
  const FILTER_GROUP_GROUND = 1;
  //const FILTER_GROUP_PLATFORM = 2; // unused in this example
  const FILTER_GROUP_CUBE = 3;
  //const FILTER_GROUP_OBSTACLE = 4; // unused in this example
  //const FILTER_GROUP_PLAYER = 5; // unused in this example

  // Apply masks and collisions to physics agggregates
  if (sceneData.ground) {
    sceneData.ground.shape.filterMembershipMask = FILTER_GROUP_GROUND;
    sceneData.ground.shape.filterCollideMask =
      FILTER_GROUP_CUBE | FILTER_GROUP_GROUND;
    sceneData.ground.body.getCollisionObservable().add(collideCB1);
  }

  if (sceneData.box1) {
    sceneData.box1.shape.filterMembershipMask = FILTER_GROUP_CUBE;
    sceneData.box1.shape.filterCollideMask =
      FILTER_GROUP_CUBE | FILTER_GROUP_GROUND;
    sceneData.box1.body?.getEventMask();
    sceneData.box1.body?.getCollisionObservable().add(collideCB);
  }

  if (sceneData.box2) {
    sceneData.box2.shape.filterMembershipMask = FILTER_GROUP_CUBE;
    sceneData.box2.shape.filterCollideMask =
      FILTER_GROUP_CUBE | FILTER_GROUP_GROUND;
    sceneData.box2.body?.getEventMask();
    sceneData.box2.body?.getCollisionObservable().add(collideCB);
  }
}
```
## For our next trick... GUI!
In this part of the scene explanation we will talk about the GUI, with the GUI it has transparent boxes that are green in colour with a live transmission of where the box position is
It has many other features like a small button that changes text when you click it.

```ts
export function gui(sceneData: SceneData): void {
  // add a button
  //https://doc.babylonjs.com/typedoc/modules/BABYLON.GUI  // GUI API
  const scene = sceneData.scene;
  let advancedTexture: AdvancedDynamicTexture =
    AdvancedDynamicTexture.CreateFullscreenUI("myUI", true, scene);
  let button1: Button = createSceneButton(
    "button1",
    "Click Me!",
    "0px",
    "0px",
  );

  //add text block
  heading1 = createTextBlock("heading1", "Hello World", "1px", "1px");
  text1 = createTextBlock("text1", "Debug", "1px", "1px");
  text2 = createTextBlock("text2", "Debug", "1px", "1px");
  text3 = createTextBlock("text3", "Debug", "1px", "1px");
  text4 = createTextBlock("text4", "Debug", "1px", "1px");


  //https://doc.babylonjs.com/features/featuresDeepDive/gui/gui#grid
  // Create a grid, Pointer will then only apply to the grid and not the whole screen.

  const grid = new Grid();
  grid.addColumnDefinition(100, true);
  grid.addColumnDefinition(0.25);
  grid.addColumnDefinition(0.25);
  grid.addColumnDefinition(0.25);
  grid.addColumnDefinition(0.25);
  grid.addColumnDefinition(100, true);
  grid.addRowDefinition(50, true);
  grid.addRowDefinition(50, true);

  // This rect will be on first row and second column
  const rect1 = new Rectangle();
  rect1.background = "#76d56e88"; //rgba
  rect1.thickness = 0;
  rect1.addControl(heading1); // rect is a container which can contain other controls
  const rect2 = new Rectangle();
  rect2.background = "#60955b88";
  rect2.thickness = 0;
  rect2.addControl(button1);
  const rect3 = new Rectangle();
  rect3.background = "#76d56e88";
  rect3.thickness = 0;
  //empty rect
  const rect4 = new Rectangle();
  rect4.background = "#60955b88";
  rect4.thickness = 0;
  //empty rect
  const rect5 = new Rectangle();
  rect5.background = "#76d56e88";
  rect5.thickness = 0;
  rect5.addControl(text1);
  const rect6 = new Rectangle();
  rect6.background = "#60955b88";
  rect6.thickness = 0;
  rect6.addControl(text2);
  const rect7 = new Rectangle();
  rect7.background = "#76d56e88";
  rect7.thickness = 0;
  rect7.addControl(text3);
  const rect8 = new Rectangle();
  rect8.background = "#60955b88";
  rect8.thickness = 0;
  rect8.addControl(text4);

  grid.addControl(rect1, 0, 1);
  grid.addControl(rect2, 0, 2);
  grid.addControl(rect3, 0, 3);
  grid.addControl(rect4, 0, 4);
  grid.addControl(rect5, 1, 1);
  grid.addControl(rect6, 1, 2);
  grid.addControl(rect7, 1, 3);
  grid.addControl(rect8, 1, 4);

  advancedTexture.addControl(grid);

scene.registerBeforeRender(() => {});
}

export function setText(newtext: string, index: number) {
  switch (index) {
    case 1:
      text1.text = newtext;
      break;
    case 2:
      text2.text = newtext;
      break;
    case 3:
      text3.text = newtext;
      break;
    case 4:
      text4.text = newtext;
      break;

    default:
    // code block
  }
}
```

## In conclusion
In conclusion the scene includes two scenes you can switch between a simple movement of shapes and lights and collisions with GUI thanks for reading this explanation of Element 5.