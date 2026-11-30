---
title:  Using The 3D Viewer
---

The 3D viewer has a toolbar at the top. Click an icon to open its tools.

Changes to the scene (measurements, annotations, animations, clips) are saved automatically.

### Navigation

![Navigation controls](/images/navigation.webp)

The viewer has 4 navigation modes:

**Orbit** is the default navigation behavior. The mouse left button orbits the model, the wheel controls zoom and the right button pans. Double-click to focus on a point.

**Earth** navigates as anchored to the ground. Mouse left button moves the model horizontally, mouse wheel controls zoom and right button orbits the model.

**Fly** moves the camera using the keyboard. Keys "W" and "S" move forward and backwards, "A" and "D" move left and right, "R" and "F" move up and down. The mouse left button changes the direction of the camera.

**Walk** is the same as Fly, but the camera stays at the same height when moving forward and backwards.

**Viewpoint** restores the initial view.

A minimap can be opened by clicking the button on the lower left corner. Double-click on the minimap to move the camera there.

#### Reorient and Set Scale

Models that are not georeferenced can be tilted or have the wrong size. For these models, two more tools are displayed.

**Reorient** sets which way is up. Click on 3 points to define a plane. Move the mouse to flip the red arrow to the side that should be up, then left click to apply.

![Reorient](/images/reorient.webp)

**Set Scale** sets the size of the model. Click on 2 points, type the real distance between them and click "Set Scale".

### Display

**Colors** / **Elevation** / **Classification**: Choose how the point cloud is colored.

**X-ray** makes the point cloud semi-transparent.

**Cameras**: Display camera positions. You can also click on a camera icon to display its image.

![Camera locations](/images/cameras.webp)

### Measurements

The viewer provides several tools for measurement. Measurements are performed by left clicking on the desired points and for most tools right clicking is needed in order to finish the process. Press "Esc" to cancel. Hold "Space" to move the camera while measuring.

When a measurement is finished, the Layer List opens with further information about it.

![Measurement tools](/images/measurement.webp)

**Point** highlights a selected point and displays its XYZ coordinate.

**Distance** measures the tridimensional distance of the lines connecting a series of points (two or more).

**Surface area** measures the area formed by a polygon (three or more points).

**Circle** measures the radius and circumference of a circle formed by three points.

**Height** measures the height or vertical distance between two points.

**Roof Plane** measures the area and pitch of a roof plane. Click on the corners of the roof plane. Right click to finish. You can SHIFT+click on a vertex to create a new plane from an existing vertex. You can CTRL+drag a vertex to move multiple shared vertices. 

**Perpendicular distance** measures the perpendicular distance between two points.

**Angle** measures the tridimensional angle formed by the lines connecting 3 points.

**Azimuth** measures the azimuthal angle of a line formed by two points. The angle is measured in degrees, clockwise from 0 to 360 and starting from the geographical north.

**Volume** measures the volume formed by a box. Click on the model to place the box. It is possible to relocate, redimension and rotate the box using the displayed handlers.

**Height profile** creates a height profile along a line. The profile is displayed in a window and can be exported.

![Height profile](/images/height_profile.webp)

### Annotation

Creates an annotation label on a point of the model. Click on the annotation icon and then click on the desired point. Title, description and link can be edited from the Layer List.

### Camera

**Point of View** saves the current camera view. Click on a saved view to go back to it. A view can also be set as the initial view of the model.

**Video animation** creates a camera animation. Select the animation in the Layer List to choose its type:

![Camera animation](/images/camera_animation.webp)

- **Orbit**: the camera moves on a circle around the model. The yellow line is the camera path. Drag the red points to resize, stretch and rotate the path and the white point to move it. Click "Look At" and then click on the model to choose the point the camera looks at. "Reverse" changes the direction and "Length" sets how much of the circle is traveled.
- **Views**: the camera moves between the views saved with Point of View, so at least one view is needed. Use the checkboxes to choose which views are included, drag them to change their order and set the seconds to the next view.

For both types, set the duration, check "Loop" to end the animation where it started, then press play to preview it or the record button to save it as a movie.

### Clipping

![Clipping tools](/images/clipping.webp)

The model can be clipped by selecting an area with a **Clip box** or a **Clip polygon**. Clipping options include **Highlight** / **Clip In** / **Clip Out**

To clip a point cloud, click on the clip box icon, place the box on the model and relocate, redimension and rotate it to contain the desired area. Highlight is set by default as the clipping method. To display only the points contained within the box click on "Clip In", otherwise click on "Clip Out".

To remove the clipping boxes or polygons click on the "Remove all clips" icon.

### Layer List

The Layer List displays a tree containing all the scene elements: **Cameras** / **Point Cloud** / **Measurements** / **Annotations** / **Animations** / **Clips**

Each element can be hidden, deleted, renamed (double-click) or selected to get further information and to control its properties. Elements can also be searched and exported.

For instance, select the point cloud to choose the attribute to display, change the color gradient or the elevation range.

![Point cloud elevation](/images/pointcloud_elevation.webp)

### Action history

Displays the list of changes made to the scene. Use **Undo** / **Redo** or click on an entry to go back to that point.

### Settings

![Settings](/images/settings.webp)

**General**: Toggle the magnifier (a scope for more accurate point placement), the orientation indicator and the compass. Choose the units, set the current view as the initial camera view or reset all settings to their default values.

**Display**: Choose the background, perspective or orthographic camera and the field of view.

**Point Cloud**: The point budget is the limit of points drawn at once. Lower is faster, higher is more detailed. Old and less capable machines would benefit from a lower point budget. Point size and shape can also be changed. Eye-Dome Lighting shades points by depth, which accentuates the shapes of objects. It is enabled by default and can be modified by adjusting strength and radius. High Quality blends overlapping points for a smoother image, but is slower.

**Navigation**: Change camera smoothness and movement speed. It also lists mouse and keyboard controls.

**Information**: Displays the name and coordinate system of the model.

### Model Switcher

Use the buttons on the upper right corner to switch between the point cloud and the textured model. A **Splats** button is also displayed if the task has [splats](/gaussian-splats/).

![Textured model](/images/texturedmodel.webp)

### VR

WebODM's 3D viewer ships with state-of-the-art VR capabilities. When WebODM is installed on a server with [SSL enabled](/installation/#enable-ssl) (required by WebXR), opening the 3D viewer inside a VR-compatible device will then display a **VR** icon in the top right corner of the toolbar.

![Textured model](/images/vr.webp)

### Other

The buttons on the lower right corner can be used to change units, download assets, take a snapshot, share the model and switch to the 2D map.
