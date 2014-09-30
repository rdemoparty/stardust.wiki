# Editor responsibilities:

- edit sprites/animations
- edit collision hulls
- edit movement controllers
- edit levels

# Editing workflow

## Creating a new level object template
_to be described_

## Creating a new level
_to be described_

## Updating an existing level
_to be described_
## Editing a collision hull
- everything starts with displaying the sprite we wish to create a collision for
- double click anywhere in the display area, adds a collision circle with a predefined size and selects it
- mouse scroll wheel may be used to adjust the radius of the circle
- dragging is used to translate the selected shape around the screen
- left click attempts to select the circle under the cursor. If more than one circles are returned, each one will be selected in turn (this is easily accomplishable by holding a reference to the last selected circle and selecting the one after it)
- pressing delete removes the currently selected circle
- a unique name must be set for each collision hull entry

## Editing an animation
- text field for setting name
- text field for setting frame delay
- combo box for selecting loop type
- play/stop/reset buttons
- a list of frames shown in a list on the right
- the animation must also be visible, playing in the center of the dialog

_to be described_


