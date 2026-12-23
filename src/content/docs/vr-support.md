---
title: VR Support
description: "Explore drone 3D models and point clouds in virtual reality with WebODM's 3D viewer on Meta Quest and other headsets."
template: doc
---

:::tip[Try it!]

Open the Sand Key dataset in VR: [Meta Quest](https://www.oculus.com/open_url/?url=https%3A%2F%2Fcloud1.webodm.net%2Fpublic%2Ftask%2F394dea36-124c-4601-9819-d7b7db5a85d0%2F3d%2F%3Fautovr%3D1) | [Other devices](https://cloud1.webodm.net/public/task/394dea36-124c-4601-9819-d7b7db5a85d0/3d/?autovr=1)

:::

The [3D viewer](/tutorials/potree-3d-viewer/) has support for virtual reality. You can walk around models in real scale or display them as small models on a table. You can also take measurements with joysticks or with your bare hands (with supported devices like the Meta Quest).

![VR Mode](/images/vr-mode.webp)

The VR system is built with [WebXR](https://developer.mozilla.org/en-US/docs/Web/API/WebXR_Device_API/Fundamentals). There is nothing to install, but WebODM must be installed on a server and have SSL enabled.

<iframe style="width: 100%; height: auto; aspect-ratio: 16 / 9;" src="https://www.youtube-nocookie.com/embed/7q9H2XBwyuA?si=qS3K6g7S8_8i9zil" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

### Requirements

- A headset with a WebXR browser.
- WebODM served over HTTPS. Browsers only allow WebXR on secure pages, so you must [enable SSL](/installation/#enable-ssl). The VR button does not show up on plain `http://` pages.

### Entering VR

From the headset:

1. Open the task's 3D view in the headset's browser.
2. Click the **VR** icon in the top right corner of the toolbar.

From a computer:

1. Open the task's 3D view, click **Share**
2. Click the **VR** icon in the share menu.
3. Click **Open in Meta Quest** to send the link to your headset, or **Copy VR Link** to open it on any other headset.
4. When the page opens in the headset, click **Enter VR**

To leave VR, use the headset's system menu.

### Modes

- **Walk**: the model is at real scale. You stand on the ground with gravity and move around like in a game. You start on the ground below the point you were looking from in the browser.
- **Tabletop**: the whole model is shrunk to fit on a virtual table in front of you. Grab it to move, rotate and scale it.

### Menus

Menus are attached to your left hand.

| Menu                  | Joysticks                                                                                                | Virtual Hands                                                       |
| --------------------- | -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| **Watch menu**        | Turn your left joystick as if looking at a wristwatch                                                    | Turn your left wrist as if looking at a wristwatch                  |
| **Measurements tray** | Turn your left palm up / toward your face                                                                | Turn your left palm toward your face and pinch with your left hand  |
| **Press a button**    | Point the right joystick at it and pull the right trigger, or push it with the tip of the right joystick | Push it with your right index finger or point at a button and pinch |

The watch menu entries include:

- **Mode**: switch between **Walk** and **Tabletop**.
- **Model**: switch between point cloud, textured model and [splats](/gaussian-splats/) (when available).
- **Units**: switch between unit systems.

### Switching Input

On VR headsets that support virtual hands tracking, you can switch between virtual hands and joysticks simply by picking up the joysticks and pressing any button, or by putting the joysticks down and waiting a few seconds. If the switch does not automatically happen, try exiting and re-entering the VR session.

### Navigation

#### Walk mode

| Action   | Joysticks                                                              | Virtual Hands                                                                              |
| -------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Move     | Left stick                                                             | Pinch on empty space and drag                                                              |
| Run      | Push the left stick down, then move                                    | (not available)                                                                            |
| Turn     | Right stick left/right (30° increment)                                 | Pinch with both hands and rotate them around each other                                    |
| Jump     | Button A                                                               | (not available)                                                                            |
| Teleport | Push the right stick forward or back, aim the arc, let go of the stick | Pinch with the right hand and hold still for half a second, aim the arc, release the pinch |

![VR Teleport](/images/vr-teleport.webp)


#### Tabletop mode

| Action                     | Joysticks                                                                                                             | Virtual Hands                                                                                        |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Move the model             | Hold the grip button on one joystick and drag                                                                         | Pinch on empty space and drag                                                                        |
| Rotate and scale the model | Hold the grip button on both joysticks. Move them apart or together to scale, rotate them around each other to rotate | Pinch with both hands. Move them apart or together to scale, rotate them around each other to rotate |
| Slide                      | Left stick                                                                                                            | (not available)                                                                                      |
| Turn                       | Right stick left/right (30° increment)                                                                                | (not available)                                                                                      |
|                            |                                                                                                                       |                                                                                                      |

#### Jumping into the model

To go from Tabletop to a specific spot in Walk mode:

1. Open the watch menu and press **Walk**. The button changes to **Pick a spot** and a blue pin appears.
2. Aim the pin at the spot on the model.
3. Pull the trigger (joysticks) or release the pinch (hands). You are placed at that spot in Walk mode.

Press **Pick a spot** again to cancel. Switching back to **Tabletop** restores the table view you had before.

### Measurements

The tray has the same tools as the 3D viewer, minus the elevation profile and 3D volume tools.

How you interact depends on what you use:

- **Joysticks** (both modes) use a laser. The laser comes from the joystick whose trigger you pulled last.
- **Virtual hands in Walk mode** also use a laser: aim with your hand and pinch instead of pulling the trigger.
- **Virtual hands in Tabletop mode** touch things directly: pinch and hold to create/move a point, then release it to place it down.


| Action                | Joysticks                                             | Virtual Hands                                             |
| --------------------- | ----------------------------------------------------- | --------------------------------------------------------- |
| Start a measurement   | Press a tool in the tray                              | Press a tool in the tray                                  |
| Add a point           | Aim at the model, pull the trigger                    | Pinch at the spot, adjust, release                        |
| Finish                | Press the same tool again, or **A**/**B**/**X**/**Y** | Press the same tool again, or pinch with the other hand   |
| Select a measurement  | Aim at a line, pull the trigger (red pins appear)     | Pinch a line                                              |
| Deselect              | Pull the trigger aiming at nothing                    | Quick pinch on empty space                                |
| Move a point          | Select, aim at a pin, hold the trigger, move, release | Select, pinch a pin, move, release                        |
| Delete a point        | Press **Delete**, aim at a pin, pull the trigger      | Press **Delete**, pinch a pin                             |
| Delete a measurement  | Press **Delete**, aim at a line, pull the trigger     | Press **Delete**, pinch a line (or point at it and pinch) |
| Stop deleting         | Press **Delete** again, or **A**/**B**/**X**/**Y**    | Press **Delete** again                                    |
| Undo / Redo           | **Y** / **X**                                         | (not available)                                           |
| Turn measuring on/off | **B**                                                 | (not available)                                           |

Measurements made in VR are part of the scene, like the ones made in the browser and are automatically saved.
