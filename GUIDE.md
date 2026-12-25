[FightingEngine](README.md) / Quick start

# FightMan's elbow

Build a second elbow strike and chain it into a jab. The original **Mid Elbow** stays on forward + punch. Your new move uses <kbd>C</kbd>.

## Install

Download the [Windows x64 installer](https://github.com/ssencho/FightingEngine-Releases/releases/download/v0.1.0/FightingEngine-0.1.0-Win64-Setup.exe). If Setup detects an installation, close the editor and player and choose **Update**. Select **Launch FightingEngine Editor** on the last screen.

In the editor, choose **File → Copy FightMan**. Name the copy `FightManLab`, choose a new folder and select **Copy the model and its assets to the project**. Click **Create Sheet**.

## Your first match

Press <kbd>F5</kbd> to start. Face right and press <kbd>→</kbd> + <kbd>Q</kbd> for **Mid Elbow**. Press <kbd>F1</kbd> to show the HUD and <kbd>F3</kbd> to show collision shapes. Choose **Edit Move** to return to the timeline.

![FightMan on Trapped Under Ice](docs/img/practice.png)

## Edit a move

1. Choose **Moves → Edit Move**. Select **Mid Elbow** and press <kbd>Space</kbd> with the timeline focused to play or pause.
2. Choose **Add Move → Empty Move**. Leave the length blank.
3. Find **Mid Elbow** in **Assets → Motions** and drag it onto **Animation**. Rename the move **Practice Elbow**.
4. Check the timeline. The animation spans 40 frames. If it shows one frame, select **Get Source Clip Length**.

![Mid Elbow with its hitbox active on frames 13 and 14](docs/img/elbow.png)

### Assign a button

Open the arrow beside **Command** and choose **+ Input While Idle**. Under **Edit Input…**, choose **Press** and **Neutral**. Enable **Unused buttons** and select **Button 5**. The default keyboard binding is <kbd>C</kbd>.

Set **Start** to 1, **Last** to 129, **Trigger** to 1 and **Priority** to 1. Click **Apply**. These frames belong to the idle state. The elbow still lasts 40 frames.

Press <kbd>F5</kbd>, release the arrow keys and tap <kbd>C</kbd>. FightMan should swing without dealing damage.

### Add the hit

Return to **Edit Move**. Choose **Box → + Add Separate Hit** and attach a sphere to `L_LowerArm`.

| Setting | Value |
| --- | --- |
| Active frames | 13–14 |
| Radius | 24 cm |
| Attack height | Mid |
| Damage | 12 |

![Hitbox editor showing a 24 cm sphere on the left forearm](docs/img/mid-elbow-hit.png)

Click **Apply** and press <kbd>F3</kbd>. Scrub from frame 12 to frame 15. The attack sphere should appear for exactly two frames.

### Link the jab

1. Select frames 15–30 on **Practice Elbow**.
2. Choose **Follow-ups → + String from Selected Range**. Select **Jab** under **Select Next Move…**.
3. Choose **Press** and **P**. Set **Start** to 15, **Last** to 30 and **Trigger** to 15. Under **String conditions**, choose **Hit**.
4. Click **Apply**, save with <kbd>Ctrl</kbd> + <kbd>S</kbd> and press <kbd>F5</kbd>.

At close range, tap <kbd>C</kbd> and press <kbd>Q</kbd> as the elbow connects. Now try it from outside striking distance. The jab should follow only when the elbow lands.

## Export a match pack

Choose **File → Export Match Pack…**. Select **FightMan**, **Trapped Under Ice** and **NIGHT SKY**. Save the lineup as `game.fegame` in your project so you can edit it later.

![Match pack settings for FightMan on Trapped Under Ice](docs/img/pair.png)

Export to a new folder. To test the pack, choose **File → Play Match Pack…** and open the exported `roster.json`. Each player needs their own installation of FightingEngine.

## Set up Blender

The optional add-on is included in the installation folder under `Tools/Blender/fightingengine_rig-0.11.1.zip`.

1. In Blender 4.0 or later, open **Edit → Preferences → Add-ons**.
2. Choose **Install from Disk…** or **Install…**, select the ZIP and enable **FightingEngine Rig & Reactions**.
3. Set **FightingEngine folder** to the folder that contains `Editor.exe`.
4. In the 3D Viewport, press <kbd>N</kbd> and select **FightingEngine**.

For the full reference, open **Help → Manual** in the editor.
