# Narrative Visualization Essay

## Messaging

The message of this narrative visualization is that fuel economy falls as engine size rises. The visualization shows that average city MPG and average highway MPG move together, then explains that larger engines, especially engines with 8 or more cylinders, tend to appear in the lower-MPG region. The final scene lets the viewer confirm this pattern by filtering the data by cylinder group and inspecting individual points.

## Narrative Structure

The visualization uses an interactive slideshow structure. It moves through three ordered scenes with Previous and Next buttons. The first scene introduces the full dataset and the main relationship between city MPG and highway MPG. The second scene adds emphasis by highlighting the role of engine cylinder count. The third scene gives the user more control through filters and tooltips.

This structure fits the assignment because user exploration is available at a specific step of the story. The viewer is first guided through the main message and then allowed to explore the data after the key pattern has been explained.

## Visual Structure

Each scene uses the same scatterplot template. The x-axis shows average city MPG. The y-axis shows average highway MPG. Both axes use a log scale from 10 to 150, which matches the structure used in class examples and keeps the chart readable across different MPG values. Point size represents engine cylinder count. In scenes two and three, color separates cylinder groups.

The consistent chart template helps the viewer understand each scene without relearning the visual encoding. The axes, labels, legend, and annotation style stay in the same format. This makes transitions easier because the viewer can focus on what changes: the narrative emphasis, the highlighted data, and the available interactions.

The visual structure highlights important points through color, opacity, point size, and annotations. In the first scene, all points use a neutral color so the viewer sees the overall relationship. In the second scene, 8+ cylinder vehicles are highlighted while smaller engines are faded. In the third scene, filter buttons let the viewer isolate cylinder groups while keeping the same scale for fair comparison.

## Scenes

Scene 1 is called “City and highway MPG move together.” It introduces the full chart and shows that higher city MPG usually appears with higher highway MPG. This scene gives the viewer the baseline pattern.

Scene 2 is called “Larger engines sit in the low-MPG region.” It uses the same chart but highlights vehicles with 8 or more cylinders. This scene explains the main reason for the lower-left cluster.

Scene 3 is called “Explore the cylinder groups.” It keeps the same chart but adds filter buttons and hover tooltips. This scene lets the viewer test the message directly by comparing 4-cylinder, 6-cylinder, and 8+ cylinder groups.

The scenes are ordered from guided explanation to user exploration. This works because the viewer first learns what to look for, then sees the key cause, then explores the pattern independently.

## Annotations

The annotations follow a consistent template: a short title, two or three short explanatory lines, a white callout box, and a leader line pointing to the relevant part of the chart. This template is simple and readable. It also keeps the annotations visually consistent across scenes.

The first annotation points to the high-MPG area and explains that points higher and farther right have better city and highway MPG. The second annotation points to the lower-MPG area and explains that 8+ cylinder vehicles cluster there. The third annotation tells the viewer how to interact with the chart by using filters and hovering over points.

The annotations change from scene to scene because each scene makes a different point. They do not change inside a scene. This keeps the narrative stable and avoids distracting the viewer.

## Parameters

The main parameters are `scene`, `cylinderFilter`, and `hoveredCar`.

The `scene` parameter controls which part of the story is visible. It has three states: scene 0, scene 1, and scene 2. Each state changes the title, explanatory text, annotation, highlighting, and available controls.

The `cylinderFilter` parameter controls which points appear in the final scene. Its states are `all`, `4`, `6`, and `8plus`. This parameter affects the displayed data only when the viewer reaches the exploration scene.

The `hoveredCar` parameter stores the point currently under the mouse. It controls the tooltip content in the final scene. When no point is hovered, the tooltip is hidden.

These parameters define the state of the narrative visualization. The rendering function reads the current parameter values and rebuilds the scene based on those values.

## Triggers

The main triggers are button clicks and mouse events.

The Previous and Next buttons are triggers that change the `scene` parameter. When the scene changes, the visualization updates the title, text, annotation, highlighting, legend, and available controls.

The cylinder filter buttons are triggers that change the `cylinderFilter` parameter. These buttons appear in the third scene. They let the user select all vehicles, 4-cylinder vehicles, 6-cylinder vehicles, or 8+ cylinder vehicles.

The mouseover, mousemove, and mouseout events are tooltip triggers. They update the `hoveredCar` parameter and show or hide the tooltip. This gives the user free-form exploration without changing the main story structure.

The affordances are clear because the clickable elements are styled as buttons, the scene progress label tells the viewer where they are in the story, and the final scene text tells the viewer to use the filter buttons and hover over points.
