
| Logged Event | Description | Note | Audit | Validation | Mobile
|:-------|:------------|:-----|:-----|:-----|:-----|
| Click_LabelDelete | The X on a label is clicked with the mouse to delete the label | `labelType:{}` | :heavy_check_mark: | :x: | :x: |
| Click_ModeSwitch_NoCurbRamp | The labeling button for No Curb Ramp is clicked with the mouse | | :heavy_check_mark: | :x: | :x: |
| Click_ModeSwitch_NoSidewalk | The labeling button for No Sidewalk is clicked with the mouse | | :heavy_check_mark: | :x: | :x: |
| Click_ModeSwitch_Obstacle | The labeling button for Obstacle is clicked with the mouse | | :heavy_check_mark: | :x: | :x: |
| Click_ModeSwitch_SurfaceProblem | The labeling button for Surface Problem is clicked with the mouse | | :heavy_check_mark: | :x: | :x: |
| Click_ZoomIn | The button to zoom into the image is clicked with the mouse | | :heavy_check_mark: | :heavy_check_mark: | :x: |
| Click_ZoomOut | The button to zoom out of an image is clicked with the mouse | | :heavy_check_mark: | :heavy_check_mark: | :x: |
| ContextMenu_Close | The user has closed the label context menu | `auditTaskId:{}` | :heavy_check_mark: | :x: | :x: |
| ContextMenu_OKButtonClick | The user has pressed the OK button on the label context menu | `auditTaskId:{}` | :heavy_check_mark: | :x: | :x: |
| ContextMenu_Open | The user has opened the label context menu | `auditTaskId:{}` | :heavy_check_mark: | :x: | :x: |
| ContextMenu_RadioChange | The user has changed the severity rating of a label | `LabelType:{},RadioValue:{},auditTaskId:{}` | :heavy_check_mark: | :x: | :x: |
| ContextMenu_TagAdded | The user had added a tag to their label in the label context menu | `tagId:{},tagName:{},auditTaskId:{}` | :heavy_check_mark: | :x: | :x: |
| ContextMenu_TextBoxBlur | The text box has gone out of focus indicating the user has clicked out of it or closed the context menu | | :heavy_check_mark: | :x: | :x: |
| GSVInfoButton_Click | The user clicked on the info button on the bottom-left of a GSV window | | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| GSVInfoCopyToClipboard_Click | The user copied the text of the GSV info button popover to their clipboard | | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| GSVInfoViewInGSV_Click | The user clicked the View in GSV button on the GSV info button popover | | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| KeyboardShortcut_ModeSwitch_NoSidewalk | The keyboard shortcut to enter the No Sidewalk labeling mode is used | | :heavy_check_mark: | :x: | :x: |
| LabelingCanvas_FinishLabeling | The user has placed a label on the canvas (but not yet created severity/notes). Note that they can remove the label later. <br/><br/>After placing a label on the canvas, these events are fired: `LabelingCanvas_MouseDown`, `LowLevelEvent_mousedown`, `ContextMenu_Open`, `LabelingCanvas_FinishLabeling`, `ModeSwitch_Walk`, `LabelingCanvas_MouseUp`, `LowLevelEvent_mouseup`, `LowLevelEvent_click`, `LowLevelEvent_mouseout`, `LowLevelEvent_mouseover`<br/> | | :heavy_check_mark: | :x: | :x: |
| LabelingCanvas_MouseDown | The user has pressed down on the mouse while the cursor is displayed the selected label | `x:{x},y:{y}` | :heavy_check_mark: | :x: | :x: |
| LabelingCanvas_MouseOut | The cursor have moved outside of the map section of the page where labels can be placed | | :heavy_check_mark: | :x: | :x: |
| LabelingCanvas_MouseUp|The user has released the mouse while the cursor is displayed the selected label|`x:{x},y:{y}`| :heavy_check_mark: | :x: | :x: |
| LowLevelEvent_keydown | A key is pressed and is in the down position | `keyCode:{}` | :heavy_check_mark: | :heavy_check_mark: | :x: |
| LowLevelEvent_keyup | A key has been released from its down position | `keyCode:{}` | :heavy_check_mark: | :heavy_check_mark: | :x: |
| LowLevelEvent_mousedown | The user pressed their mouse anywhere on the page | `cursorX:{x},cursorY:{y}` | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| LowLevelEvent_mousemove | The user moved their mouse anywhere on the page | `cursorX:{x},cursorY:{y}` | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| LowLevelEvent_mouseout | The user moved their mouse out of a clickable element (for example, a button, the arrows on the road, a link) | `cursorX:{x},cursorY:{y}` | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| LowLevelEvent_mouseover | The user moved their mouse over a clickable element | `cursorX:{x},cursorY:{y}` | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| LowLevelEvent_mouseup | The user released their mouse anywhere on the page | `cursorX:{x},cursorY:{y}` | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| LowLevelEvent_click | The user has completed a full click with their mouse. For example, when a user clicks anywhere on the page, `LowLevelEvent_mousedown`, `LowLevelEvent_mouseup`, and `LowLevelEvent_click` are fired in that order. | `cursorX:{x},cursorY:{y}` | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| LowLevelEvent_dblclick | The user has double-clicked with their mouse | `cursorX:{x},cursorY:{y}` | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| MissionComplete | The user finished a mission | `missionId:{},missionType:audit,distanceMeters:{},regionId:{}` | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| ModeSwitch_NoCurbRamp | The user has entered the mode to label No Curb Ramp. Differs from `Click_ModeSwitch_NoCurbRamp` in that this doesn't require a click (e.g. the user used a keyboard shortcut.) For example, when a user clicks on the `NoCurbRamp` switch, `Click_ModeSwitch_NoCurbRamp`, `ModeSwitch_NoCurbRamp`, and `LowLevelEvent_click` are fired in that order. | | :heavy_check_mark: | :x: | :x: |
| ModeSwitch_NoSidewalk | The user has entered the mode to label No Sidewalk | | :heavy_check_mark: | :x: | :x: |
| ModeSwitch_Obstacle | The user has entered the mode to label an Obstacle | | :heavy_check_mark: | :x: | :x: |
| ModeSwitch_SurfaceProblem | The user has entered the mode to label a Surface Problem | | :heavy_check_mark: | :x: | :x: |
| ModeSwitch_Walk | The user has entered the explore mode to navigate around the map | | :heavy_check_mark: | :x: | :x: |
| PageGainedFocus | The webpage has come into focus for the user; their browser is in focus and the correct tab is open | | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| PageLostFocus | The webpage has not in focus for the user; their browser is not in focus and/or the correct tab is not open | | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| PanoId_Changed | The user has moved into a new pano | | :heavy_check_mark: | :x: | :x: |
| Pinch_ZoomIn_End | The mobile user has stopped pinch zooming in, or has reversed from pinch zooming in to zooming out | | :x: | :x: | :heavy_check_mark: |
| Pinch_ZoomIn_Start | The mobile user has started to pinch zoom in, or has reversed from pinch zooming out to zooming in | | :x: | :x: | :heavy_check_mark: |
| Pinch_ZoomOut_End | The mobile user has stopped pinch zooming out, or has reversed from pinch zooming out to zooming in | | :x: | :x: | :heavy_check_mark: |
| Pinch_ZoomOut_Start | The mobile user has started to pinch zoom out, or has reversed from pinch zooming in to zooming out | | :x: | :x: | :heavy_check_mark: |
| POV_Changed | The user has panned in GSV or moved to a new pano | | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| RefreshTracker | Information is sent to the backend either once a mission is completed or a certain amount of interactions has been logged. | | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| RemoveLabel | A label has been deleted | `labelType:{}` | :heavy_check_mark: | :x: | :x: | :x: |
| TaskEnd | The user has completed their current audit task | | :heavy_check_mark: | :x: | :x: |
| TaskStart | The user has started a new audit task | | :heavy_check_mark: | :x: | :x: |
| ViewControl_DoubleClick | The cursor has double-clicked on the pano | | :heavy_check_mark: | :x: | :x: |
| ViewControl_MouseDown | The cursor has pressed their mouse down on the pano|`x:{x},y:{y}` | :heavy_check_mark: | :x: | :x: |
| ViewControl_MouseUp | The cursor has released their mouse on the pano | `x:{x},y:{y}` | :heavy_check_mark: | :x: | :x: |
| WalkTowards | White navigation arrows clicked | `TargetPanoId:{}` | :heavy_check_mark: | :x: | :x: |